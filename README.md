<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <title>Clothes Shop</title>
  <style>
    body { font-family: 'Tahoma', Arial, sans-serif; margin:0; background:#f0f2f5; color:#222; }
    header {
      background: linear-gradient(90deg,#ff6f61,#ff9966);
      color:#fff; padding:18px 12px; text-align:center;
      box-shadow:0 4px 8px rgba(0,0,0,0.12);
    }
    .logo-wrap { display:flex; align-items:center; justify-content:center; gap:12px; }
    .logo-svg { width:70px; height:70px; border-radius:50%; background:rgba(255,255,255,0.12); display:flex; align-items:center; justify-content:center; box-shadow:0 3px 6px rgba(0,0,0,0.25); }
    .logo-svg svg { width:46px; height:46px; }
    h1 { margin:6px 0 2px; font-size:22px; }
    nav { margin-top:8px; }
    nav a { color:#fff; margin:0 10px; text-decoration:none; font-weight:700; opacity:0.95; }
    nav a:hover { opacity:1; transform:translateY(-1px); transition:0.15s; }

    .container { padding:20px; max-width:1100px; margin:18px auto; }
    h2 { color:#ff6f61; text-align:center; margin:4px 0 12px; }

    table { width:100%; border-collapse:collapse; background:#fff; border-radius:10px; overflow:hidden; box-shadow:0 6px 18px rgba(10,10,10,0.06); }
    th, td { padding:14px; text-align:center; }
    th { background:#ff6f61; color:#fff; font-weight:700; }
    tr:nth-child(even) td { background:#fbfbfb; }
    tr:hover td { background:#fff0ee; }

    footer { background:#222; color:#fff; text-align:center; padding:14px; margin-top:18px; }
    @media (max-width:600px){
      th, td { padding:10px; font-size:14px; }
      .logo-svg { width:56px; height:56px; }
    }
  </style>
</head>
<body>
  <header>
    <div class="logo-wrap">
      <div class="logo-svg" aria-hidden="true">
        <!-- لوجو SVG بسيط داخل الصفحة (مش محتاج ملف خارجي) -->
        <svg viewBox="0 0 64 64" xmlns="http://www.w3.org/2000/svg" fill="none">
          <circle cx="32" cy="32" r="30" fill="#ffffff" opacity="0.12"/>
          <path d="M20 40c2-6 6-10 12-10s10 4 12 10" stroke="#fff" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"/>
          <path d="M18 26c3-6 9-10 14-10s11 4 14 10" stroke="#fff" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"/>
        </svg>
      </div>
      <div>
        <h1>Clothes Shop</h1>
        <nav>
          <a href="#">الرئيسية</a>
          <a href="#">المنتجات</a>
          <a href="#">عن المتجر</a>
          <a href="#">تواصل معنا</a>
        </nav>
      </div>
    </div>
  </header>

  <div class="container">
    <h2>📋 بيانات العميل</h2>
    <table>
      <thead>
        <tr>
          <th>الاسم</th>
          <th>العنوان</th>
          <th>البريد الإلكتروني</th>
          <th>رقم الهاتف</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td>أحمد محمد</td>
          <td>القاهرة - مصر</td>
          <td>ahmed@example.com</td>
          <td>01012345678</td>
        </tr>
      </tbody>
    </table>
  </div>

  <footer>
    <p>© 2025 Clothes Shop. All Rights Reserved.</p>
  </footer>
</body>
</html>      box-shadow: 0 3px 6px rgba(0,0,0,0.3);
    }
    nav a {
      color: white;
      margin: 0 15px;
      text-decoration: none;
      font-weight: bold;
      transition: 0.3s;
    }
    nav a:hover {
      color: #222;
    }
    .container {
      padding: 20px;
    }
    h2 {
      color: #ff6f61;
      margin-bottom: 10px;
      text-align: center;
    }
    table {
      width: 100%;
      border-collapse: collapse;
      margin-top: 20px;
      background: #fff;
      border-radius: 10px;
      overflow: hidden;
      box-shadow: 0 4px 8px rgba(0,0,0,0.1);
    }
    th, td {
      padding: 14px;
      text-align: center;
    }
    th {
      background: #ff6f61;
      color: white;
      font-size: 16px;
    }
    tr:nth-child(even) {
      background: #f9f9f9;
    }
    tr:hover {
      background: #ffe6e1;
    }
    footer {
      background: #222;
      color: white;
      text-align: center;
      padding: 15px;
      margin-top: 20px;
    }
  </style>
</head>
<body>
  <header>
    <!-- ضع اسم ملف اللوجو هنا -->
    <img src="logo.png" alt="Logo">
    <h1>Clothes Shop</h1>
    <nav>
      <a href="#">الرئيسية</a>
      <a href="#">المنتجات</a>
      <a href="#">عن المتجر</a>
      <a href="#">تواصل معنا</a>
    </nav>
  </header>

  <div class="container">
    <h2>📋 بيانات العميل</h2>
    <table>
      <tr>
        <th>الاسم</th>
        <th>العنوان</th>
        <th>البريد الإلكتروني</th>
        <th>رقم الهاتف</th>
      </tr>
      <tr>
        <td>أحمد محمد</td>
        <td>القاهرة - مصر</td>
        <td>ahmed@example.com</td>
        <td>01012345678</td>
      </tr>
    </table>
  </div>

  <footer>
    <p>© 2025 Clothes Shop. All Rights Reserved.</p>
  </footer>
</body>
</html>
