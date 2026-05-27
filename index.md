# LEANDRA STUDIO AFRICAN HAIR BRAIDING & BEAUTY

### Website + Business Card Package

---

# WEBSITE (index.html)

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Leandra Studio African Hair Braiding & Beauty</title>

  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: Arial, sans-serif;
    }

    body {
      background: #0d0d0d;
      color: white;
      line-height: 1.6;
    }

    header {
      background: black;
      padding: 20px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      position: sticky;
      top: 0;
      z-index: 100;
    }

    .logo {
      font-size: 28px;
      font-weight: bold;
      color: gold;
    }

    nav a {
      color: white;
      text-decoration: none;
      margin-left: 20px;
      font-size: 15px;
    }

    nav a:hover {
      color: gold;
    }

    .hero {
      background: linear-gradient(rgba(0,0,0,0.7), rgba(0,0,0,0.7)),
      url('https://images.unsplash.com/photo-1522337360788-8b13dee7a37e?q=80&w=1600&auto=format&fit=crop');
      background-size: cover;
      background-position: center;
      height: 90vh;
      display: flex;
      justify-content: center;
      align-items: center;
      text-align: center;
      padding: 20px;
    }

    .hero-content h1 {
      font-size: 60px;
      color: gold;
      margin-bottom: 20px;
    }

    .hero-content p {
      font-size: 20px;
      max-width: 700px;
      margin: auto;
    }

    .btn {
      display: inline-block;
      margin-top: 25px;
      background: gold;
      color: black;
      padding: 14px 30px;
      text-decoration: none;
      border-radius: 40px;
      font-weight: bold;
    }

    section {
      padding: 70px 10%;
    }

    .section-title {
      text-align: center;
      font-size: 40px;
      margin-bottom: 50px;
      color: gold;
    }

    .about {
      text-align: center;
      font-size: 18px;
      max-width: 900px;
      margin: auto;
    }

    .services {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 25px;
    }

    .service-card {
      background: #1b1b1b;
      border-radius: 15px;
      overflow: hidden;
      transition: 0.3s;
    }

    .service-card:hover {
      transform: translateY(-5px);
    }

    .service-card img {
      width: 100%;
      height: 300px;
      object-fit: cover;
    }

    .service-content {
      padding: 20px;
    }

    .service-content h3 {
      color: gold;
      margin-bottom: 10px;
    }

    .price {
      margin-top: 10px;
      color: #ffcc00;
      font-weight: bold;
      font-size: 18px;
    }

    .booking {
      background: #151515;
      border-radius: 20px;
      padding: 40px;
      max-width: 700px;
      margin: auto;
    }

    .booking input,
    .booking textarea,
    .booking select {
      width: 100%;
      padding: 15px;
      margin-bottom: 20px;
      border: none;
      border-radius: 10px;
      font-size: 16px;
    }

    .booking button {
      width: 100%;
      background: gold;
      border: none;
      padding: 15px;
      border-radius: 10px;
      font-size: 18px;
      font-weight: bold;
      cursor: pointer;
    }

    .contact {
      text-align: center;
      font-size: 18px;
    }

    footer {
      background: black;
      padding: 30px;
      text-align: center;
      color: #ccc;
    }

    @media(max-width:768px) {
      .hero-content h1 {
        font-size: 40px;
      }

      nav {
        display: none;
      }
    }
  </style>
</head>
<body>

<header>
  <div class="logo">LEANDRA STUDIO</div>

  <nav>
    <a href="#about">About</a>
    <a href="#services">Services</a>
    <a href="#booking">Booking</a>
    <a href="#contact">Contact</a>
  </nav>
</header>

<section class="hero">
  <div class="hero-content">
    <h1>African Hair Braiding & Beauty</h1>

    <p>
      Professional hairstyles for women, men, and kids.
      Luxury braids, knotless braids, boho braids,
      cornrows, twists, tribal braids, and more.
    </p>

    <a href="#booking" class="btn">Book Appointment</a>
  </div>
</section>

<section id="about">
  <h2 class="section-title">About Me</h2>

  <div class="about">
    <p>
      My name is <strong>Clotilde Louisa Bekono</strong>.
      I am a professional hair stylist and braider located in Chicago, Illinois.
      I specialize in beautiful, clean, and long-lasting hairstyles for all hair types.
      My goal is to make every client feel confident, beautiful, and satisfied.
    </p>
  </div>
</section>

<section id="services">
  <h2 class="section-title">Hairstyles & Prices</h2>

  <div class="services">

    <div class="service-card">
      <img src="https://images.unsplash.com/photo-1616683693504-3ea7e9ad6fec?q=80&w=1200&auto=format&fit=crop" alt="Knotless Braids">
      <div class="service-content">
        <h3>Knotless Braids</h3>
        <p>Elegant lightweight knotless braids.</p>
        <div class="price">$180 - $280</div>
      </div>
    </div>

    <div class="service-card">
      <img src="https://images.unsplash.com/photo-1515886657613-9f3515b0c78f?q=80&w=1200&auto=format&fit=crop" alt="Box Braids">
      <div class="service-content">
        <h3>Box Braids</h3>
        <p>Classic box braids for every occasion.</p>
        <div class="price">$140 - $250</div>
      </div>
    </div>

    <div class="service-card">
      <img src="https://images.unsplash.com/photo-1524504388940-b1c1722653e1?q=80&w=1200&auto=format&fit=crop" alt="Boho Braids">
      <div class="service-content">
        <h3>Boho Braids</h3>
        <p>Soft curly goddess and boho braids.</p>
        <div class="price">$220 - $320</div>
      </div>
    </div>

    <div class="service-card">
      <img src="https://images.unsplash.com/photo-1487412720507-e7ab37603c6f?q=80&w=1200&auto=format&fit=crop" alt="Cornrows">
      <div class="service-content">
        <h3>Cornrows</h3>
        <p>Clean straight back and design cornrows.</p>
        <div class="price">$50 - $120</div>
      </div>
    </div>

    <div class="service-card">
      <img src="https://images.unsplash.com/photo-1521572267360-ee0c2909d518?q=80&w=1200&auto=format&fit=crop" alt="Tribal Braids">
      <div class="service-content">
        <h3>Tribal Braids</h3>
        <p>Luxury tribal braids with unique patterns.</p>
        <div class="price">$200 - $300</div>
      </div>
    </div>

    <div class="service-card">
      <img src="https://images.unsplash.com/photo-1512436991641-6745cdb1723f?q=80&w=1200&auto=format&fit=crop" alt="Kids Braids">
      <div class="service-content">
        <h3>Kids Hairstyles</h3>
        <p>Beautiful hairstyles for children.</p>
        <div class="price">$40 - $120</div>
      </div>
    </div>

  </div>
</section>

<section id="booking">
  <h2 class="section-title">Book Appointment</h2>

  <div class="booking">
    <form>
      <input type="text" placeholder="Full Name" required>

      <input type="tel" placeholder="Phone Number" required>

      <select>
        <option>Select Hairstyle</option>
        <option>Knotless Braids</option>
        <option>Box Braids</option>
        <option>Boho Braids</option>
        <option>Cornrows</option>
        <option>Tribal Braids</option>
        <option>Kids Braids</option>
      </select>

      <input type="date">

      <textarea rows="5" placeholder="Additional Details"></textarea>

      <button type="submit">Confirm Booking</button>
    </form>
  </div>
</section>

<section id="contact">
  <h2 class="section-title">Contact</h2>

  <div class="contact">
    <p><strong>Owner:</strong> Clotilde Louisa Bekono</p>

    <p><strong>Phone:</strong> 872-325-6833</p>

    <p><strong>Address:</strong>
    8153 S Colfax Ave, Apt 1, Chicago, IL 60617</p>

    <p><strong>Business:</strong>
    Leandra Studio African Hair Braiding & Beauty</p>
  </div>
</section>

<footer>
  © 2026 Leandra Studio African Hair Braiding & Beauty
</footer>

</body>
</html>
```

---

# BUSINESS CARD DESIGN

## FRONT SIDE

```text
┌────────────────────────────────────┐
│                                    │
│         LEANDRA STUDIO             │
│   African Hair Braiding & Beauty   │
│                                    │
│       Clotilde Louisa Bekono       │
│             Hair Stylist           │
│                                    │
│         📞 872-325-6833            │
│                                    │
│  📍 8153 S Colfax Ave Apt 1        │
│      Chicago, IL 60617             │
│                                    │
│     Luxury • Beauty • Elegance     │
│                                    │
└────────────────────────────────────┘
```

## BACK SIDE

```text
┌────────────────────────────────────┐
│          SERVICES OFFERED          │
│                                    │
│ • Knotless Braids                  │
│ • Box Braids                       │
│ • Boho Braids                      │
│ • Tribal Braids                    │
│ • Cornrows                         │
│ • Kids Hairstyles                  │
│ • Twists & More                    │
│                                    │
│      Book Your Appointment         │
│                                    │
│         872-325-6833               │
│                                    │
└────────────────────────────────────┘
```

---

# HOW TO USE YOUR WEBSITE

1. Open VS Code or any editor.
2. Create a file named:

index.html

3. Paste the website code.
4. Save the file.
5. Open the file in Google Chrome.

---

# HOW TO PUT WEBSITE ONLINE

You can publish your website free using:

* Netlify
* Vercel
* GitHub Pages

---

# RECOMMENDED ADDITIONS

* Add your real hairstyle photos.
* Connect WhatsApp booking.
* Connect Instagram.
* Add Google Maps.
* Add online payment booking.

---

# WHATSAPP BOOKING BUTTON

Add this anywhere inside the website:

```html
<a href="https://wa.me/18723256833" class="btn">
Book on WhatsApp
</a>
```
