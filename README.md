# Fortuna-luxe
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Fortuna Luxe Fashion | Elegant Women’s Fashion in Blantyre</title>
  <meta name="description" content="Fortuna Luxe Fashion is a premium women’s fashion brand in Blantyre, Malawi. Shop elegant dresses, handbags, shoes, and accessories." />
  <style>
    :root{
      --bg:#fffaf6;
      --text:#1f1f1f;
      --muted:#666;
      --gold:#c8a24a;
      --gold-dark:#a9832e;
      --card:#ffffff;
      --line:#eadfcd;
      --shadow:0 12px 30px rgba(0,0,0,.08);
    }
    *{box-sizing:border-box}
    html{scroll-behavior:smooth}
    body{
      margin:0;
      font-family:Arial, Helvetica, sans-serif;
      color:var(--text);
      background:var(--bg);
      line-height:1.6;
    }
    a{color:inherit;text-decoration:none}
    .container{
      width:min(1150px,92%);
      margin:0 auto;
    }
    .topbar{
      background:#111;
      color:#fff;
      font-size:14px;
      padding:10px 0;
      text-align:center;
    }
    .navbar{
      position:sticky;
      top:0;
      z-index:20;
      background:rgba(255,250,246,.92);
      backdrop-filter:blur(10px);
      border-bottom:1px solid var(--line);
    }
    .navwrap{
      display:flex;
      align-items:center;
      justify-content:space-between;
      gap:16px;
      padding:16px 0;
    }
    .brand{
      font-size:24px;
      font-weight:700;
      letter-spacing:.5px;
    }
    .brand span{color:var(--gold-dark)}
    .navlinks{
      display:flex;
      gap:18px;
      flex-wrap:wrap;
      font-size:15px;
      color:var(--muted);
    }
    .navlinks a:hover{color:var(--gold-dark)}
    .hero{
      min-height:88vh;
      display:flex;
      align-items:center;
      background:
        linear-gradient(rgba(17,17,17,.55), rgba(17,17,17,.55)),
        url('https://images.unsplash.com/photo-1496747611176-843222e1e57c?auto=format&fit=crop&w=1600&q=80') center/cover no-repeat;
      color:#fff;
    }
    .hero-grid{
      display:grid;
      grid-template-columns:1.2fr .8fr;
      gap:30px;
      align-items:center;
      padding:70px 0;
    }
    .hero h1{
      font-size:clamp(40px,6vw,72px);
      line-height:1.02;
      margin:0 0 14px;
    }
    .hero p{
      font-size:18px;
      max-width:620px;
      color:rgba(255,255,255,.9);
      margin:0 0 26px;
    }
    .actions{display:flex;gap:14px;flex-wrap:wrap}
    .btn{
      display:inline-block;
      padding:13px 22px;
      border-radius:999px;
      font-weight:700;
      transition:.2s ease;
      border:1px solid transparent;
    }
    .btn-primary{background:var(--gold);color:#111}
    .btn-primary:hover{background:#d8b868}
    .btn-outline{border-color:#fff;color:#fff}
    .btn-outline:hover{background:#fff;color:#111}
    .hero-card{
      background:rgba(255,255,255,.12);
      border:1px solid rgba(255,255,255,.18);
      border-radius:22px;
      padding:24px;
      box-shadow:var(--shadow);
    }
    .hero-card h3{margin-top:0}
    .stats{
      display:grid;
      grid-template-columns:repeat(2,1fr);
      gap:14px;
      margin-top:18px;
    }
    .stat{
      background:rgba(255,255,255,.12);
      border:1px solid rgba(255,255,255,.15);
      border-radius:16px;
      padding:14px;
    }
    section{padding:80px 0}
    .section-head{
      max-width:720px;
      margin-bottom:28px;
    }
    .eyebrow{
      display:inline-block;
      text-transform:uppercase;
      letter-spacing:2px;
      font-size:12px;
      color:var(--gold-dark);
      font-weight:700;
      margin-bottom:10px;
    }
    h2{
      font-size:clamp(30px,4vw,46px);
      margin:0 0 12px;
    }
    .muted{color:var(--muted)}
    .about-grid,.contact-grid{
      display:grid;
      grid-template-columns:1fr 1fr;
      gap:24px;
    }
    .panel,.product,.feature,.contact-box{
      background:var(--card);
      border:1px solid var(--line);
      border-radius:22px;
      box-shadow:var(--shadow);
    }
    .panel{padding:28px}
    .feature-grid,.product-grid{
      display:grid;
      grid-template-columns:repeat(4,1fr);
      gap:18px;
    }
    .feature,.product{padding:22px}
    .feature h3,.product h3{margin:0 0 8px}
    .feature p,.product p{margin:0;color:var(--muted)}
    .product .tag{
      display:inline-block;
      margin-bottom:12px;
      padding:6px 12px;
      border-radius:999px;
      background:#f8efe0;
      color:#7a5a13;
      font-size:13px;
      font-weight:700;
    }
    .gallery{
      display:grid;
      grid-template-columns:repeat(3,1fr);
      gap:14px;
    }
    .shot{
      aspect-ratio:1/1;
      border-radius:20px;
      background:
        linear-gradient(rgba(0,0,0,.08), rgba(0,0,0,.08)),
        url('https://images.unsplash.com/photo-1529139574466-a303027c1d8b?auto=format&fit=crop&w=900&q=80') center/cover no-repeat;
      border:1px solid var(--line);
    }
    .shot:nth-child(2){background-image:linear-gradient(rgba(0,0,0,.08), rgba(0,0,0,.08)),url('https://images.unsplash.com/photo-1525507119028-ed4c629a60a3?auto=format&fit=crop&w=900&q=80')}
    .shot:nth-child(3){background-image:linear-gradient(rgba(0,0,0,.08), rgba(0,0,0,.08)),url('https://images.unsplash.com/photo-1541099649105-f69ad21f3246?auto=format&fit=crop&w=900&q=80')}
    .contact-box{padding:26px}
    .contact-list{list-style:none;padding:0;margin:0}
    .contact-list li{padding:10px 0;border-bottom:1px solid var(--line)}
    .contact-list li:last-child{border-bottom:none}
    .footer{
      padding:24px 0 34px;
      border-top:1px solid var(--line);
      color:var(--muted);
      text-align:center;
      font-size:14px;
    }
    @media (max-width: 900px){
      .hero-grid,.about-grid,.contact-grid,.feature-grid,.product-grid{grid-template-columns:1fr}
      .gallery{grid-template-columns:1fr 1fr}
      .navwrap{flex-direction:column}
    }
    @media (max-width: 640px){
      .gallery{grid-template-columns:1fr}
      .hero{min-height:auto}
      .hero-grid{padding:50px 0}
    }
  </style>
</head>
<body>
  <div class="topbar">Fortuna Luxe Fashion | Blantyre, Malawi | Call / WhatsApp: 0992 721 468</div>

  <header class="navbar">
    <div class="container navwrap">
      <div class="brand">Fortuna <span>Luxe</span> Fashion</div>
      <nav class="navlinks">
        <a href="#about">About</a>
        <a href="#collection">Collection</a>
        <a href="#gallery">Gallery</a>
        <a href="#contact">Contact</a>
      </nav>
    </div>
  </header>

  <section class="hero">
    <div class="container hero-grid">
      <div>
        <div class="eyebrow" style="color:#f3d48b;">Premium Women’s Fashion</div>
        <h1>Dress with elegance. Stand out with confidence.</h1>
        <p>
          Fortuna Luxe Fashion brings you stylish women’s clothing and accessories in Blantyre, Malawi.
          Explore elegant dresses, handbags, shoes, and statement pieces made for ladies who know where they’re going.
        </p>
        <div class="actions">
          <a class="btn btn-primary" href="#collection">Shop Collection</a>
          <a class="btn btn-outline" href="https://wa.me/265992721468" target="_blank" rel="noopener">WhatsApp Order</a>
        </div>
      </div>

      <div class="hero-card">
        <h3>Why customers love us</h3>
        <p class="muted">A polished shopping experience with fashion that feels feminine, modern, and luxurious.</p>
        <div class="stats">
          <div class="stat">
            <strong>Elegant</strong><br />
            curated styles
          </div>
          <div class="stat">
            <strong>Fast</strong><br />
            WhatsApp orders
          </div>
          <div class="stat">
            <strong>Local</strong><br />
            Blantyre, Malawi
          </div>
          <div class="stat">
            <strong>Trusted</strong><br />
            customer care
          </div>
        </div>
      </div>
    </div>
  </section>

  <section id="about">
    <div class="container about-grid">
      <div class="panel">
        <span class="eyebrow">About the brand</span>
        <h2>Fashion for women who want to stand out.</h2>
        <p class="muted">
          Fortuna Luxe Fashion is a women’s clothing and accessories brand based in Blantyre, Malawi.
          The brand focuses on elegant pieces that help women look polished, confident, and beautiful in everyday life or special moments.
        </p>
      </div>
      <div class="panel">
        <span class="eyebrow">Brand promise</span>
        <h2>Luxury-inspired style, made approachable.</h2>
        <p class="muted">
          From dresses to handbags, the collection is designed to feel refined and easy to shop.
          The goal is simple: help every customer find a look that feels premium without losing personality.
        </p>
      </div>
    </div>
  </section>

  <section id="collection">
    <div class="container">
      <div class="section-head">
        <span class="eyebrow">Collection</span>
        <h2>Featured categories</h2>
        <p class="muted">A simple one-page layout works best for a fashion business because it keeps attention on the products and ordering action.</p>
      </div>
      <div class="feature-grid">
        <div class="feature">
          <h3>Dresses</h3>
          <p>Elegant, body-flattering styles for outings, events, and everyday wear.</p>
        </div>
        <div class="feature">
          <h3>Handbags</h3>
          <p>Chic bags that complete a polished and fashionable look.</p>
        </div>
        <div class="feature">
          <h3>Shoes</h3>
          <p>Beautiful footwear to match your outfit and elevate your style.</p>
        </div>
        <div class="feature">
          <h3>Accessories</h3>
          <p>Details that add personality, elegance, and finishing touches.</p>
        </div>
      </div>
    </div>
  </section>

  <section>
    <div class="container">
      <div class="section-head">
        <span class="eyebrow">Best sellers</span>
        <h2>Popular items customers ask for</h2>
        <p class="muted">These product cards can be replaced with your real inventory, prices, and photos later.</p>
      </div>
      <div class="product-grid">
        <div class="product">
          <span class="tag">Dress</span>
          <h3>Elegant Bodycon Dress</h3>
          <p>Perfect for dinners, events, and special occasions.</p>
        </div>
        <div class="product">
          <span class="tag">Handbag</span>
          <h3>Luxe Statement Bag</h3>
          <p>A stylish carry piece that adds class to any outfit.</p>
        </div>
        <div class="product">
          <span class="tag">Shoes</span>
          <h3>Classic Heels</h3>
          <p>Designed to pair beautifully with formal and casual looks.</p>
        </div>
        <div class="product">
          <span class="tag">Set</span>
          <h3>Complete Outfit Look</h3>
          <p>A coordinated style for customers who want effortless elegance.</p>
        </div>
      </div>
    </div>
  </section>

  <section id="gallery">
    <div class="container">
      <div class="section-head">
        <span class="eyebrow">Gallery</span>
        <h2>Instagram-style visual showcase</h2>
        <p class="muted">Use real photos from your Instagram content here to make the site feel authentic and current.</p>
      </div>
      <div class="gallery">
        <div class="shot"></div>
        <div class="shot"></div>
        <div class="shot"></div>
      </div>
    </div>
  </section>

  <section id="contact">
    <div class="container contact-grid">
      <div class="contact-box">
        <span class="eyebrow">Contact</span>
        <h2>Order easily by phone or WhatsApp</h2>
        <ul class="contact-list">
          <li><strong>Phone / WhatsApp:</strong> 0992 721 468</li>
          <li><strong>Location:</strong> Blantyre, Malawi</li>
          <li><strong>Instagram:</strong> @fortuna_luxe_fashion</li>
          <li><strong>Business type:</strong> Women’s clothing and accessories</li>
        </ul>
      </div>
      <div class="contact-box">
        <span class="eyebrow">Call to action</span>
        <h2>Ready to refresh your wardrobe?</h2>
        <p class="muted">
          Invite visitors to browse, message, and order quickly. A fashion brand homepage should make the next step obvious and easy.
        </p>
        <div class="actions">
          <a class="btn btn-primary" href="https://wa.me/265992721468" target="_blank" rel="noopener">Message on WhatsApp</a>
          <a class="btn btn-outline" style="border-color:#c8a24a;color:#a9832e;" href="https://www.instagram.com/fortuna_luxe_fashion/" target="_blank" rel="noopener">View Instagram</a>
        </div>
      </div>
    </div>
  </section>

  <div class="footer">
    © 2026 Fortuna Luxe Fashion. Designed for a premium one-page brand presence.
  </div>
</body>
</html>
