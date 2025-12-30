<!DOCTYPE html>
<html lang="bn">
<head>
  <meta charset="UTF-8">
  <title>Legend Member Dashboard</title>
  <style>
    body { font-family: Arial; background: #f4f4f4; margin: 0; }
    header { background: #1a1a1a; color: #fff; padding: 20px; text-align: center; }
    .container { max-width: 900px; margin: 30px auto; background: #fff; padding: 20px; border-radius: 10px; }
    .avatar { width: 100px; height: 100px; border-radius: 50%; margin-bottom: 10px; }
    .button { display: inline-block; padding: 10px 20px; margin: 5px; background: #1a73e8; color: #fff; border: none; border-radius: 5px; cursor: pointer; }
    .button:hover { background: #155ab6; }
    .section { margin-bottom: 30px; }
    input[type=text], input[type=password] { width: 100%; padding: 10px; margin: 5px 0 10px; border-radius: 5px; border: 1px solid #ccc; }
  </style>
</head>
<body>

<header>
  <h1>Legend Member Dashboard</h1>
</header>

<div class="container">

  <!-- Avatar -->
  <div class="section" style="text-align:center;">
    <img src="https://via.placeholder.com/100" alt="Avatar" class="avatar">
    <h3>Username</h3>
  </div>

  <!-- Login / Register -->
  <div class="section">
    <h2>Login</h2>
    <input type="text" placeholder="Username" id="loginUser">
    <input type="password" placeholder="Password" id="loginPass">
    <button class="button" onclick="alert('Login Success')">Login</button>
  </div>

  <div class="section">
    <h2>Register</h2>
    <input type="text" placeholder="Username" id="regUser">
    <input type="password" placeholder="Password" id="regPass">
    <button class="button" onclick="alert('Register Success')">Register</button>
  </div>

  <!-- Deposit / Withdraw -->
  <div class="section">
    <h2>Deposit</h2>
    <input type="text" placeholder="Amount" id="depositAmt">
    <button class="button" onclick="alert('Deposit Success')">Deposit</button>
  </div>

  <div class="section">
    <h2>Withdraw</h2>
    <input type="text" placeholder="Amount" id="withdrawAmt">
    <button class="button" onclick="alert('Withdraw Success')">Withdraw</button>
  </div>

  <!-- Referral -->
  <div class="section">
    <h2>Referral Link</h2>
    <input type="text" value="https://example.com/?invite=YOURCODE" readonly>
    <button class="button" onclick="alert('Link Copied')">Copy Link</button>
  </div>

</div>

</body>
</html>
