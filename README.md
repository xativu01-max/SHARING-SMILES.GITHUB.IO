[charity codes 2.txt](https://github.com/user-attachments/files/25005919/charity.codes.2.txt)
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: Arial, sans-serif;
}

body {
  line-height: 1.6;
}

/* NAVBAR */
header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 15px 30px;
  background: #0a6cf1;
  color: white;
}

header .logo {
  font-size: 20px;
  font-weight: bold;
}

header nav a {
  color: white;
  margin-left: 15px;
  text-decoration: none;
}

/* HERO */
.hero {
  background: linear-gradient(rgba(0,0,0,0.5), rgba(0,0,0,0.5)),
              url("https://via.placeholder.com/1200x600") center/cover;
  color: white;
  text-align: center;
  padding: 100px 20px;
}

.hero h1 {
  font-size: 40px;
  margin-bottom: 10px;
}

/* SECTIONS */
.section {
  padding: 60px 20px;
  text-align: center;
}

.section h2 {
  margin-bottom: 20px;
  color: #0a6cf1;
}

/* BUTTON */
.btn {
  display: inline-block;
  margin-top: 20px;
  padding: 12px 25px;
  background: #0a6cf1;
  color: white;
  text-decoration: none;
  border-radius: 5px;
}

.donate {
  background: #f4f7ff;
}

.donate-btn {
  background: #28a745;
}

/* GALLERY */
.gallery {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 15px;
}

.gallery img {
  width: 100%;
  border-radius: 10px;
}

/* CONTACT */
.contact form {
  max-width: 400px;
  margin: auto;
}

.contact input,
.contact textarea {
  width: 100%;
  padding: 10px;
  margin-bottom: 10px;
}

/* FOOTER */[charity codes.txt](https://github.com/user-attachments/files/25005928/charity.codes.txt)<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Hope For Children | Charity</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>

<!-- NAVBAR -->
<header>
  <div class="logo">HopeForChildren</div>
  <nav>
    <a href="#home">Home</a>
    <a href="#about">About</a>
    <a href="#donate">Donate</a>
    <a href="#gallery">Gallery</a>
    <a href="#contact">Contact</a>
  </nav>
</header>

<!-- HOME -->
<section id="home" class="hero">
  <h1>Together We Can Change Lives</h1>
  <p>Supporting needy children with love, education, and hope.</p>
  <a href="#donate" class="btn">Donate Now</a>
</section>

<!-- ABOUT -->
<section id="about" class="section">
  <h2>About Us</h2>
  <p>
    We are a charity organization dedicated to helping vulnerable children
    by providing food, education, healthcare, and hope for a better future.
  </p>
</section>

<!-- DONATE -->
<section id="donate" class="section donate">
  <h2>Support Our Cause</h2>
  <p>Your donation helps us reach more children in need.</p>

  <!-- PAYPAL BUTTON -->
  <a 
    href="https://www.paypal.me/YOURPAYPALUSERNAME" 
    target="_blank" 
    class="btn donate-btn">
    Donate with PayPal
  </a>
</section>

<!-- GALLERY -->
<section id="gallery" class="section">
  <h2>Gallery</h2>
  <div class="gallery">
    <img src="https://via.placeholder.com/300" alt="Charity image">
    <img src="https://via.placeholder.com/300" alt="Charity image">
    <img src="https://via.placeholder.com/300" alt="Charity image">
  </div>
</section>

<!-- CONTACT -->
<section id="contact" class="section contact">
  <h2>Contact Us</h2>
  <form>
    <input type="text" placeholder="Your Name" required>
    <input type="email" placeholder="Your Email" required>
    <textarea placeholder="Your Message"></textarea>
    <button type="submit" class="btn">Send Message</button>
  </form>
</section>

<footer>
  <p>© 2026 Hope For Children Charity. All rights reserved.</p>
</footer>

</body>
</html>


footer {
  background: #0a6cf1;
  color: white;
  text-align: center;
  padding: 15px;
}

/* MOBILE */
@media (max-width: 600px) {
  header {
    flex-direction: column;
  }

  .hero h1 {
    font-size: 28px;
  }
}
