# Ghost-
a website for sale clothes 
<!DOCTYPE html>
<html lang="ar">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Clothes Shop</title>
  <style>
    body {
      font-family: 'Tahoma', sans-serif;
      margin: 0;
      padding: 0;
      background: #f0f2f5;
    }
    header {
      background: linear-gradient(90deg, #ff6f61, #ff9966);
      color: #fff;
      padding: 20px;
      text-align: center;
      box-shadow: 0 4px 8px rgba(0,0,0,0.2);
    }
    header img {
      width: 70px;
      height: 70px;
      border-radius: 50%;
      margin-bottom: 10px;
      box-shadow: 0 3px 6px rgba(0,0,0,0.3);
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
