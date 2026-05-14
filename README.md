<!DOCTYPE html>
<html lang="ar">
<head>
  <meta charset="UTF-8">
  <title>Al King - الموسوعة الإسلامية</title>
  <style>
    body {
      font-family: 'Tahoma', sans-serif;
      background: linear-gradient(to right, #0f2027, #203a43, #2c5364);
      color: white;
      text-align: center;
      margin: 0;
      padding: 0;
    }
    .welcome {
      margin-top: 100px;
    }
    .welcome h1 {
      font-size: 50px;
      color: gold;
    }
    .profile {
      width: 200px;
      border: 5px solid gold;
      border-radius: 50%;
    }
    .intro {
      font-size: 20px;
      margin: 20px 0;
    }
    .btn {
      background: gold;
      color: black;
      padding: 10px 20px;
      text-decoration: none;
      border-radius: 10px;
      font-weight: bold;
    }
    .login-box {
      margin-top: 100px;
    }
    .login-box input {
      display: block;
      margin: 10px auto;
      padding: 10px;
      width: 250px;
    }
    .login-box button {
      background: gold;
      color: black;
      padding: 10px 20px;
      border: none;
      border-radius: 10px;
      font-weight: bold;
    }
  </style>
</head>
<body>
  <div class="welcome">
    <h1>Al King</h1>
    <img src="your-photo.jpg" alt="صورتك" class="profile">
    <p class="intro">مرحبًا بك في أكبر موسوعة إسلامية في التاريخ</p>
    <a href="#login" class="btn">تسجيل الدخول</a>
  </div>

  <div id="login" class="login-box">
    <h2>تسجيل الدخول</h2>
    <form>
      <input type="text" placeholder="الاسم" required>
      <input type="email" placeholder="البريد الإلكتروني" required>
      <input type="password" placeholder="كلمة السر" required>
      <button type="submit">دخول</button>
    </form>
  </div>
</body>
</html>
