<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sheikh Sahab - Fresh Juice & Shakes</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Arial', sans-serif;
            line-height: 1.6;
            color: #333;
            overflow-x: hidden;
        }

        /* Header */
        header {
            background: linear-gradient(135deg, #ff6b35, #f7931e);
            color: white;
            padding: 1rem 0;
            position: fixed;
            width: 100%;
            top: 0;
            z-index: 1000;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
        }

        nav {
            max-width: 1200px;
            margin: 0 auto;
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 0 2rem;
        }

        .logo {
            font-size: 2rem;
            font-weight: bold;
            text-decoration: none;
            color: white;
        }

        .nav-links {
            display: flex;
            list-style: none;
            gap: 2rem;
        }

        .nav-links a {
            color: white;
            text-decoration: none;
            font-weight: 500;
            transition: color 0.3s;
        }

        .nav-links a:hover {
            color: #ffd700;
        }

        /* Hero Section */
        .hero {
            background: linear-gradient(rgba(0,0,0,0.5), rgba(0,0,0,0.5)), url('data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1200 600"><rect fill="%23ff6b35" width="1200" height="600"/><circle fill="%23f7931e" cx="300" cy="200" r="150"/><circle fill="%2333d9b2" cx="900" cy="400" r="120"/><circle fill="%23a8e6cf" cx="600" cy="150" r="80"/></svg>');
            background-size: cover;
            height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            color: white;
            margin-top: 80px;
        }

        .hero-content h1 {
            font-size: 4rem;
            margin-bottom: 1rem;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.5);
        }

        .hero-content p {
            font-size: 1.5rem;
            margin-bottom: 2rem;
        }

        .cta-button {
            display: inline-block;
            background: #ffd700;
            color: #333;
            padding: 1rem 2rem;
            text-decoration: none;
            border-radius: 50px;
            font-weight: bold;
            font-size: 1.2rem;
            transition: transform 0.3s, box-shadow 0.3s;
        }

        .cta-button:hover {
            transform: translateY(-3px);
            box-shadow: 0 10px 20px rgba(0,0,0,0.2);
        }

        /* Menu Section */
        .menu {
            padding: 5rem 2rem;
            max-width: 1200px;
            margin: 0 auto;
        }

        .section-title {
            text-align: center;
            font-size: 3rem;
            margin-bottom: 3rem;
            color: #ff6b35;
        }

        .menu-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
        }

        .menu-item {
            background: white;
            padding: 2rem;
            border-radius: 20px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
            text-align: center;
            transition: transform 0.3s, box-shadow 0.3s;
        }

        .menu-item:hover {
            transform: translateY(-10px);
            box-shadow: 0 20px 40px rgba(0,0,0,0.2);
        }

        .menu-item img {
            width: 100%;
            height: 200px;
            object-fit: cover;
            border-radius: 15px;
            margin-bottom: 1rem;
        }

        .menu-item h3 {
            font-size: 1.5rem;
            margin-bottom: 1rem;
            color: #ff6b35;
        }

        .price {
            font-size: 1.8rem;
            font-weight: bold;
            color: #f7931e;
            margin: 1rem 0;
        }

        /* About Section */
        .about {
            background: #f8f9fa;
            padding: 5rem 2rem;
            text-align: center;
        }

        .about-content {
            max-width: 800px;
            margin: 0 auto;
        }

        /* Contact Section */
        .contact {
            padding: 5rem 2rem;
            max-width: 1200px;
            margin: 0 auto;
        }

        .contact-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 3rem;
            margin-top: 3rem;
        }

        .contact-info h3 {
            color: #ff6b35;
            margin-bottom: 1rem;
        }

        .contact-form {
            background: white;
            padding: 2rem;
            border-radius: 20px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
        }

        .form-group {
            margin-bottom: 1.5rem;
        }

        .form-group input,
        .form-group textarea {
            width: 100%;
            padding: 1rem;
            border: 2px solid #eee;
            border-radius: 10px;
            font-size: 1rem;
            transition: border-color 0.3s;
        }

        .form-group input:focus,
        .form-group textarea:focus {
            outline: none;
            border-color: #ff6b35;
        }

        /* Footer */
        footer {
            background: #333;
            color: white;
            text-align: center;
            padding: 2rem;
        }

        /* Responsive */
        @media (max-width: 768px) {
            .nav-links {
                display: none;
            }

            .hero-content h1 {
                font-size: 2.5rem;
            }

            .contact-grid {
                grid-template-columns: 1fr;
            }

            .menu-grid {
                grid-template-columns: 1fr;
            }
        }

        /* Animations */
        @keyframes fadeInUp {
            from {
                opacity: 0;
                transform: translateY(30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .menu-item,
        .contact-form {
            animation: fadeInUp 0.6s ease forwards;
        }
    </style>
</head>
<body>
    <!-- Header -->
    <header>
        <nav>
            <a href="#" class="logo">🍹 Sheikh Sahab</a>
            <ul class="nav-links">
                <li><a href="#home">Home</a></li>
                <li><a href="#menu">Menu</a></li>
                <li><a href="#about">About</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>
        </nav>
    </header>

    <!-- Hero Section -->
    <section id="home" class="hero">
        <div class="hero-content">
            <h1>🍹 Sheikh Sahab</h1>
            <p>Freshly Squeezed Juices & Creamy Shakes</p>
            <a href="#menu" class="cta-button">View Menu</a>
        </div>
    </section>

    <!-- Menu Section -->
    <section id="menu" class="menu">
        <h2 class="section-title">Our Menu</h2>
        <div class="menu-grid">
            <div class="menu-item">
                <div style="background: linear-gradient(45deg, #ff6b35, #f7931e); height: 200px; border-radius: 15px; display: flex; align-items: center; justify-content: center; color: white; font-size: 4rem; margin-bottom: 1rem;">🍊</div>
                <h3>Orange Blast</h3>
                <p>Freshly squeezed oranges with a hint of mint</p>
                <div class="price">₹99</div>
            </div>
            <div class="menu-item">
                <div style="background: linear-gradient(45deg, #33d9b2, #2dd4bf); height: 200px; border-radius: 15px; display: flex; align-items: center; justify-content: center; color: white; font-size: 4rem; margin-bottom: 1rem;">🍓</div>
                <h3>Berry Shake</h3>
                <p>Mixed berries, yogurt, and honey</p>
                <div class="price">₹129</div>
            </div>
            <div class="menu-item">
                <div style="background: linear-gradient(45deg, #667eea, #764ba2); height: 200px; border-radius: 15px; display: flex; align-items: center; justify-content: center; color: white; font-size: 4rem; margin-bottom: 1rem;">🥭</div>
                <h3>Mango Lassi</h3>
                <p>Rich mango pulp with creamy yogurt</p>
                <div class="price">₹119</div>
            </div>
            <div class="menu-item">
                <div style="background: linear-gradient(45deg, #f093fb, #f5576c); height: 200px; border-radius: 15px; display: flex; align-items: center; justify-content: center; color: white; font-size: 4rem; margin-bottom: 1rem;">🍍</div>
                <h3>Pineapple Twist</h3>
                <p>Fresh pineapple with coconut water</p>
                <div class="price">₹109</div>
            </div>
            <div class="menu-item">
                <div style="background: linear-gradient(45deg, #4facfe, #00f2fe); height: 200px; border-radius: 15px; display: flex; align-items: center; justify-content: center; color: white; font-size: 4rem; margin-bottom: 1rem;">🍉</div>
                <h3>Watermelon Cooler</h3>
                <p>Chilled watermelon with lemon</p>
                <div class="price">₹89</div>
            </div>
            <div class="menu-item">
                <div style="background: linear-gradient(45deg, #43e97b, #38f9d7); height: 200px; border-radius: 15px; display: flex; align-items: center; justify-content: center; color: white; font-size: 4rem; margin-bottom: 1rem;">🍌</div>
                <h3>Banana Shake</h3>
                <p>Creamy banana with milk and almonds</p>
                <div class="price">₹99</div>
            </div>
        </div>
    </section>

    <!-- About Section -->
    <section id="about" class="about">
        <div class="about-content">
            <h2 class="section-title">About Sheikh Sahab</h2>
            <p>Established with a passion for fresh, healthy drinks, Sheikh Sahab brings you the finest juices and shakes made from the freshest fruits and ingredients. Every sip is a burst of natural flavors and goodness!</p>
            <p>Visit us for a refreshing experience that revitalizes your body and soul.</p>
        </div>
    </section>

    <!-- Contact Section -->
    <section id="contact" class="contact">
        <h2 class="section-title">Visit Us</h2>
        <div class="contact-grid">
            <div class="contact-info">
                <h3>📍 Location</h3>
                <p>Main Market, Your City<br>Opposite Town Hall</p>
                
                <h3>📱 Contact</h3>
                <p>Phone: +91 98765 43210<br>Email: sheikhsahab@gmail.com</p>
                
                <h3>🕒 Hours</h3>
                <p>Mon-Sun: 9AM - 11PM</p>
            </div>
            <form class="contact-form">
                <div class="form-group">
                    <input type="text" placeholder="Your Name" required>
                </div>
                <div class="form-group">
                    <input type="tel" placeholder="Your Phone" required>
                </div>
                <div class="form-group">
                    <input type="email" placeholder="Your Email">
                </div>
                <div class="form-group">
                    <textarea rows="5" placeholder="Your Message"></textarea>
                </div>
                <button type="submit" class="cta-button" style="width: 100%;">Send Message</button>
            </form>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <p>&copy; 2024 Sheikh Sahab Juice & Shakes. All rights reserved. 🍹</p>
    </footer>

    <script>
        // Smooth scrolling for navigation links
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    target.scrollIntoView({
                        behavior: 'smooth',
                        block: 'start'
                    });
                }
            });
        });

        // Form submission
        document.querySelector('.contact-form').addEventListener('submit', function(e) {
            e.preventDefault();
            alert('Thank you for your message! We will contact you soon. 🍹');
            this.reset();
        });

        // Add scroll effect to header
        window.addEventListener('scroll', function() {
            const header = document.querySelector('header');
            if (window.scrollY > 100) {
                header.style.background = 'rgba(255, 107, 53, 0.95)';
                header.style.backdropFilter = 'blur(10px)';
            } else {
                header.style.background = 'linear-gradient(135deg, #ff6b35, #f7931e)';
                header.style.backdropFilter = 'none';
            }
        });
    </script>
</body>
</html># sheikh-sahab
