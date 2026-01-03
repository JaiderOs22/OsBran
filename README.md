<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Luxury Store | Productos Exclusivos</title>
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;600;700&family=Poppins:wght@300;400;500;600&display=swap" rel="stylesheet">
  <style>
    body{
      margin:0;
      font-family:'Poppins',sans-serif;
      background:#0f0f0f;
      color:#f5f5f5;
    }
    header{
      min-height:100vh;
      background:linear-gradient(rgba(0,0,0,.6),rgba(0,0,0,.9)),url('https://images.unsplash.com/photo-1512436991641-6745cdb1723f');
      background-size:cover;
      background-position:center;
      display:flex;
      flex-direction:column;
      justify-content:center;
      align-items:center;
      text-align:center;
      padding:40px;
    }
    header h1{
      font-family:'Playfair Display',serif;
      font-size:3.5rem;
      letter-spacing:2px;
      margin-bottom:10px;
    }
    header p{
      max-width:600px;
      font-size:1.1rem;
      opacity:.85;
    }
    .btn-main{
      margin-top:25px;
      padding:15px 40px;
      background:linear-gradient(135deg,#d4af37,#f5d76e);
      color:#000;
      font-weight:600;
      text-decoration:none;
      border-radius:30px;
      transition:.3s;
    }
    .btn-main:hover{transform:scale(1.05);}

    .container{
      max-width:1200px;
      margin:auto;
      padding:80px 20px;
    }
    .section-title{
      text-align:center;
      font-family:'Playfair Display',serif;
      font-size:2.5rem;
      margin-bottom:50px;
    }
    .products{
      display:grid;
      grid-template-columns:repeat(auto-fit,minmax(280px,1fr));
      gap:40px;
    }
    .product{
      background:#151515;
      border-radius:20px;
      overflow:hidden;
      box-shadow:0 20px 40px rgba(0,0,0,.6);
      transition:.4s;
    }
    .product:hover{transform:translateY(-10px);}
    .product img{
      width:100%;
      height:260px;
      object-fit:cover;
    }
    .product-content{
      padding:25px;
    }
    .product h3{
      font-family:'Playfair Display',serif;
      font-size:1.5rem;
      margin:0 0 10px;
    }
    .price{
      color:#d4af37;
      font-size:1.2rem;
      margin-bottom:15px;
    }
    .product p{
      font-size:.95rem;
      opacity:.8;
    }
    .product a{
      display:inline-block;
      margin-top:20px;
      padding:12px 30px;
      border:1px solid #d4af37;
      color:#d4af37;
      text-decoration:none;
      border-radius:30px;
      transition:.3s;
    }
    .product a:hover{
      background:#d4af37;
      color:#000;
    }
    footer{
      background:#000;
      padding:30px;
      text-align:center;
      font-size:.9rem;
      opacity:.7;
    }
  </style>
</head>
<body>

<header>
  <!-- LOGO OSBRAN (RECREADO) -->
  <div style="margin-bottom:25px;">
    <svg width="260" height="90" viewBox="0 0 520 180" xmlns="http://www.w3.org/2000/svg">
      <defs>
        <linearGradient id="gold" x1="0%" y1="0%" x2="100%" y2="0%">
          <stop offset="0%" stop-color="#f5d76e"/>
          <stop offset="50%" stop-color="#d4af37"/>
          <stop offset="100%" stop-color="#f5d76e"/>
        </linearGradient>
      </defs>
      <rect x="5" y="5" rx="20" ry="20" width="510" height="170" fill="none" stroke="url(#gold)" stroke-width="4"/>
      <text x="50%" y="55%" dominant-baseline="middle" text-anchor="middle"
        font-family="Playfair Display, serif" font-size="96" fill="url(#gold)" letter-spacing="8">OSBRAN</text>
    </svg>
  </div>
  <p>Moda exclusiva · Vestuario premium · Estilo que impone presencia</p>
  <a href="https://instagram.com/tuinstagram" target="_blank" class="btn-main">Explorar colección en Instagram</a>
</header>

<section class="container">
  <h2 class="section-title">Selección Premium</h2>
  <div class="products">

    <div class="product">
      <img src="https://images.unsplash.com/photo-1600185365483-26d7a4cc7519" alt="Nike Air Force 1 Blancos">
      <div class="product-content">
        <h3>Nike Air Force 1 Blancos</h3>
        <div class="price">$450 USD</div>
        <p>Un ícono del estilo urbano premium. Diseño limpio, versátil y atemporal.</p>
        <a href="https://instagram.com/tuinstagram" target="_blank">Comprar ahora</a>
      </div>
    </div>

    <div class="product">
      <img src="https://images.unsplash.com/photo-1600185365926-3a2ce3cdb9eb" alt="Air Force 1 White">
      <div class="product-content">
        <h3>Air Force 1 White Edition</h3>
        <div class="price">$470 USD</div>
        <p>Comodidad premium con presencia fuerte. Perfectos para destacar sin exagerar.</p>
        <a href="https://instagram.com/tuinstagram" target="_blank">Comprar ahora</a>
      </div>
    </div>

    <div class="product">
      <img src="https://images.unsplash.com/photo-1600185365778-7875a359b924" alt="Nike Air Force One Blancos">
      <div class="product-content">
        <h3>Nike Air Force One Classic</h3>
        <div class="price">$490 USD</div>
        <p>Elegancia urbana. Los tenis blancos que nunca pasan de moda.</p>
        <a href="https://instagram.com/tuinstagram" target="_blank">Comprar ahora</a>
      </div>
    </div>

  </div>
</section>

<footer>
  © 2026 Luxury Store · Ventas vía Instagram
</footer>

</body>
</html>
