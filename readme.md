<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Doctor - Landing Page</title>
  <link rel="preconnect" href="https://googleapis.com">
  <link rel="preconnect" href="https://gstatic.com" crossorigin>
  <link href="https://googleapis.com/css2?family=Poppins:wght@500;600;700&family=Sora:wght@400;500;600&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="static/styles/styles.css">
</head>
<body>
  <div class="wrapper">
    <main class="main-section">
      <header>
        <div class="header-logo">
          <h1>Doctor</h1>
          <img src="static/images/logo.svg" alt="Plus">
        </div>
        <nav class="header-nav">
          <a href="#home" class="active">Home</a>
          <a href="#about">About</a>
          <a href="#services">Services</a>
          <a href="#contact">Contact</a>
        </nav>
        <a href="#contact" class="btn">
          <svg class="icon" viewBox="0 0 24 24"><path d="M21 11.5a8.38 8.38 0 0 1-.9 3.8 8.5 8.5 0 0 1-7.6 4.7 8.38 8.38 0 0 1-3.8-.9L3 21l1.9-5.7a8.38 8.38 0 0 1-.9-3.8 8.5 8.5 0 0 1 4.7-7.6 8.38 8.38 0 0 1 3.8-.9h.5a8.48 8.48 0 0 1 8 8v.5z"/></svg>
          Book Now
        </a>
      </header>

      <section class="hero grid-2" id="home">
        <div>
          <p class="subtitle">Dr. Matthew Anderson</p>
          <h2>A dedicated doctor you can trust</h2>
          <p class="description">Lorem ipsum dolor sit amet, consectetur adipiscing elit. Elementum eget vel, nunc nulla feugiat. Metus ut.</p>
          <a href="#contact" class="btn">
            <svg class="icon" viewBox="0 0 24 24"><path d="M21 11.5a8.38 8.38 0 0 1-.9 3.8 8.5 8.5 0 0 1-7.6 4.7 8.38 8.38 0 0 1-3.8-.9L3 21l1.9-5.7a8.38 8.38 0 0 1-.9-3.8 8.5 8.5 0 0 1 4.7-7.6 8.38 8.38 0 0 1 3.8-.9h.5a8.48 8.48 0 0 1 8 8v.5z"/></svg>
            Book an appointment
          </a>
        </div>
        <div class="hero-image"><img src="static/images/Doctors.png" alt="Doctors"></div>
      </section>

      <section class="features">
        <article class="feature-card">
          <svg class="feature-icon" viewBox="0 0 24 24"><circle cx="12" cy="12" r="10"/><path d="M12 6v6l4 2"/></svg>
          <div><h3>24 hour service</h3><p>Lorem ipsum dolor sit amet, consectetur adipiscing elit.</p></div>
        </article>
        <article class="feature-card">
          <svg class="feature-icon" viewBox="0 0 24 24"><circle cx="12" cy="12" r="10"/><path d="M7.5 12.5l3 3 6-6.5"/></svg>
          <div><h3>8 years of experience</h3><p>Lorem ipsum dolor sit amet, consectetur adipiscing elit.</p></div>
        </article>
        <article class="feature-card">
          <svg class="feature-icon" viewBox="0 0 24 24"><circle cx="12" cy="12" r="10"/><circle cx="12" cy="12" r="4"/><path d="M12 10v4M10 12h4"/></svg>
          <div><h3>High quality care</h3><p>Lorem ipsum dolor sit amet, consectetur adipiscing elit.</p></div>
        </article>
      </section>

      <section class="about grid-2" id="about">
        <div class="about-image">
          <span class="plus plus-top"></span>
          <span class="plus plus-right"></span>
          <span class="plus plus-left"></span>
          <span class="plus plus-bottom"></span>
          <img src="static/images/doc.jpg" alt="Doctor">
        </div>
        <div>
          <p class="subtitle">About me</p>
          <h2>A dedicated doctor with the core mission to help</h2>
          <p class="description">Lorem ipsum dolor sit amet, consectetur adipiscing elit. Quam proin nibh cursus at sed sagittis amet, sed. Tristique id nibh lobortis nunc elementum. Tellus quam mauris aenean turpis vulputate sodales nullam lobortis. Vulputate tortor tincidunt.</p>
          <a href="#contact" class="btn">
            <svg class="icon" viewBox="0 0 24 24"><path d="M21 11.5a8.38 8.38 0 0 1-.9 3.8 8.5 8.5 0 0 1-7.6 4.7 8.38 8.38 0 0 1-3.8-.9L3 21l1.9-5.7a8.38 8.38 0 0 1-.9-3.8 8.5 8.5 0 0 1 4.7-7.6 8.38 8.38 0 0 1 3.8-.9h.5a8.48 8.48 0 0 1 8 8v.5z"/></svg>
            Book an Appointment
          </a>
        </div>
      </section>

      <section class="services-intro grid-2" id="services">
        <div>
          <p class="subtitle">Services</p>
          <h2>Experienced in multiple medical practices</h2>
          <p class="description">Lorem ipsum dolor sit amet, consectetur adipiscing elit. Egestas egestas viverra turpis habitant eu sociis fermentum felis.</p>
          <a href="#contact" class="btn">
            <svg class="icon" viewBox="0 0 24 24"><path d="M21 11.5a8.38 8.38 0 0 1-.9 3.8 8.5 8.5 0 0 1-7.6 4.7 8.38 8.38 0 0 1-3.8-.9L3 21l1.9-5.7a8.38 8.38 0 0 1-.9-3.8 8.5 8.5 0 0 1 4.7-7.6 8.38 8.38 0 0 1 3.8-.9h.5a8.48 8.48 0 0 1 8 8v.5z"/></svg>
            Book an Appointment
          </a>
        </div>
        <div class="services-image">
          <img src="static/images/services-medical.png" alt="Services">
        </div>
      </section>

      <section class="specialties">
        <a href="#contact" class="specialty-img-card"><img src="static/images/c1.jpg" alt="General"></a>
        <a href="#contact" class="specialty-img-card"><img src="static/images/c2.jpg" alt="Pediatrics"></a>
        <a href="#contact" class="specialty-img-card"><img src="static/images/c3.jpg" alt="Nutritional"></a>
        <a href="#contact" class="specialty-img-card"><img src="static/images/c4.jpg" alt="Cardiology"></a>
        <a href="#contact" class="specialty-img-card"><img src="static/images/c5.jpg" alt="Ophthalmology"></a>
        <a href="#contact" class="specialty-img-card"><img src="static/images/c6.jpg" alt="Orthopedics"></a>
      </section>

      <p class="subtitle center">Book an appointment</p>
      <section class="cta-banner">
        <span class="plus plus-banner-tl"></span>
        <span class="plus plus-banner-br"></span>
        <h2>Schedule a virtual or presential appointment today</h2>
        <p class="cta-desc">Lorem ipsum dolor sit amet, consectetur adipiscing elit. Egestas egestas viverra turpis habitant eu sociis fermentum felis.</p>
        <a href="#contact" class="btn btn-white">
          <svg class="icon" viewBox="0 0 24 24"><path d="M21 11.5a8.38 8.38 0 0 1-.9 3.8 8.5 8.5 0 0 1-7.6 4.7 8.38 8.38 0 0 1-3.8-.9L3 21l1.9-5.7a8.38 8.38 0 0 1-.9-3.8 8.5 8.5 0 0 1 4.7-7.6 8.38 8.38 0 0 1 3.8-.9h.5a8.48 8.48 0 0 1 8 8v.5z"/></svg>
          Book an Appointment
        </a>
      </section>

      <section class="why-doctor">
        <p class="subtitle center">Why Dr. Matthew Anderson?</p>
        <div class="video-box">
          <img src="static/images/video.jpg" alt="Video">
          <button class="play-btn" aria-label="Play video">
            <svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><polygon points="6 4 20 12 6 20 6 4"/></svg>
          </button>
        </div>
        <h2>A dedicated doctor with the core mission to help</h2>
        <p class="description center">Lorem ipsum dolor sit amet, consectetur adipiscing elit. Quam proin nibh cursus at sed sagittis amet, sed. Tristique id nibh lobortis nunc elementum. Tellus quam mauris aenean turpis vulputate sodales nullam lobortis. Vulputate tortor tincidunt.</p>
        <div class="badges-row">
          <div class="badge-pill">
            <svg class="icon" viewBox="0 0 24 24"><circle cx="12" cy="12" r="10"/><path d="M12 6v6l4 2"/></svg>
            +15 years of experience
          </div>
          <div class="badge-pill">
            <svg class="icon" viewBox="0 0 24 24"><circle cx="12" cy="12" r="10"/><path d="M7.5 12.5l3 3 6-6.5"/></svg>
            Urgent 24 hour service
          </div>
          <div class="badge-pill">
            <svg class="icon" viewBox="0 0 24 24"><circle cx="12" cy="12" r="10"/><path d="M12 8v8M8 12h8"/></svg>
            High quality care
          </div>
        </div>
      </section>
    </main>

    <section class="testimonials">
      <h2>What our great customers say about Dr. Matthew Anderson</h2>
      <p class="description center">Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore</p>
      <div class="testimonials-images">
        <img src="static/images/rev1.jpg" alt="Reviews 1">
        <img src="static/images/rev2.jpg" alt="Reviews 2">
      </div>
    </section>

    <footer class="footer" id="contact">
      <div class="footer-top">
        <div>
          <div class="footer-logo">
            <h2>Doctor</h2>
            <img src="static/images/logo.svg" alt="Plus">
          </div>
          <p class="address">8 W. South St. Buford, GA 30518<br>5 Briarwood Lane Vienna, VA 22180 RER</p>
        </div>
        <div class="footer-col"><h4>Company Info</h4><ul><li><a href="#about">About</a></li><li><a href="#services">Services</a></li><li><a href="#">Blog</a></li></ul></div>
        <div class="footer-col"><h4>Book Now</h4><ul><li><a href="#contact">Appointment</a></li></ul></div>
        <div class="footer-col"><h4>Contact</h4><ul><li><a href="tel:+1123456789">+1 123456789</a></li><li><a href="mailto:remmcal@mail.com">remmcal@mail.com</a></li><li><a href="tel:+112345678">Phone: +1 12345678</a></li></ul></div>
      </div>
      <div class="footer-bottom">© Doctor all rights 2023 - Designed by remmcal</div>
    </footer>
  </div>
</body>
</html>
