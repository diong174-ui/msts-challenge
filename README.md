# msts-challenge
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>MSTS Challenge</title>

  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: Arial, sans-serif;
      background: #080808;
      color: #f5f5f5;
      min-height: 100vh;
    }

    .header {
      padding: 24px 20px;
      border-bottom: 1px solid #292929;
      background: #0d0d0d;
    }

    .logo {
      font-size: 24px;
      font-weight: 800;
      letter-spacing: 3px;
    }

    .gold {
      color: #d6b45c;
    }

    .container {
      max-width: 900px;
      margin: auto;
      padding: 24px 18px 40px;
    }

    .welcome {
      margin-bottom: 24px;
    }

    .welcome h1 {
      font-size: 25px;
      margin-bottom: 8px;
    }

    .muted {
      color: #8f8f8f;
      font-size: 14px;
    }

    .balance-card {
      background: linear-gradient(135deg, #17130a, #0e0e0e);
      border: 1px solid #8e702f;
      border-radius: 18px;
      padding: 24px;
      margin-bottom: 18px;
    }

    .balance-title {
      color: #aaa;
      font-size: 13px;
      margin-bottom: 8px;
    }

    .balance {
      font-size: 38px;
      font-weight: 700;
      margin-bottom: 10px;
    }

    .profit {
      color: #d6b45c;
      font-size: 15px;
    }

    .grid {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 14px;
      margin-bottom: 22px;
    }

    .card {
      background: #111;
      border: 1px solid #292929;
      border-radius: 15px;
      padding: 18px;
    }

    .card-title {
      color: #888;
      font-size: 13px;
      margin-bottom: 10px;
    }

    .card-value {
      font-size: 21px;
      font-weight: 700;
    }

    .challenge {
      background: #111;
      border: 1px solid #292929;
      border-radius: 18px;
      padding: 20px;
      margin-bottom: 22px;
    }

    .challenge-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 18px;
    }

    .status {
      color: #d6b45c;
      border: 1px solid #8e702f;
      padding: 5px 9px;
      border-radius: 20px;
      font-size: 12px;
    }

    .progress-bg {
      height: 9px;
      background: #292929;
      border-radius: 20px;
      overflow: hidden;
      margin: 12px 0 8px;
    }

    .progress {
      width: 12.5%;
      height: 100%;
      background: #d6b45c;
    }

    .progress-text {
      display: flex;
      justify-content: space-between;
      color: #888;
      font-size: 12px;
    }

    .buttons {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 12px;
    }

    button {
      border: 1px solid #3a3a3a;
      background: #151515;
      color: white;
      padding: 15px;
      border-radius: 12px;
      font-size: 14px;
      cursor: pointer;
    }

    button:hover {
      border-color: #d6b45c;
      color: #d6b45c;
    }

    .primary {
      background: #d6b45c;
      color: #080808;
      border-color: #d6b45c;
      font-weight: 700;
    }

    .primary:hover {
      background: #e4c878;
      color: #080808;
    }

    .footer {
      text-align: center;
      color: #555;
      font-size: 12px;
      margin-top: 35px;
    }

    @media (max-width: 600px) {
      .grid,
      .buttons {
        grid-template-columns: 1fr;
      }

      .balance {
        font-size: 31px;
      }
    }
  </style>
</head>

<body>

  <div class="header">
    <div class="logo">
      MSTS <span class="gold">CHALLENGE</span>
    </div>
  </div>

  <main class="container">

    <section class="welcome">
      <h1>Welcome to MSTS</h1>
      <p class="muted">Your challenge dashboard</p>
    </section>

    <section class="balance-card">
      <div class="balance-title">ACCOUNT BALANCE</div>
      <div class="balance">$100,000.00</div>
      <div class="profit">+$1,250.00 &nbsp; +1.25%</div>
    </section>

    <section class="grid">

      <div class="card">
        <div class="card-title">EQUITY</div>
        <div class="card-value">$101,250</div>
      </div>

      <div class="card">
        <div class="card-title">TODAY'S P/L</div>
        <div class="card-value">+$420</div>
      </div>

      <div class="card">
        <div class="card-title">DAILY LOSS</div>
        <div class="card-value">$420 / $5,000</div>
      </div>

      <div class="card">
        <div class="card-title">MAX LOSS</div>
        <div class="card-value">$420 / $10,000</div>
      </div>

    </section>

    <section class="challenge">

      <div class="challenge-header">
        <div>
          <strong>Challenge — Phase 1</strong>
          <p class="muted">Profit Target</p>
        </div>

        <div class="status">ACTIVE</div>
      </div>

      <div class="progress-bg">
        <div class="progress"></div>
      </div>

      <div class="progress-text">
        <span>$1,250</span>
        <span>$10,000 Target</span>
      </div>

    </section>

    <section class="buttons">

      <button class="primary" onclick="showMessage('Dashboard')">
        📊 Dashboard
      </button>

      <button onclick="showMessage('Challenge')">
        🎯 My Challenge
      </button>

      <button onclick="showMessage('Statistics')">
        📈 Statistics
      </button>

      <button onclick="showMessage('Leaderboard')">
        🏆 Leaderboard
      </button>

    </section>

    <div class="footer">
      © 2026 MSTS Challenge
    </div>

  </main>

  <script>
    function showMessage(page) {
      alert(page + " — coming soon");
    }
  </script>

</body>
</html>
