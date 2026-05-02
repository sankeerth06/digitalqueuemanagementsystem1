<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>QuickServe — Token System</title>
<script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>
<link href="https://fonts.googleapis.com/css2?family=Syne:wght@400;600;700;800&family=DM+Sans:wght@300;400;500&display=swap" rel="stylesheet">
<style>
  :root {
    --bg: #0a0a0f;
    --surface: #12121a;
    --card: #1a1a26;
    --border: #2a2a3e;
    --accent: #f97316;
    --green: #22c55e;
    --blue: #3b82f6;
    --red: #ef4444;
    --yellow: #eab308;
    --text: #f1f0ff;
    --muted: #6b6b8a;
    --radius: 16px;
  }

  * { box-sizing: border-box; margin: 0; padding: 0; }

  body {
    font-family: 'DM Sans', sans-serif;
    background: var(--bg);
    color: var(--text);
    min-height: 100vh;
  }

  .page { display: none; min-height: 100vh; flex-direction: column; }
  .page.active { display: flex; }

  /* ── NAVBAR ── */
  .navbar {
    display: flex; align-items: center; justify-content: space-between;
    padding: 18px 28px; border-bottom: 1px solid var(--border);
    background: var(--surface); position: sticky; top: 0; z-index: 100;
  }
  .nav-brand {
    font-family: 'Syne', sans-serif; font-weight: 800; font-size: 20px;
    color: var(--accent); cursor: pointer; letter-spacing: -0.5px;
  }
  .nav-links { display: flex; gap: 8px; align-items: center; }

  /* ── BUTTONS ── */
  .btn {
    padding: 12px 24px; border-radius: 100px; border: none;
    font-family: 'Syne', sans-serif; font-size: 14px; font-weight: 600;
    cursor: pointer; transition: all 0.2s; display: inline-flex;
    align-items: center; gap: 8px; text-decoration: none;
  }
  .btn-primary { background: var(--accent); color: #fff; box-shadow: 0 0 32px #f9731630; }
  .btn-primary:hover { transform: translateY(-2px); box-shadow: 0 0 48px #f9731650; }
  .btn-outline { background: transparent; color: var(--text); border: 1px solid var(--border); }
  .btn-outline:hover { border-color: var(--accent); color: var(--accent); }
  .btn-sm { padding: 8px 16px; font-size: 12px; }
  .btn-green { background: var(--green); color: #fff; }
  .btn-green:hover { opacity: 0.9; }
  .btn-red { background: var(--red); color: #fff; }
  .btn-red:hover { opacity: 0.9; }
  .btn-blue { background: var(--blue); color: #fff; }
  .btn-blue:hover { opacity: 0.9; }

  /* ── CONTENT ── */
  .content { flex: 1; padding: 32px; max-width: 1000px; margin: 0 auto; width: 100%; }

  /* ── LANDING ── */
  #page-landing {
    background: radial-gradient(ellipse 80% 60% at 50% -10%, #f9731618 0%, transparent 60%), var(--bg);
    align-items: center; justify-content: center; text-align: center; padding: 40px 20px;
  }
  .hero-badge {
    display: inline-flex; align-items: center; gap: 8px;
    background: #f9731612; border: 1px solid #f9731628;
    padding: 6px 18px; border-radius: 100px;
    font-family: 'Syne', sans-serif; font-size: 11px; letter-spacing: 2px;
    text-transform: uppercase; color: var(--accent); margin-bottom: 36px;
  }
  .hero-title {
    font-family: 'Syne', sans-serif; font-size: clamp(44px, 9vw, 88px);
    font-weight: 800; line-height: 0.95; letter-spacing: -3px; margin-bottom: 20px;
  }
  .hero-title span { color: var(--accent); }
  .hero-sub { font-size: 16px; color: var(--muted); max-width: 420px; line-height: 1.6; margin: 0 auto 40px; }
  .landing-cards {
    display: grid; grid-template-columns: 1fr 1fr; gap: 16px;
    max-width: 520px; margin: 0 auto 0;
  }
  @media(max-width:520px) { .landing-cards { grid-template-columns: 1fr; } }
  .landing-card {
    background: var(--card); border: 1px solid var(--border);
    border-radius: 20px; padding: 28px 24px; cursor: pointer;
    transition: all 0.25s; text-align: left;
  }
  .landing-card:hover { border-color: var(--accent); transform: translateY(-3px); box-shadow: 0 12px 32px #0008; }
  .landing-card .lc-icon { font-size: 32px; margin-bottom: 14px; }
  .landing-card h3 { font-family: 'Syne', sans-serif; font-size: 18px; font-weight: 800; margin-bottom: 6px; }
  .landing-card p { font-size: 13px; color: var(--muted); line-height: 1.5; }
  .landing-card .lc-arrow {
    display: inline-block; margin-top: 16px; font-size: 13px;
    color: var(--accent); font-weight: 600;
  }

  /* ── FORM ── */
  .form-group { margin-bottom: 20px; }
  .form-group label { display: block; font-size: 12px; color: var(--muted); margin-bottom: 8px; font-weight: 500; letter-spacing: 0.5px; text-transform: uppercase; }
  .form-control {
    width: 100%; padding: 14px 16px;
    background: var(--card); border: 1px solid var(--border);
    border-radius: 12px; color: var(--text); font-size: 15px;
    font-family: 'DM Sans', sans-serif; outline: none; transition: border-color 0.2s;
  }
  .form-control:focus { border-color: var(--accent); }
  select.form-control option { background: var(--card); }

  .section-title { font-family: 'Syne', sans-serif; font-size: 26px; font-weight: 800; margin-bottom: 4px; }
  .section-sub { color: var(--muted); font-size: 13px; margin-bottom: 28px; }
  .divider { border: none; border-top: 1px solid var(--border); margin: 24px 0; }

  /* ── QR / TOKEN ── */
  .qr-card {
    background: var(--card); border: 1px solid var(--border);
    border-radius: 24px; padding: 36px; text-align: center;
    max-width: 420px; margin: 0 auto;
  }
  .token-number {
    font-family: 'Syne', sans-serif; font-size: 80px; font-weight: 800;
    color: var(--accent); line-height: 1; margin: 16px 0;
  }
  .qr-wrapper { background: #fff; border-radius: 16px; padding: 18px; display: inline-block; margin: 16px 0; }
  .status-badge {
    display: inline-flex; align-items: center; gap: 6px;
    padding: 6px 16px; border-radius: 100px; font-size: 13px; font-weight: 600;
  }
  .status-waiting   { background: #eab30818; color: var(--yellow); border: 1px solid #eab30838; }
  .status-preparing { background: #3b82f618; color: var(--blue);   border: 1px solid #3b82f638; }
  .status-ready     { background: #22c55e18; color: var(--green);  border: 1px solid #22c55e38; }
  .status-served    { background: #6b6b8a18; color: var(--muted);  border: 1px solid var(--border); }
  .status-cancelled { background: #ef444418; color: var(--red);    border: 1px solid #ef444438; }
  .pulse { animation: pulse 1.8s infinite; }
  @keyframes pulse { 0%,100%{opacity:1} 50%{opacity:0.4} }
  .timer { font-size: 13px; color: var(--muted); margin-top: 10px; }
  .timer span { color: var(--accent); font-weight: 700; }

  /* ── ADMIN LOGIN ── */
  #page-admin-login {
    align-items: center; justify-content: center;
    background: radial-gradient(ellipse 60% 50% at 50% 0%, #3b82f612 0%, transparent 60%), var(--bg);
  }
  .login-card {
    background: var(--card); border: 1px solid var(--border);
    border-radius: 24px; padding: 40px; max-width: 400px; width: 100%; margin: 20px;
  }
  .login-card .lock-icon { font-size: 40px; margin-bottom: 20px; }
  .login-card h2 { font-family: 'Syne', sans-serif; font-size: 24px; font-weight: 800; margin-bottom: 6px; }
  .login-card p { font-size: 13px; color: var(--muted); margin-bottom: 28px; }
  .error-msg { font-size: 13px; color: var(--red); margin-top: -12px; margin-bottom: 16px; display: none; }

  /* ── STAFF DASHBOARD ── */
  #page-staff { background: var(--bg); }
  .stats-row { display: grid; grid-template-columns: repeat(4, 1fr); gap: 12px; margin-bottom: 28px; }
  @media(max-width:640px) { .stats-row { grid-template-columns: repeat(2,1fr); } }
  .stat-card { background: var(--card); border: 1px solid var(--border); border-radius: var(--radius); padding: 18px; }
  .stat-val { font-family: 'Syne', sans-serif; font-size: 34px; font-weight: 800; color: var(--accent); }
  .stat-label { font-size: 12px; color: var(--muted); margin-top: 2px; }
  .token-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(300px, 1fr)); gap: 14px; }
  .token-card { background: var(--card); border: 1px solid var(--border); border-radius: var(--radius); padding: 20px; transition: border-color 0.2s; }
  .token-card:hover { border-color: var(--accent); }
  .token-header { display: flex; justify-content: space-between; align-items: flex-start; margin-bottom: 10px; }
  .token-num { font-family: 'Syne', sans-serif; font-size: 30px; font-weight: 800; color: var(--accent); }
  .token-meta { font-size: 12px; color: var(--muted); margin-bottom: 14px; line-height: 1.8; }
  .token-actions { display: flex; gap: 8px; flex-wrap: wrap; }
  .tabs { display: flex; gap: 4px; background: var(--card); border-radius: 12px; padding: 4px; margin-bottom: 20px; }
  .tab { flex: 1; padding: 9px; text-align: center; border-radius: 8px; cursor: pointer; font-size: 12px; font-weight: 500; transition: all 0.2s; color: var(--muted); border: none; background: transparent; font-family: 'DM Sans',sans-serif; }
  .tab.active { background: var(--accent); color: #fff; }
  .empty-state { text-align: center; padding: 60px 20px; color: var(--muted); grid-column: 1/-1; }
  .empty-state .ei { font-size: 40px; margin-bottom: 12px; }

  /* ── SCAN PAGE ── */
  #page-scan { background: var(--bg); }
  .scan-box { background: var(--card); border: 2px dashed var(--border); border-radius: 20px; padding: 48px 32px; text-align: center; margin-bottom: 20px; }
  .scan-icon { font-size: 56px; margin-bottom: 12px; }
  .manual-row { display: flex; gap: 10px; margin-top: 20px; }
  .manual-row .form-control { flex: 1; }

  /* ── NOW SERVING ── */
  .now-serving { background: linear-gradient(135deg, #f9731610, #3b82f610); border: 1px solid #f9731628; border-radius: var(--radius); padding: 20px; text-align: center; margin-bottom: 24px; }
  .counter-display { font-family: 'Syne', sans-serif; font-size: 72px; font-weight: 800; color: var(--accent); line-height: 1; margin: 8px 0; }

  /* ── TOAST ── */
  .toast-container { position: fixed; bottom: 20px; right: 20px; z-index: 999; display: flex; flex-direction: column; gap: 8px; }
  .toast { background: var(--card); border: 1px solid var(--border); border-radius: 10px; padding: 12px 18px; font-size: 13px; animation: slideIn 0.3s; max-width: 280px; display: flex; align-items: center; gap: 8px; }
  .toast.success { border-color: var(--green); }
  .toast.error { border-color: var(--red); }
  @keyframes slideIn { from{transform:translateX(100%);opacity:0} to{transform:translateX(0);opacity:1} }

  @media print {
    .navbar, .btn, .nav-links { display: none !important; }
    body { background: #fff; color: #000; }
    .qr-card { border: 2px solid #ddd; }
    .token-number { color: #f97316; }
  }
</style>
</head>
<body>

<!-- ██ LANDING ██ -->
<div id="page-landing" class="page active">
  <div class="hero-badge">⚡ QuickServe Token System</div>
  <h1 class="hero-title">No Queue.<br><span>Just</span> Token.</h1>
  <p class="hero-sub">Get a token instantly. Staff manages orders from a protected dashboard.</p>
  <div class="landing-cards">
    <div class="landing-card" onclick="goTo('page-customer')">
      <div class="lc-icon">📱</div>
      <h3>Get Token</h3>
      <p>Enter your name and receive a unique QR token in seconds.</p>
      <span class="lc-arrow">Customer →</span>
    </div>
    <div class="landing-card" onclick="goTo('page-admin-login')">
      <div class="lc-icon">🔐</div>
      <h3>Staff Panel</h3>
      <p>Admin login to manage and update order status in real time.</p>
      <span class="lc-arrow">Staff Login →</span>
    </div>
  </div>
</div>

<!-- ██ CUSTOMER ██ -->
<div id="page-customer" class="page">
  <nav class="navbar">
    <div class="nav-brand" onclick="goTo('page-landing')">⚡ QuickServe</div>
    <div class="nav-links">
      <button class="btn btn-sm btn-outline" onclick="goTo('page-landing')">← Home</button>
    </div>
  </nav>
  <div class="content" style="max-width:520px;">
    <div class="section-title">Get Your Token</div>
    <div class="section-sub">Enter your details and we'll generate your token instantly.</div>

    <div class="form-group">
      <label>Your Name *</label>
      <input type="text" id="cust-name" class="form-control" placeholder="e.g. Ravi Kumar">
    </div>
    <div class="form-group">
      <label>Mobile Number</label>
      <input type="tel" id="cust-phone" class="form-control" placeholder="e.g. 9876543210">
    </div>
    <div class="form-group">
      <label>Counter / Table</label>
      <select id="cust-counter" class="form-control">
        <option value="Takeaway">🥡 Takeaway</option>
        <option value="Table 1">🪑 Table 1</option>
        <option value="Table 2">🪑 Table 2</option>
        <option value="Table 3">🪑 Table 3</option>
        <option value="Table 4">🪑 Table 4</option>
        <option value="Table 5">🪑 Table 5</option>
      </select>
    </div>
    <div class="form-group">
      <label>Special Instructions</label>
      <input type="text" id="cust-note" class="form-control" placeholder="e.g. Less spicy, no onion">
    </div>

    <button class="btn btn-primary" style="width:100%;justify-content:center;font-size:15px;margin-top:8px;" onclick="placeOrder()">
      🎟️ Generate Token
    </button>
  </div>
</div>

<!-- ██ QR / TOKEN ██ -->
<div id="page-qr" class="page">
  <nav class="navbar">
    <div class="nav-brand" onclick="goTo('page-landing')">⚡ QuickServe</div>
    <div class="nav-links">
      <button class="btn btn-sm btn-outline" onclick="goTo('page-customer')">+ New Token</button>
      <button class="btn btn-sm btn-outline" onclick="window.print()">🖨️ Print</button>
    </div>
  </nav>
  <div class="content">
    <div class="qr-card">
      <div style="font-size:12px;color:var(--muted);letter-spacing:2px;text-transform:uppercase;">Your Token Number</div>
      <div class="token-number" id="qr-token-num">—</div>
      <div class="qr-wrapper"><div id="qrcode"></div></div>
      <div id="qr-status" class="status-badge status-waiting" style="margin:10px auto;display:inline-flex;">
        <span class="pulse">⏳</span> Waiting
      </div>
      <div class="timer" id="qr-timer"></div>
      <hr class="divider">
      <div style="text-align:left;">
        <div style="font-size:11px;color:var(--muted);margin-bottom:6px;text-transform:uppercase;letter-spacing:1px;">Details</div>
        <div id="qr-name" style="font-weight:600;font-size:16px;"></div>
        <div id="qr-counter" style="font-size:13px;color:var(--muted);margin-top:2px;"></div>
        <div id="qr-note" style="font-size:12px;color:var(--muted);margin-top:4px;"></div>
      </div>
      <div style="font-size:12px;color:var(--muted);margin-top:20px;">Show this token at the counter</div>
    </div>
  </div>
</div>

<!-- ██ ADMIN LOGIN ██ -->
<div id="page-admin-login" class="page">
  <div class="login-card">
    <div class="lock-icon">🔐</div>
    <h2>Staff Login</h2>
    <p>Enter your admin password to access the kitchen dashboard.</p>
    <div class="form-group">
      <label>Password</label>
      <input type="password" id="admin-pass" class="form-control" placeholder="Enter password" onkeydown="if(event.key==='Enter')loginAdmin()">
    </div>
    <div class="error-msg" id="login-error">Incorrect password. Try again.</div>
    <button class="btn btn-primary" style="width:100%;justify-content:center;" onclick="loginAdmin()">Login →</button>
    <button class="btn btn-outline" style="width:100%;justify-content:center;margin-top:10px;" onclick="goTo('page-landing')">← Back</button>
  </div>
</div>

<!-- ██ STAFF DASHBOARD ██ -->
<div id="page-staff" class="page">
  <nav class="navbar">
    <div class="nav-brand">⚡ QuickServe Staff</div>
    <div class="nav-links">
      <button class="btn btn-sm btn-outline" onclick="goTo('page-scan')">📷 Scan Token</button>
      <button class="btn btn-sm btn-red" onclick="logoutAdmin()">Logout</button>
    </div>
  </nav>
  <div class="content">
    <div style="display:flex;justify-content:space-between;align-items:flex-start;flex-wrap:wrap;gap:12px;margin-bottom:24px;">
      <div>
        <div class="section-title">Kitchen Dashboard</div>
        <div class="section-sub">Manage all orders in real time.</div>
      </div>
      <button class="btn btn-sm btn-outline" onclick="renderStaff()">🔄 Refresh</button>
    </div>

    <div class="now-serving" id="now-serving" style="display:none;">
      <div style="font-size:11px;color:var(--muted);letter-spacing:2px;text-transform:uppercase;">Now Serving</div>
      <div class="counter-display" id="now-serving-num"></div>
      <div id="now-serving-name" style="color:var(--muted);font-size:13px;"></div>
    </div>

    <div class="stats-row" id="stats-row"></div>

    <div class="tabs" id="staff-tabs">
      <button class="tab active" onclick="filterStaff('all',this)">All</button>
      <button class="tab" onclick="filterStaff('waiting',this)">⏳ Waiting</button>
      <button class="tab" onclick="filterStaff('preparing',this)">🔥 Preparing</button>
      <button class="tab" onclick="filterStaff('ready',this)">✅ Ready</button>
      <button class="tab" onclick="filterStaff('served',this)">📦 Served</button>
    </div>

    <div class="token-grid" id="staff-token-grid"></div>
  </div>
</div>

<!-- ██ SCAN PAGE ██ -->
<div id="page-scan" class="page">
  <nav class="navbar">
    <div class="nav-brand">⚡ QuickServe</div>
    <div class="nav-links">
      <button class="btn btn-sm btn-outline" onclick="goTo('page-staff')">📋 Dashboard</button>
    </div>
  </nav>
  <div class="content" style="max-width:520px;">
    <div class="section-title">Scan Token</div>
    <div class="section-sub">Enter token number to look up an order.</div>
    <div class="scan-box">
      <div class="scan-icon">📷</div>
      <div style="font-size:15px;font-weight:600;margin-bottom:6px;">QR Scanner</div>
      <div style="font-size:13px;color:var(--muted);">Use a QR scanner app or enter token below</div>
      <div class="manual-row">
        <input type="number" id="scan-input" class="form-control" placeholder="Enter token number">
        <button class="btn btn-primary btn-sm" onclick="lookupToken()">Search</button>
      </div>
    </div>
    <div id="scan-result" style="display:none;">
      <div class="token-card">
        <div class="token-header">
          <div>
            <div style="font-size:11px;color:var(--muted);">TOKEN</div>
            <div class="token-num" id="scan-tok-num"></div>
          </div>
          <div id="scan-tok-status"></div>
        </div>
        <div class="token-meta" id="scan-tok-meta"></div>
        <div style="font-size:13px;font-weight:600;color:var(--accent);margin-bottom:14px;" id="scan-tok-info"></div>
        <div class="token-actions" id="scan-tok-actions"></div>
      </div>
    </div>
  </div>
</div>

<div class="toast-container" id="toast-container"></div>

<script>
// ── DATA ──
let orders = JSON.parse(localStorage.getItem('qs_orders') || '[]');
let tokenCounter = parseInt(localStorage.getItem('qs_token') || '1');
let staffFilter = 'all';
let currentQrToken = null;
let statusTimer = null;

const ADMIN_PASSWORD = 'admin123';

function saveOrders() {
  localStorage.setItem('qs_orders', JSON.stringify(orders));
  localStorage.setItem('qs_token', tokenCounter.toString());
}

// ── NAVIGATION ──
function goTo(pageId) {
  if (pageId === 'page-staff' || pageId === 'page-scan') {
    if (localStorage.getItem('qs_admin') !== 'true') {
      goTo('page-admin-login');
      return;
    }
  }
  document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
  document.getElementById(pageId).classList.add('active');
  if (pageId === 'page-staff') renderStaff();
  if (pageId === 'page-customer') {
    document.getElementById('cust-name').value = '';
    document.getElementById('cust-phone').value = '';
    document.getElementById('cust-note').value = '';
  }
  window.scrollTo(0, 0);
}

// ── ADMIN LOGIN ──
function loginAdmin() {
  const pass = document.getElementById('admin-pass').value;
  const errEl = document.getElementById('login-error');
  if (pass === ADMIN_PASSWORD) {
    localStorage.setItem('qs_admin', 'true');
    errEl.style.display = 'none';
    document.getElementById('admin-pass').value = '';
    toast('Welcome, Staff! 👋', 'success');
    document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
    document.getElementById('page-staff').classList.add('active');
    renderStaff();
  } else {
    errEl.style.display = 'block';
  }
}

function logoutAdmin() {
  localStorage.removeItem('qs_admin');
  toast('Logged out', 'success');
  goTo('page-landing');
}

// ── PLACE ORDER ──
function placeOrder() {
  const name = document.getElementById('cust-name').value.trim();
  if (!name) { toast('Please enter your name', 'error'); return; }

  const token = tokenCounter++;
  const order = {
    token,
    name,
    phone: document.getElementById('cust-phone').value.trim(),
    counter: document.getElementById('cust-counter').value,
    note: document.getElementById('cust-note').value.trim(),
    status: 'waiting',
    createdAt: Date.now(),
    updatedAt: Date.now(),
  };

  orders.push(order);
  saveOrders();
  showQr(order);
  document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
  document.getElementById('page-qr').classList.add('active');
  window.scrollTo(0, 0);
  toast('Token generated! 🎉', 'success');
}

// ── QR PAGE ──
function showQr(order) {
  currentQrToken = order.token;
  document.getElementById('qr-token-num').textContent = '#' + String(order.token).padStart(3, '0');
  document.getElementById('qr-name').textContent = order.name;
  document.getElementById('qr-counter').textContent = order.counter + (order.phone ? ' • ' + order.phone : '');
  document.getElementById('qr-note').textContent = order.note ? '📝 ' + order.note : '';

  const qrEl = document.getElementById('qrcode');
  qrEl.innerHTML = '';
  new QRCode(qrEl, {
    text: JSON.stringify({ token: order.token, name: order.name }),
    width: 200, height: 200,
    colorDark: '#f97316', colorLight: '#ffffff',
    correctLevel: QRCode.CorrectLevel.M
  });

  updateQrStatus(order);
  if (statusTimer) clearInterval(statusTimer);
  statusTimer = setInterval(() => {
    const o = orders.find(x => x.token === currentQrToken);
    if (o) updateQrStatus(o);
  }, 2000);
}

function updateQrStatus(order) {
  const statusEl = document.getElementById('qr-status');
  const timerEl = document.getElementById('qr-timer');
  const map = {
    waiting:   ['status-waiting',   '⏳', 'Waiting', true],
    preparing: ['status-preparing', '🔥', 'Preparing', true],
    ready:     ['status-ready',     '✅', 'Ready for Pickup!', false],
    served:    ['status-served',    '📦', 'Served', false],
    cancelled: ['status-cancelled', '❌', 'Cancelled', false],
  };
  const [cls, icon, label, pulse] = map[order.status] || ['status-waiting','⏳','Waiting',true];
  statusEl.className = 'status-badge ' + cls;
  statusEl.innerHTML = `<span${pulse?' class="pulse"':''}>${icon}</span> ${label}`;
  const elapsed = Math.floor((Date.now() - order.createdAt) / 1000);
  const m = Math.floor(elapsed / 60), s = elapsed % 60;
  timerEl.innerHTML = `Elapsed: <span>${m}m ${s}s</span>`;
}

// ── SCAN ──
function lookupToken() {
  const num = parseInt(document.getElementById('scan-input').value);
  const order = orders.find(o => o.token === num);
  const resEl = document.getElementById('scan-result');
  if (!order) { toast('Token not found', 'error'); resEl.style.display = 'none'; return; }
  resEl.style.display = 'block';
  renderScanCard(order);
}

function renderScanCard(order) {
  document.getElementById('scan-tok-num').textContent = '#' + String(order.token).padStart(3, '0');
  document.getElementById('scan-tok-status').innerHTML = statusBadge(order.status);
  document.getElementById('scan-tok-meta').innerHTML =
    `<strong>${order.name}</strong> • ${order.counter}` +
    (order.phone ? ` • 📞 ${order.phone}` : '') +
    (order.note ? `<br>📝 ${order.note}` : '');
  document.getElementById('scan-tok-info').textContent =
    'Created: ' + new Date(order.createdAt).toLocaleTimeString();
  document.getElementById('scan-tok-actions').innerHTML = getActionButtons(order, true);
}

// ── STAFF DASHBOARD ──
function renderStaff() {
  const waiting   = orders.filter(o => o.status === 'waiting').length;
  const preparing = orders.filter(o => o.status === 'preparing').length;
  const ready     = orders.filter(o => o.status === 'ready').length;
  const served    = orders.filter(o => o.status === 'served').length;

  document.getElementById('stats-row').innerHTML = `
    <div class="stat-card"><div class="stat-val" style="color:var(--yellow)">${waiting}</div><div class="stat-label">⏳ Waiting</div></div>
    <div class="stat-card"><div class="stat-val" style="color:var(--blue)">${preparing}</div><div class="stat-label">🔥 Preparing</div></div>
    <div class="stat-card"><div class="stat-val" style="color:var(--green)">${ready}</div><div class="stat-label">✅ Ready</div></div>
    <div class="stat-card"><div class="stat-val" style="color:var(--muted)">${served}</div><div class="stat-label">📦 Served</div></div>
  `;
  filterStaff(staffFilter);
}

function filterStaff(filter, btn) {
  staffFilter = filter;
  if (btn) {
    document.querySelectorAll('#staff-tabs .tab').forEach(t => t.classList.remove('active'));
    btn.classList.add('active');
  }
  let filtered = [...orders].reverse();
  if (filter !== 'all') filtered = filtered.filter(o => o.status === filter);
  const grid = document.getElementById('staff-token-grid');
  if (!filtered.length) {
    grid.innerHTML = `<div class="empty-state"><div class="ei">🍽️</div><div>No orders found</div></div>`;
    return;
  }
  grid.innerHTML = filtered.map(order => {
    const elapsed = Math.floor((Date.now() - order.createdAt) / 60000);
    return `
    <div class="token-card">
      <div class="token-header">
        <div>
          <div style="font-size:11px;color:var(--muted);">TOKEN</div>
          <div class="token-num">#${String(order.token).padStart(3,'0')}</div>
        </div>
        ${statusBadge(order.status)}
      </div>
      <div class="token-meta">
        <strong>${order.name}</strong> • ${order.counter}
        ${order.phone ? ` • 📞 ${order.phone}` : ''}
        ${order.note ? `<br>📝 ${order.note}` : ''}
        <br>⏱ ${elapsed < 1 ? 'Just now' : elapsed + ' min ago'}
      </div>
      <div class="token-actions">${getActionButtons(order, false)}</div>
    </div>`;
  }).join('');
}

// ── HELPERS ──
function statusBadge(status) {
  const map = {
    waiting:   ['status-waiting',   '⏳ Waiting'],
    preparing: ['status-preparing', '🔥 Preparing'],
    ready:     ['status-ready',     '✅ Ready'],
    served:    ['status-served',    '📦 Served'],
    cancelled: ['status-cancelled', '❌ Cancelled'],
  };
  const [cls, label] = map[status] || ['',''];
  return `<span class="status-badge ${cls}" style="font-size:11px;padding:4px 12px;">${label}</span>`;
}

function getActionButtons(order, isScan) {
  const t = order.token;
  let b = '';
  if (order.status === 'waiting')   b += `<button class="btn btn-sm btn-blue"  onclick="updateStatus(${t},'preparing',${isScan})">🔥 Preparing</button>`;
  if (order.status === 'preparing') b += `<button class="btn btn-sm btn-green" onclick="updateStatus(${t},'ready',${isScan})">✅ Mark Ready</button>`;
  if (order.status === 'ready')     b += `<button class="btn btn-sm btn-green" onclick="updateStatus(${t},'served',${isScan})">📦 Served</button>`;
  if (['waiting','preparing','ready'].includes(order.status))
    b += `<button class="btn btn-sm btn-red" onclick="updateStatus(${t},'cancelled',${isScan})">❌ Cancel</button>`;
  return b;
}

function updateStatus(token, status, isScan) {
  const order = orders.find(o => o.token === token);
  if (!order) return;
  order.status = status;
  order.updatedAt = Date.now();
  saveOrders();

  const labels = { preparing:'🔥 Preparing', ready:'✅ Ready!', served:'📦 Served', cancelled:'❌ Cancelled' };
  toast(`Token #${String(token).padStart(3,'0')}: ${labels[status]}`, 'success');

  if (isScan) renderScanCard(order);
  else renderStaff();

  if (status === 'ready') {
    document.getElementById('now-serving').style.display = 'block';
    document.getElementById('now-serving-num').textContent = '#' + String(token).padStart(3,'0');
    document.getElementById('now-serving-name').textContent = order.name + ' — ' + order.counter;
  }
}

function toast(msg, type) {
  const c = document.getElementById('toast-container');
  const t = document.createElement('div');
  t.className = 'toast ' + (type || 'success');
  t.textContent = (type === 'error' ? '❌ ' : '✅ ') + msg;
  c.appendChild(t);
  setTimeout(() => t.remove(), 3200);
}

// ── AUTO REFRESH ──
setInterval(() => {
  if (document.getElementById('page-staff').classList.contains('active')) renderStaff();
}, 5000);

document.getElementById('scan-input').addEventListener('keydown', e => {
  if (e.key === 'Enter') lookupToken();
});
</script>
</body>
</html>
