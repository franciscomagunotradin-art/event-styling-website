<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Francisco Radin Event Styling</title>
<link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;700&display=swap" rel="stylesheet">
<link href="https://cdnjs.cloudflare.com/ajax/libs/lightbox2/2.11.4/css/lightbox.min.css" rel="stylesheet">
<style>
    *{margin:0;padding:0;box-sizing:border-box;}
    body{font-family:'Montserrat',sans-serif;color:#333;scroll-behavior:smooth;}
    a{text-decoration:none;color:inherit;}
    nav{position:sticky;top:0;width:100%;background:rgba(255,255,255,0.95);padding:15px 20px;box-shadow:0 2px 5px rgba(0,0,0,0.1);z-index:999;}
    nav ul{display:flex;justify-content:center;gap:30px;list-style:none;}
    nav ul li a{font-weight:600;transition:0.3s;}
    nav ul li a:hover{color:#f4c842;}
    header{background:url('https://images.unsplash.com/photo-1598514982194-d42df67f0d7c?auto=format&fit=crop&w=1470&q=80') no-repeat center center/cover;height:100vh;display:flex;justify-content:center;align-items:center;text-align:center;color:white;position:relative;overflow:hidden;}
    header::after{content:'';position:absolute;top:0;left:0;width:100%;height:100%;background:rgba(0,0,0,0.5);}
    header .content{position:relative;z-index:1;opacity:0;transform:scale(0.9);animation:fadeZoom 1s forwards;}
    @keyframes fadeZoom{to{opacity:1;transform:scale(1);}}
    header h1{font-size:3rem;margin-bottom:20px;}
    header p{font-size:1.5rem;margin-bottom:30px;}
    header .btn{background:#f4c842;color:#333;padding:15px 30px;border:none;font-size:1rem;cursor:pointer;transition:0.3s;}
    header .btn:hover{background:#e0b332;}
    section{padding:80px 20px;max-width:1200px;margin:0 auto;}
    h2{text-align:center;margin-bottom:50px;font-size:2.5rem;color:#f4c842;}
    #about p{text-align:center;font-size:1.1rem;max-width:800px;margin:0 auto;}
    .services{display:flex;flex-wrap:wrap;justify-content:center;gap:30px;}
    .service-item{flex:1 1 250px;background:#f9f9f9;padding:30px;border-radius:10px;text-align:center;transition:0.3s;}
    .service-item:hover{transform:translateY(-5px);box-shadow:0 5px 20px rgba(0,0,0,0.1);}
    .service-item h3{margin-bottom:15px;color:#333;}
    .gallery{display:grid;grid-template-columns:repeat(auto-fit,minmax(250px,1fr));gap:15px;}
    .gallery img{border-radius:10px;cursor:pointer;}
    #instagram{padding:80px 20px;max-width:1200px;margin:0 auto;text-align:center;}
    .instagram-feed{width:100%;height:600px;border:none;overflow:hidden;border-radius:10px;}
    footer{background:#333;color:#fff;text-align:center;padding:20px;}
    footer a{color:#f4c842;margin:0 10px;}
    @media(max-width:768px){header h1{font-size:2.2rem;}header p{font-size:1.2rem;}nav ul{flex-direction:column;gap:15px;}}

    /* Popup Booking Form */
    #popupForm{display:none;position:fixed;top:0;left:0;width:100%;height:100%;background:rgba(0,0,0,0.7);justify-content:center;align-items:center;z-index:1000;}
    #popupForm .form-container{background:#fff;padding:40px;border-radius:10px;max-width:500px;width:90%;position:relative;}
    #popupForm .form-container h3{text-align:center;margin-bottom:20px;color:#f4c842;}
    #popupForm .close-btn{position:absolute;top:15px;right:20px;font-size:1.5rem;color:#333;cursor:pointer;}
    #popupForm form{display:flex;flex-direction:column;gap:15px;}
    #popupForm form input,#popupForm form textarea{padding:12px;border-radius:5px;border:1px solid #ccc;font-size:1rem;}
    #popupForm form button{background:#f4c842;color:#333;border:none;padding:15px;font-size:1rem;cursor:pointer;transition:0.3s;}
    #popupForm form button:hover{background:#e0b332;}
</style>
</head>
<body>

<!-- Navigation -->
<nav>
<ul>
<li><a href="#about">About</a></li>
<li><a href="#services">Services</a></li>
<li><a href="#gallery">Gallery</a></li>
<li><a href="#instagram">Instagram</a></li>
<li><a href="#contact">Contact</a></li>
</ul>
</nav>

<!-- Hero Section -->
<header>
<div class="content">
<h1>Francisco Radin Event Styling</h1>
<p>Transforming Moments into Memories</p>
<button class="btn" id="openFormBtn">Book Your Event</button>
</div>
</header>

<!-- About Section -->
<section id="about">
<h2>About Us</h2>
<p>We are a passionate team dedicated to designing and styling unforgettable events. From intimate gatherings to grand celebrations, we bring your vision to life with elegance and creativity. Led by Francisco Radin, certified in marketing and committed to excellence in every event.</p>
</section>

<!-- Services Section -->
<section id="services">
<h2>Our Services</h2>
<div class="services">
<div class="service-item"><h3>Event Decoration</h3><p>Creating beautiful setups for all occasions.</p></div>
<div class="service-item"><h3>Theme Styling</h3><p>Custom themes tailored to your vision.</p></div>
<div class="service-item"><h3>Floral Arrangements</h3><p>Elegant flowers to make every event bloom.</p></div>
<div class="service-item"><h3>Table & Venue Setup</h3><p>Professional setup to impress your guests.</p></div>
<div class="service-item"><h3>Custom Design Packages</h3><p>Personalized packages to fit your needs and budget.</p></div>
</div>
</section>

<!-- Gallery Section -->
<section id="gallery">
<h2>Our Work</h2>
<div class="gallery">
<a href="https://images.unsplash.com/photo-1560448070-8c5f9f0b5d1e?auto=format&fit=crop&w=1200&q=80" data-lightbox="events"><img src="https://images.unsplash.com/photo-1560448070-8c5f9f0b5d1e?auto=format&fit=crop&w=800&q=80" alt="Event 1"></a>
<a href="https://images.unsplash.com/photo-1521737604893-d14cc237f11d?auto=format&fit=crop&w=1200&q=80" data-lightbox="events"><img src="https://images.unsplash.com/photo-1521737604893-d14cc237f11d?auto=format&fit=crop&w=800&q=80" alt="Event 2"></a>
<a href="https://images.unsplash.com/photo-1565900885133-2b3bb0c4a7e8?auto=format&fit=crop&w=1200&q=80" data-lightbox="events"><img src="https://images.unsplash.com/photo-1565900885133-2b3bb0c4a7e8?auto=format&fit=crop&w=800&q=80" alt="Event 3"></a>
<a href="https://images.unsplash.com/photo-1521017432531-1a15773a0b7d?auto=format&fit=crop&w=1200&q=80" data-lightbox="events"><img src="https://images.unsplash.com/photo-1521017432531-1a15773a0b7d?auto=format&fit=crop&w=800&q=80" alt="Event 4"></a>
</div>
</section>

<!-- Instagram Section -->
<section id="instagram">
<h2>Follow Us on Instagram</h2>
<!-- Replace the src link below with your own SnapWidget/LightWidget iframe -->
<iframe src="https://snapwidget.com/embed/123456" class="instagram-feed" frameborder="0" scrolling="no" allowtransparency="true"></iframe>
</section>

<!-- Contact Section -->
<section id="contact">
<h2>Contact Us</h2>
<form action="mailto:youremail@example.com" method="post" enctype="text/plain">
<input type="text" name="name" placeholder="Your Name" required>
<input type="email" name="email" placeholder="Your Email" required>
<input type="text" name="event" placeholder="Event Type" required>
<input type="date" name="date" required>
<textarea name="message" rows="5" placeholder="Your Message" required></textarea>
<button type="submit">Send Message</button>
</form>
</section>

<!-- Booking Popup Form -->
<div id="popupForm">
<div class="form-container">
<span class="close-btn" id="closeFormBtn">&times;</span>
<h3>Book Your Event</h3>
<form action="mailto:youremail@example.com" method="post" enctype="text/plain">
<input type="text" name="name" placeholder="Your Name" required>
<input type="email" name="email" placeholder="Your Email" required>
<input type="text" name="event" placeholder="Event Type" required>
<input type="date" name="date" required>
<textarea name="message" rows="5" placeholder="Your Message" required></textarea>
<button type="submit">Send Message</button>
</form>
</div>
</div>

<!-- Footer -->
<footer>
<p>&copy; 2026 Francisco Radin Event Styling | Follow us: <a href="#">Instagram</a> | <a href="#">Facebook</a></p>
</footer>

<script src="https://cdnjs.cloudflare.com/ajax/libs/lightbox2/2.11.4/js/lightbox.min.js"></script>
<script>
const popup = document.getElementById('popupForm');
const openBtn = document.getElementById('openFormBtn');
const closeBtn = document.getElementById('closeFormBtn');

openBtn.addEventListener('click',()=>{popup.style.display='flex';});
closeBtn.addEventListener('click',()=>{popup.style.display='none';});
window.addEventListener('click',e=>{if(e.target==popup){popup.style.display='none';}});
</script>

</body>
</html>
