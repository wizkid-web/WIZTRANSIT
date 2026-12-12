[app.js](https://github.com/user-attachments/files/36271657/app.js)
const form = document.getElementById("sendForm");
const result = document.getElementById("transferResult");
const requestResult = document.getElementById("requestResult");
const toast = document.getElementById("toast");

function notify(message) {
  toast.textContent = message;
  toast.classList.add("show");
  window.setTimeout(() => toast.classList.remove("show"), 2600);
}

form.addEventListener("submit", (event) => {
  event.preventDefault();
  const country = document.getElementById("toCountry").value;
  const amount = Number(document.getElementById("amount").value);
  const payout = document.getElementById("payout").value;
  if (!country || !payout || !Number.isFinite(amount) || amount <= 0) {
    result.hidden = false;
    result.textContent = "Please choose a destination, enter an amount and select a payout method.";
    return;
  }
  result.hidden = false;
  result.innerHTML = `<strong>Demo transfer preview created</strong>Destination: ${escapeText(country)} · Amount entered: SLE ${amount.toFixed(2)} · Payout preference: ${escapeText(payout)}.<br><b>No money has been sent.</b> This preview does not reserve funds, calculate a live exchange rate or create a real transaction.`;
  notify("Demo preview only — no money moved.");
});

document.getElementById("requestBtn").addEventListener("click", () => {
  requestResult.hidden = false;
  requestResult.textContent = "Demo payment request: WIZTRANSIT would generate a secure request link after account verification and payment-partner setup. No link or payment request has been created.";
  notify("Demo receiving flow opened.");
});

function escapeText(value) {
  return String(value).replace(/[&<>"']/g, char => ({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[char]));
}
[styles.css](https://github.com/user-attachments/files/36271658/styles.css)
[index.html](https://github.com/user-attachments/files/36271662/index.html)
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="theme-color" content="#102d35">
  <title>WIZTRANSIT — Global Money Movement</title>
  <meta name="description" content="WIZTRANSIT international money transfer app prototype. Demo only; no real money moves.">
  <link rel="stylesheet" href="styles.css">
</head>
<body>
  <div class="demo-banner">DEMO PROTOTYPE · NO REAL MONEY IS SENT OR RECEIVED</div>
  <header class="topbar">
    <a class="brand" href="#"><span class="brand-mark">W</span><span>WIZ<span class="gold">TRANSIT</span><small>MOVE MONEY WITH CONFIDENCE</small></span></a>
    <nav><a href="#send">Send</a><a href="#receive">Receive</a><a href="#activity">Activity</a></nav>
    <button class="profile" aria-label="Demo profile">WB</button>
  </header>

  <main class="layout">
    <aside class="sidebar">
      <div class="user-card"><div class="avatar">WB</div><div><strong>Welcome to WIZTRANSIT</strong><small>Demo account</small></div></div>
      <a class="side-link active" href="#overview">▦ <span>Overview</span></a>
      <a class="side-link" href="#send">↗ <span>Send money</span></a>
      <a class="side-link" href="#receive">↙ <span>Receive money</span></a>
      <a class="side-link" href="#activity">◷ <span>Transactions</span></a>
      <div class="side-note"><strong>Built for connection.</strong><p>Start in Sierra Leone. Connect to the world.</p></div>
      <small class="side-foot">WIZTRANSIT © 2026</small>
    </aside>

    <section class="content" id="overview">
      <div class="welcome-row"><div><p class="eyebrow">YOUR GLOBAL MONEY SPACE</p><h1>Good day. <span>Welcome aboard.</span></h1><p class="muted">Explore the WIZTRANSIT experience using this interactive demo.</p></div><span class="demo-pill">● DEMO MODE</span></div>

      <div class="notice"><span class="notice-icon">i</span><div><strong>Prototype notice</strong><p>This is a design preview. Balances, transfer previews and activity are sample data. It is not connected to banks, Orange Money, Afrimoney or any payment network.</p></div></div>

      <div class="summary-grid">
        <article class="summary-card balance-card"><div class="card-top"><span>Demo wallet balance</span><span class="wallet-icon">◈</span></div><div class="balance">SLE 2,500.00</div><small>Illustrative balance · not real funds</small><div class="balance-bottom"><span>WIZTRANSIT WALLET</span><span>•••• 2048</span></div></article>
        <article class="summary-card"><div class="card-top"><span>Sent this month</span><span class="mini-icon">↗</span></div><div class="stat">SLE 850.00</div><small class="muted">Sample activity only</small><div class="stat-foot">Across 3 demo transfers</div></article>
        <article class="summary-card"><div class="card-top"><span>Received this month</span><span class="mini-icon">↙</span></div><div class="stat">SLE 1,200.00</div><small class="muted">Sample activity only</small><div class="stat-foot">Across 2 demo transfers</div></article>
      </div>

      <div class="quick-grid">
        <a class="quick-card" href="#send"><span class="quick-icon">↗</span><span><strong>Send money</strong><small>Preview an international transfer</small></span><b>→</b></a>
        <a class="quick-card" href="#receive"><span class="quick-icon">↙</span><span><strong>Receive money</strong><small>See how receiving could work</small></span><b>→</b></a>
      </div>

      <section class="panel transfer-panel" id="send">
        <div class="panel-heading"><div><p class="eyebrow">INTERNATIONAL PAYMENTS</p><h2>Send money</h2><p class="muted">Create a sample transfer preview.</p></div><span class="round-icon">↗</span></div>
        <form id="sendForm">
          <div class="form-grid">
            <label>Sending from<select id="fromCountry"><option value="Sierra Leone">Sierra Leone</option></select></label>
            <label>Sending to<select id="toCountry"><option value="">Choose a country</option><option>Ghana</option><option>Nigeria</option><option>Liberia</option><option>Guinea</option><option>United Kingdom</option><option>United States</option><option>Canada</option><option>Gambia</option><option>Senegal</option><option>Kenya</option><option>South Africa</option></select></label>
            <label>Amount to send<input id="amount" type="number" min="1" step="0.01" placeholder="e.g. 250" required></label>
            <label>Currency<select id="currency"><option value="SLE">SLE — Sierra Leonean Leone</option></select></label>
            <label class="full">How should the recipient receive it?<select id="payout"><option value="">Choose a payout method</option><option>Bank deposit (future integration)</option><option>Mobile money (future integration)</option><option>Cash pickup (future integration)</option></select></label>
          </div>
          <div class="form-actions"><p class="muted tiny">No live exchange rate or fee is available in this demo.</p><button class="primary-btn" type="submit">Preview demo transfer <span>→</span></button></div>
        </form>
        <div id="transferResult" class="result-box" aria-live="polite" hidden></div>
      </section>

      <section class="panel receive-panel" id="receive">
        <div class="panel-heading"><div><p class="eyebrow">INCOMING PAYMENTS</p><h2>Receive money</h2><p class="muted">A preview of a future receiving feature.</p></div><span class="round-icon">↙</span></div>
        <div class="receive-content"><div class="receive-art">W</div><div><strong>Get ready to receive globally</strong><p class="muted">A live version could provide verified receiving details or a secure payment request after the service is licensed and connected to approved payment partners.</p><button class="outline-btn" id="requestBtn">Preview payment request</button></div></div>
        <div id="requestResult" class="request-result" hidden aria-live="polite"></div>
      </section>

      <section class="panel" id="activity">
        <div class="panel-heading"><div><p class="eyebrow">YOUR RECORD</p><h2>Recent activity</h2></div><a class="view-link" href="#activity">Demo history</a></div>
        <div class="activity-list" id="activityList">
          <div class="activity-row"><span class="activity-icon incoming">↙</span><span class="activity-desc"><strong>Sample incoming transfer</strong><small>Demo · 08 Dec 2026</small></span><strong class="positive">+ SLE 700.00</strong><span class="status">Sample</span></div>
          <div class="activity-row"><span class="activity-icon outgoing">↗</span><span class="activity-desc"><strong>Sample outgoing transfer</strong><small>Demo · 04 Dec 2026</small></span><strong class="negative">− SLE 250.00</strong><span class="status">Sample</span></div>
          <div class="activity-row"><span class="activity-icon incoming">↙</span><span class="activity-desc"><strong>Sample incoming transfer</strong><small>Demo · 01 Dec 2026</small></span><strong class="positive">+ SLE 500.00</strong><span class="status">Sample</span></div>
        </div>
      </section>

      <footer><span>© 2026 WIZTRANSIT</span><span>Prototype only · Not a financial service</span><a href="#overview">Back to top ↑</a></footer>
    </section>
  </main>
  <div class="toast" id="toast" role="status" aria-live="polite"></div>
  <script src="app.js"></script>
</body>
</html>
