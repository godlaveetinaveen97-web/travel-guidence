# travel-guidence
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Travel Explorer</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <!-- Navbar -->
  <header>
    <h1>Travel Explorer</h1>
    <nav>
      <a href="#home">Home</a>
      <a href="#destinations">Destinations</a>
      <a href="#gallery">Gallery</a>
      <a href="#guide">Travel Guide</a>
      <a href="#blog">Blog</a>
      <a href="#contact">Contact</a>
    </nav>
  </header>

  <!-- Hero -->
  <section class="hero" id="home">
    <div>
      <h2>Discover the World with Us</h2>
      <a href="#destinations">Plan Your Trip</a>
    </div>
  </section>

  <!-- Destinations -->
  <section id="destinations">
    <h2>Top Destinations</h2>
    <div class="grid">
      <div class="card">
        <img src="https://images.unsplash.com/photo-1502602898657-3e91760cbb34?w=1200" alt="Paris">
        <h3>Paris, France</h3>
      </div>
      <div class="card">
        <img src="https://images.unsplash.com/photo-1507525428034-b723cf961d3e?w=1200" alt="Bali">
        <h3>Bali, Indonesia</h3>
      </div>
      <div class="card">
        <img src="https://images.unsplash.com/photo-1534447677768-be436bb09401?w=1200" alt="New York">
        <h3>New York, USA</h3>
      </div>
    </div>
  </section>

  <!-- Gallery -->
  <section id="gallery">
    <h2>Photo Gallery</h2>
    <div class="grid">
      <img src="https://images.unsplash.com/photo-1493558103817-58b2924bce98?w=1200" alt="Beach">
      <img src="https://images.unsplash.com/photo-1501785888041-af3ef285b470?w=1200" alt="Mountain">
      <img src="https://images.unsplash.com/photo-1505761671935-60b3a7427bad?w=1200" alt="City">
    </div>
  </section>

  <!-- Travel Guide -->
  <section id="guide">
    <h2>Ultimate Travel Guide</h2>
    <div class="guide-container">
      <img src="https://images.unsplash.com/photo-1522708323590-d24dbb6b0267?w=1200" alt="Travel Guide">
      <div class="guide-text">
        <h3>Your Companion for Every Journey</h3>
        <p>
          Planning your trip has never been easier! Our Travel Guide provides tips on packing, 
          safety, local culture, and hidden gems to explore. Whether you're a solo traveler or 
          with family, get practical advice and curated itineraries tailored for unforgettable experiences.
        </p>
        <a href="#contact" class="btn">Get Your Guide</a>
      </div>
    </div>
  </section>

  <!-- Blog -->
  <section id="blog">
    <h2>Travel Blog</h2>
    <div class="blog-post">
      <h3>Top 10 Travel Tips for Beginners</h3>
      <p>From packing smart to staying safe, here are the essentials every traveler must know...</p>
    </div>
    <div class="blog-post">
      <h3>Best Budget-Friendly Destinations</h3>
      <p>Explore the world without breaking the bank. These spots offer adventure and culture at low cost...</p>
    </div>
  </section>

  <!-- Contact -->
  <section id="contact">
    <h2>Contact Us</h2>
    <form>
      <input type="text" placeholder="Your Name" required>
      <input type="email" placeholder="Your Email" required>
      <textarea rows="5" placeholder="Your Message"></textarea>
      <button type="submit">Send Message</button>
    </form>
  </section>

  <!-- Footer -->
  <footer>
    <p>&copy; 2025 Travel Explorer | Follow us on Instagram & Facebook</p>
  </footer>
</body>
</html>
