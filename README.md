# cakery_shop<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CAKERY SHOP - Artisan Cakes & Pastries</title>
    <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;600;700&family=Poppins:wght@300;400;500;600&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        :root {
            --primary: #d4a373;
            --primary-dark: #bc8a5f;
            --secondary: #faedcd;
            --accent: #e9c46a;
            --dark: #2d3436;
            --light: #fefae0;
            --white: #ffffff;
            --pink: #f8ad9d;
            --cream: #fff1e6;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        html {
            scroll-behavior: smooth;
        }

        body {
            font-family: 'Poppins', sans-serif;
            background-color: var(--light);
            color: var(--dark);
            overflow-x: hidden;
        }

        h1, h2, h3, h4 {
            font-family: 'Playfair Display', serif;
        }

        /* Navigation */
        nav {
            position: fixed;
            top: 0;
            width: 100%;
            background: rgba(255, 255, 255, 0.95);
            backdrop-filter: blur(10px);
            box-shadow: 0 2px 20px rgba(0,0,0,0.1);
            z-index: 1000;
            padding: 15px 0;
            transition: all 0.3s ease;
        }

        .nav-container {
            max-width: 1200px;
            margin: 0 auto;
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 0 20px;
        }

        .logo {
            font-family: 'Playfair Display', serif;
            font-size: 28px;
            font-weight: 700;
            color: var(--primary-dark);
            text-decoration: none;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .logo i {
            color: var(--pink);
        }

        .nav-links {
            display: flex;
            gap: 35px;
            list-style: none;
        }

        .nav-links a {
            text-decoration: none;
            color: var(--dark);
            font-weight: 500;
            font-size: 15px;
            position: relative;
            transition: color 0.3s;
        }

        .nav-links a::after {
            content: '';
            position: absolute;
            bottom: -5px;
            left: 0;
            width: 0;
            height: 2px;
            background: var(--primary);
            transition: width 0.3s;
        }

        .nav-links a:hover {
            color: var(--primary-dark);
        }

        .nav-links a:hover::after {
            width: 100%;
        }

        .mobile-menu {
            display: none;
            font-size: 24px;
            cursor: pointer;
        }

        /* Sections */
        section {
            min-height: 100vh;
            padding: 100px 20px 60px;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
        }

        /* Home Section */
        #home {
            background: linear-gradient(135deg, var(--cream) 0%, var(--secondary) 100%);
            display: flex;
            align-items: center;
            position: relative;
            overflow: hidden;
        }

        #home::before {
            content: '';
            position: absolute;
            top: -50%;
            right: -10%;
            width: 600px;
            height: 600px;
            background: radial-gradient(circle, var(--pink) 0%, transparent 70%);
            opacity: 0.3;
            border-radius: 50%;
        }

        .home-content {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 60px;
            align-items: center;
            position: relative;
            z-index: 1;
        }

        .home-text h1 {
            font-size: 64px;
            line-height: 1.1;
            color: var(--dark);
            margin-bottom: 20px;
        }

        .home-text h1 span {
            color: var(--primary-dark);
            display: block;
        }

        .home-text p {
            font-size: 18px;
            color: #666;
            margin-bottom: 30px;
            line-height: 1.8;
        }

        .btn {
            display: inline-block;
            padding: 15px 40px;
            background: var(--primary);
            color: white;
            text-decoration: none;
            border-radius: 50px;
            font-weight: 600;
            transition: all 0.3s;
            border: none;
            cursor: pointer;
            font-size: 16px;
        }

        .btn:hover {
            background: var(--primary-dark);
            transform: translateY(-3px);
            box-shadow: 0 10px 30px rgba(212, 163, 115, 0.4);
        }

        .btn-outline {
            background: transparent;
            border: 2px solid var(--primary);
            color: var(--primary);
            margin-left: 15px;
        }

        .btn-outline:hover {
            background: var(--primary);
            color: white;
        }

        .home-image {
            position: relative;
        }

        .home-image img {
            width: 100%;
            border-radius: 20px;
            box-shadow: 0 30px 60px rgba(0,0,0,0.15);
            animation: float 6s ease-in-out infinite;
        }

        @keyframes float {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-20px); }
        }

        .floating-badge {
            position: absolute;
            background: white;
            padding: 15px 25px;
            border-radius: 15px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
            display: flex;
            align-items: center;
            gap: 10px;
            animation: float 4s ease-in-out infinite;
        }

        .badge-1 {
            top: 20px;
            left: -30px;
            animation-delay: 0s;
        }

        .badge-2 {
            bottom: 40px;
            right: -20px;
            animation-delay: 2s;
        }

        .floating-badge i {
            font-size: 24px;
            color: var(--pink);
        }

        .floating-badge div {
            font-size: 12px;
        }

        .floating-badge div strong {
            display: block;
            font-size: 16px;
            color: var(--dark);
        }

        /* Services Section */
        #services {
            background: var(--white);
        }

        .section-header {
            text-align: center;
            margin-bottom: 60px;
        }

        .section-header h2 {
            font-size: 48px;
            color: var(--dark);
            margin-bottom: 15px;
        }

        .section-header p {
            color: #888;
            font-size: 18px;
        }

        .services-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 30px;
        }

        .service-card {
            background: var(--white);
            border-radius: 20px;
            padding: 40px 30px;
            text-align: center;
            box-shadow: 0 10px 40px rgba(0,0,0,0.08);
            transition: all 0.3s;
            border: 2px solid transparent;
        }

        .service-card:hover {
            transform: translateY(-10px);
            border-color: var(--primary);
            box-shadow: 0 20px 50px rgba(0,0,0,0.12);
        }

        .service-icon {
            width: 80px;
            height: 80px;
            background: var(--secondary);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            margin: 0 auto 25px;
            font-size: 32px;
            color: var(--primary-dark);
        }

        .service-card h3 {
            font-size: 24px;
            margin-bottom: 15px;
        }

        .service-card p {
            color: #666;
            line-height: 1.7;
        }

        /* Cake Gallery Section */
        #cakes {
            background: linear-gradient(to bottom, var(--secondary), var(--cream));
        }

        .cakes-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
            gap: 35px;
        }

        .cake-card {
            background: var(--white);
            border-radius: 24px;
            overflow: hidden;
            box-shadow: 0 15px 40px rgba(0,0,0,0.1);
            transition: all 0.4s;
            position: relative;
        }

        .cake-card:hover {
            transform: translateY(-15px);
            box-shadow: 0 25px 60px rgba(0,0,0,0.15);
        }

        .cake-image {
            position: relative;
            height: 280px;
            overflow: hidden;
        }

        .cake-image img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.5s;
        }

        .cake-card:hover .cake-image img {
            transform: scale(1.1);
        }

        .cake-badge {
            position: absolute;
            top: 15px;
            left: 15px;
            background: var(--pink);
            color: white;
            padding: 6px 16px;
            border-radius: 20px;
            font-size: 12px;
            font-weight: 600;
            text-transform: uppercase;
        }

        .cake-price {
            position: absolute;
            bottom: -20px;
            right: 20px;
            background: var(--primary);
            color: white;
            padding: 12px 25px;
            border-radius: 30px;
            font-size: 20px;
            font-weight: 700;
            box-shadow: 0 5px 20px rgba(212, 163, 115, 0.4);
        }

        .cake-info {
            padding: 40px 25px 25px;
        }

        .cake-info h3 {
            font-size: 24px;
            margin-bottom: 10px;
        }

        .cake-info .description {
            color: #666;
            font-size: 14px;
            margin-bottom: 20px;
            line-height: 1.6;
        }

        .ingredients {
            display: flex;
            flex-wrap: wrap;
            gap: 8px;
            margin-bottom: 20px;
        }

        .ingredient-tag {
            background: var(--secondary);
            color: var(--primary-dark);
            padding: 6px 14px;
            border-radius: 20px;
            font-size: 12px;
            font-weight: 500;
        }

        .ingredient-tag.cream {
            background: #ffe4e1;
            color: #c0392b;
        }

        .ingredient-tag.bread {
            background: #fff8dc;
            color: #b8860b;
        }

        .ingredient-tag.flavor {
            background: #e8f5e9;
            color: #2e7d32;
        }

        .cake-meta {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding-top: 15px;
            border-top: 1px solid #eee;
        }

        .rating {
            color: var(--accent);
            font-size: 14px;
        }

        .order-btn {
            background: var(--dark);
            color: white;
            padding: 8px 20px;
            border-radius: 20px;
            text-decoration: none;
            font-size: 13px;
            font-weight: 600;
            transition: all 0.3s;
        }

        .order-btn:hover {
            background: var(--primary);
        }

        /* Help Section */
        #help {
            background: var(--white);
        }

        .help-container {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 60px;
            align-items: start;
        }

        .faq-list {
            display: flex;
            flex-direction: column;
            gap: 15px;
        }

        .faq-item {
            background: var(--cream);
            border-radius: 15px;
            overflow: hidden;
            transition: all 0.3s;
        }

        .faq-item.active {
            box-shadow: 0 10px 30px rgba(0,0,0,0.08);
        }

        .faq-question {
            padding: 20px 25px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            cursor: pointer;
            font-weight: 600;
            font-size: 16px;
        }

        .faq-question i {
            transition: transform 0.3s;
            color: var(--primary);
        }

        .faq-item.active .faq-question i {
            transform: rotate(180deg);
        }

        .faq-answer {
            padding: 0 25px;
            max-height: 0;
            overflow: hidden;
            transition: all 0.3s;
            color: #666;
            line-height: 1.7;
        }

        .faq-item.active .faq-answer {
            padding: 0 25px 20px;
            max-height: 200px;
        }

        .help-image {
            position: relative;
        }

        .help-image img {
            width: 100%;
            border-radius: 20px;
            box-shadow: 0 20px 50px rgba(0,0,0,0.1);
        }

        .help-stats {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 20px;
            margin-top: 30px;
        }

        .stat-box {
            background: var(--white);
            padding: 25px;
            border-radius: 15px;
            text-align: center;
            box-shadow: 0 5px 20px rgba(0,0,0,0.05);
        }

        .stat-box h4 {
            font-size: 32px;
            color: var(--primary-dark);
            margin-bottom: 5px;
        }

        .stat-box p {
            color: #888;
            font-size: 14px;
        }

        /* Contact Section */
        #contact {
            background: linear-gradient(135deg, var(--dark) 0%, #3d3d3d 100%);
            color: white;
            position: relative;
            overflow: hidden;
        }

        #contact::before {
            content: '';
            position: absolute;
            top: -100px;
            right: -100px;
            width: 400px;
            height: 400px;
            background: radial-gradient(circle, var(--primary) 0%, transparent 70%);
            opacity: 0.2;
        }

        .contact-content {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 60px;
            position: relative;
            z-index: 1;
        }

        .contact-info h2 {
            font-size: 42px;
            margin-bottom: 20px;
        }

        .contact-info > p {
            color: #aaa;
            margin-bottom: 40px;
            line-height: 1.8;
        }

        .contact-details {
            display: flex;
            flex-direction: column;
            gap: 25px;
        }

        .contact-item {
            display: flex;
            align-items: center;
            gap: 20px;
        }

        .contact-icon {
            width: 50px;
            height: 50px;
            background: rgba(212, 163, 115, 0.2);
            border-radius: 12px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--primary);
            font-size: 20px;
        }

        .contact-item div strong {
            display: block;
            margin-bottom: 3px;
        }

        .contact-item div span {
            color: #aaa;
            font-size: 14px;
        }

        .social-links {
            display: flex;
            gap: 15px;
            margin-top: 30px;
        }

        .social-links a {
            width: 45px;
            height: 45px;
            background: rgba(255,255,255,0.1);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            text-decoration: none;
            transition: all 0.3s;
        }

        .social-links a:hover {
            background: var(--primary);
            transform: translateY(-3px);
        }

        .contact-form {
            background: rgba(255,255,255,0.05);
            padding: 40px;
            border-radius: 20px;
            backdrop-filter: blur(10px);
        }

        .form-group {
            margin-bottom: 20px;
        }

        .form-group label {
            display: block;
            margin-bottom: 8px;
            font-size: 14px;
            color: #ccc;
        }

        .form-group input,
        .form-group textarea {
            width: 100%;
            padding: 14px 18px;
            background: rgba(255,255,255,0.1);
            border: 1px solid rgba(255,255,255,0.2);
            border-radius: 12px;
            color: white;
            font-family: 'Poppins', sans-serif;
            font-size: 15px;
            transition: all 0.3s;
        }

        .form-group input:focus,
        .form-group textarea:focus {
            outline: none;
            border-color: var(--primary);
            background: rgba(255,255,255,0.15);
        }

        .form-group input::placeholder,
        .form-group textarea::placeholder {
            color: #888;
        }

        .form-group textarea {
            resize: vertical;
            min-height: 120px;
        }

        .submit-btn {
            width: 100%;
            padding: 16px;
            background: var(--primary);
            color: white;
            border: none;
            border-radius: 12px;
            font-size: 16px;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s;
            font-family: 'Poppins', sans-serif;
        }

        .submit-btn:hover {
            background: var(--primary-dark);
            transform: translateY(-2px);
        }

        /* Footer */
        footer {
            background: #1a1a1a;
            color: #888;
            text-align: center;
            padding: 30px 20px;
            font-size: 14px;
        }

        footer a {
            color: var(--primary);
            text-decoration: none;
        }

        /* Animations */
        .fade-in {
            opacity: 0;
            transform: translateY(30px);
            transition: all 0.8s ease;
        }

        .fade-in.visible {
            opacity: 1;
            transform: translateY(0);
        }

        /* Responsive */
        @media (max-width: 968px) {
            .home-content,
            .help-container,
            .contact-content {
                grid-template-columns: 1fr;
            }

            .home-text h1 {
                font-size: 42px;
            }

            .nav-links {
                display: none;
                position: absolute;
                top: 70px;
                left: 0;
                width: 100%;
                background: white;
                flex-direction: column;
                padding: 20px;
                box-shadow: 0 10px 30px rgba(0,0,0,0.1);
            }

            .nav-links.active {
                display: flex;
            }

            .mobile-menu {
                display: block;
            }

            .section-header h2 {
                font-size: 36px;
            }
        }

        @media (max-width: 600px) {
            .home-text h1 {
                font-size: 32px;
            }

            .btn-outline {
                margin-left: 0;
                margin-top: 10px;
            }

            .cakes-grid {
                grid-template-columns: 1fr;
            }
        }
    </style>
<base target="_blank">
</head>
<body>

    <!-- Navigation -->
    <nav id="navbar">
        <div class="nav-container">
            <a href="#home" class="logo">
                <i class="fas fa-birthday-cake"></i>
                CAKERY SHOP
            </a>
            <ul class="nav-links" id="navLinks">
                <li><a href="#home">Home</a></li>
                <li><a href="#services">Services</a></li>
                <li><a href="#cakes">Our Cakes</a></li>
                <li><a href="#help">Help</a></li>
                <li><a href="#contact">Contact Us</a></li>
            </ul>
            <div class="mobile-menu" onclick="toggleMenu()">
                <i class="fas fa-bars"></i>
            </div>
        </div>
    </nav>

    <!-- Home Section -->
    <section id="home">
        <div class="container">
            <div class="home-content">
                <div class="home-text fade-in">
                    <h1>Handcrafted <span>Perfection</span> in Every Slice</h1>
                    <p>Welcome to CAKERY SHOP, where every cake tells a story. We blend artisan craftsmanship with the finest ingredients to create unforgettable moments. From classic flavors to custom creations, we bake happiness into every bite.</p>
                    <div>
                        <a href="#cakes" class="btn">Explore Menu</a>
                        <a href="#contact" class="btn btn-outline">Order Now</a>
                    </div>
                </div>
                <div class="home-image fade-in">
                    <img src="https://images.unsplash.com/photo-1578985545062-69928b1d9587?w=600&h=700&fit=crop" alt="Beautiful layered cake">
                    <div class="floating-badge badge-1">
                        <i class="fas fa-star"></i>
                        <div>
                            <strong>4.9/5</strong>
                            Customer Rating
                        </div>
                    </div>
                    <div class="floating-badge badge-2">
                        <i class="fas fa-truck"></i>
                        <div>
                            <strong>Free Delivery</strong>
                            On orders over $50
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Services Section -->
    <section id="services">
        <div class="container">
            <div class="section-header fade-in">
                <h2>Our Services</h2>
                <p>Everything you need for the perfect celebration</p>
            </div>
            <div class="services-grid">
                <div class="service-card fade-in">
                    <div class="service-icon">
                        <i class="fas fa-birthday-cake"></i>
                    </div>
                    <h3>Custom Cakes</h3>
                    <p>Personalized designs for birthdays, weddings, and special occasions. Tell us your vision and we will bring it to life.</p>
                </div>
                <div class="service-card fade-in">
                    <div class="service-icon">
                        <i class="fas fa-cookie-bite"></i>
                    </div>
                    <h3>Pastry Selection</h3>
                    <p>Freshly baked croissants, macarons, tarts, and eclairs made daily with premium French techniques.</p>
                </div>
                <div class="service-card fade-in">
                    <div class="service-icon">
                        <i class="fas fa-truck-fast"></i>
                    </div>
                    <h3>Same-Day Delivery</h3>
                    <p>Need a cake in a hurry? We offer express delivery within the city to make your last-minute celebrations special.</p>
                </div>
                <div class="service-card fade-in">
                    <div class="service-icon">
                        <i class="fas fa-champagne-glasses"></i>
                    </div>
                    <h3>Event Catering</h3>
                    <p>Full dessert tables and catering services for corporate events, weddings, and private parties.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Cakes Gallery Section -->
    <section id="cakes">
        <div class="container">
            <div class="section-header fade-in">
                <h2>Our Signature Cakes</h2>
                <p>Handcrafted with love, priced with care</p>
            </div>
            <div class="cakes-grid">
                <!-- Cake 1 -->
                <div class="cake-card fade-in">
                    <div class="cake-image">
                        <img src="https://images.unsplash.com/photo-1565958011703-44f9829ba187?w=500&h=400&fit=crop" alt="Strawberry Dream Cake">
                        <span class="cake-badge">Bestseller</span>
                        <div class="cake-price">$45</div>
                    </div>
                    <div class="cake-info">
                        <h3>Strawberry Dream</h3>
                        <p class="description">Layers of soft vanilla sponge with fresh strawberry compote and whipped cream frosting.</p>
                        <div class="ingredients">
                            <span class="ingredient-tag cream">Whipped Cream</span>
                            <span class="ingredient-tag bread">Vanilla Sponge</span>
                            <span class="ingredient-tag flavor">Fresh Strawberry</span>
                            <span class="ingredient-tag flavor">Vanilla Bean</span>
                        </div>
                        <div class="cake-meta">
                            <div class="rating">
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <span style="color:#888;margin-left:5px;">(128)</span>
                            </div>
                            <a href="#contact" class="order-btn">Order Now</a>
                        </div>
                    </div>
                </div>

                <!-- Cake 2 -->
                <div class="cake-card fade-in">
                    <div class="cake-image">
                        <img src="https://images.unsplash.com/photo-1606890737304-57a1ca8a5b62?w=500&h=400&fit=crop" alt="Belgian Chocolate Fudge">
                        <span class="cake-badge">Popular</span>
                        <div class="cake-price">$52</div>
                    </div>
                    <div class="cake-info">
                        <h3>Belgian Chocolate Fudge</h3>
                        <p class="description">Rich dark chocolate layers with Belgian chocolate ganache and fudge chunks.</p>
                        <div class="ingredients">
                            <span class="ingredient-tag cream">Chocolate Ganache</span>
                            <span class="ingredient-tag bread">Chocolate Sponge</span>
                            <span class="ingredient-tag flavor">Belgian Dark Choc</span>
                            <span class="ingredient-tag flavor">Cocoa Powder</span>
                        </div>
                        <div class="cake-meta">
                            <div class="rating">
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star-half-alt"></i>
                                <span style="color:#888;margin-left:5px;">(96)</span>
                            </div>
                            <a href="#contact" class="order-btn">Order Now</a>
                        </div>
                    </div>
                </div>

                <!-- Cake 3 -->
                <div class="cake-card fade-in">
                    <div class="cake-image">
                        <img src="https://images.unsplash.com/photo-1542826438-bd32f43d626f?w=500&h=400&fit=crop" alt="Red Velvet Royale">
                        <span class="cake-badge">New</span>
                        <div class="cake-price">$48</div>
                    </div>
                    <div class="cake-info">
                        <h3>Red Velvet Royale</h3>
                        <p class="description">Classic red velvet with cream cheese frosting and a hint of cocoa, topped with edible roses.</p>
                        <div class="ingredients">
                            <span class="ingredient-tag cream">Cream Cheese</span>
                            <span class="ingredient-tag bread">Red Velvet Sponge</span>
                            <span class="ingredient-tag flavor">Cocoa</span>
                            <span class="ingredient-tag flavor">Buttermilk</span>
                        </div>
                        <div class="cake-meta">
                            <div class="rating">
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <span style="color:#888;margin-left:5px;">(74)</span>
                            </div>
                            <a href="#contact" class="order-btn">Order Now</a>
                        </div>
                    </div>
                </div>

                <!-- Cake 4 -->
                <div class="cake-card fade-in">
                    <div class="cake-image">
                        <img src="https://images.unsplash.com/photo-1519340333755-56e9c1d04579?w=500&h=400&fit=crop" alt="Lemon Blueberry Bliss">
                        <div class="cake-price">$42</div>
                    </div>
                    <div class="cake-info">
                        <h3>Lemon Blueberry Bliss</h3>
                        <p class="description">Zesty lemon sponge with blueberry compote and lemon buttercream, a refreshing summer favorite.</p>
                        <div class="ingredients">
                            <span class="ingredient-tag cream">Lemon Buttercream</span>
                            <span class="ingredient-tag bread">Lemon Sponge</span>
                            <span class="ingredient-tag flavor">Blueberry</span>
                            <span class="ingredient-tag flavor">Lemon Zest</span>
                        </div>
                        <div class="cake-meta">
                            <div class="rating">
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <span style="color:#888;margin-left:5px;">(62)</span>
                            </div>
                            <a href="#contact" class="order-btn">Order Now</a>
                        </div>
                    </div>
                </div>

                <!-- Cake 5 -->
                <div class="cake-card fade-in">
                    <div class="cake-image">
                        <img src="https://images.unsplash.com/photo-1621303837174-89787a7d4729?w=500&h=400&fit=crop" alt="Salted Caramel Delight">
                        <span class="cake-badge">Chef Special</span>
                        <div class="cake-price">$55</div>
                    </div>
                    <div class="cake-info">
                        <h3>Salted Caramel Delight</h3>
                        <p class="description">Moist caramel sponge with sea salt caramel drizzle and Swiss meringue buttercream.</p>
                        <div class="ingredients">
                            <span class="ingredient-tag cream">Swiss Meringue</span>
                            <span class="ingredient-tag bread">Caramel Sponge</span>
                            <span class="ingredient-tag flavor">Sea Salt Caramel</span>
                            <span class="ingredient-tag flavor">Brown Sugar</span>
                        </div>
                        <div class="cake-meta">
                            <div class="rating">
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star-half-alt"></i>
                                <span style="color:#888;margin-left:5px;">(89)</span>
                            </div>
                            <a href="#contact" class="order-btn">Order Now</a>
                        </div>
                    </div>
                </div>

                <!-- Cake 6 -->
                <div class="cake-card fade-in">
                    <div class="cake-image">
                        <img src="https://images.unsplash.com/photo-1551024601-bec78aea704b?w=500&h=400&fit=crop" alt="Tiramisu Classic">
                        <div class="cake-price">$50</div>
                    </div>
                    <div class="cake-info">
                        <h3>Tiramisu Classic</h3>
                        <p class="description">Italian espresso-soaked ladyfingers with mascarpone cream and a dusting of premium cocoa.</p>
                        <div class="ingredients">
                            <span class="ingredient-tag cream">Mascarpone</span>
                            <span class="ingredient-tag bread">Ladyfingers</span>
                            <span class="ingredient-tag flavor">Espresso</span>
                            <span class="ingredient-tag flavor">Marsala Wine</span>
                        </div>
                        <div class="cake-meta">
                            <div class="rating">
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <span style="color:#888;margin-left:5px;">(105)</span>
                            </div>
                            <a href="#contact" class="order-btn">Order Now</a>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Help Section -->
    <section id="help">
        <div class="container">
            <div class="section-header fade-in">
                <h2>Help & Support</h2>
                <p>Got questions? We have got answers</p>
            </div>
            <div class="help-container">
                <div class="faq-list fade-in">
                    <div class="faq-item active" onclick="toggleFaq(this)">
                        <div class="faq-question">
                            How far in advance should I order a custom cake?
                            <i class="fas fa-chevron-down"></i>
                        </div>
                        <div class="faq-answer">
                            We recommend placing custom cake orders at least 48 hours in advance. For wedding cakes or complex designs, please book 2 weeks ahead to ensure availability.
                        </div>
                    </div>
                    <div class="faq-item" onclick="toggleFaq(this)">
                        <div class="faq-question">
                            Do you offer eggless or vegan options?
                            <i class="fas fa-chevron-down"></i>
                        </div>
                        <div class="faq-answer">
                            Yes! We have a dedicated eggless and vegan menu. Our vegan cakes use plant-based creams and almond or oat milk. Just mention your dietary requirements when ordering.
                        </div>
                    </div>
                    <div class="faq-item" onclick="toggleFaq(this)">
                        <div class="faq-question">
                            What is your delivery area and timing?
                            <i class="fas fa-chevron-down"></i>
                        </div>
                        <div class="faq-answer">
                            We deliver within a 15-mile radius of our bakery. Standard delivery is between 10 AM - 6 PM. Express morning delivery (8-10 AM) is available for an additional $10.
                        </div>
                    </div>
                    <div class="faq-item" onclick="toggleFaq(this)">
                        <div class="faq-question">
                            Can I modify the ingredients or flavors?
                            <i class="fas fa-chevron-down"></i>
                        </div>
                        <div class="faq-answer">
                            Absolutely! We love custom requests. You can swap flavors, adjust sweetness, or add special ingredients. Contact us and our pastry chef will work with you.
                        </div>
                    </div>
                    <div class="faq-item" onclick="toggleFaq(this)">
                        <div class="faq-question">
                            What is your cancellation and refund policy?
                            <i class="fas fa-chevron-down"></i>
                        </div>
                        <div class="faq-answer">
                            Cancellations made 24 hours before delivery receive a full refund. Within 24 hours, we offer store credit. Same-day cancellations are non-refundable as ingredients are prepped fresh.
                        </div>
                    </div>
                </div>
                <div class="help-image fade-in">
                    <img src="https://images.unsplash.com/photo-1556217477-d325251ece38?w=500&h=600&fit=crop" alt="Baker decorating cake">
                    <div class="help-stats">
                        <div class="stat-box">
                            <h4>15K+</h4>
                            <p>Happy Customers</p>
                        </div>
                        <div class="stat-box">
                            <h4>50+</h4>
                            <p>Cake Varieties</p>
                        </div>
                        <div class="stat-box">
                            <h4>24h</h4>
                            <p>Support Available</p>
                        </div>
                        <div class="stat-box">
                            <h4>100%</h4>
                            <p>Fresh Ingredients</p>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section id="contact">
        <div class="container">
            <div class="contact-content">
                <div class="contact-info fade-in">
                    <h2>Get in Touch</h2>
                    <p>Have a special request or want to place an order? We would love to hear from you. Reach out and let us create something sweet together.</p>

                    <div class="contact-details">
                        <div class="contact-item">
                            <div class="contact-icon">
                                <i class="fas fa-location-dot"></i>
                            </div>
                            <div>
                                <strong>Visit Us</strong>
                                <span>123 Baker Street, Sweetville, CA 90210</span>
                            </div>
                        </div>
                        <div class="contact-item">
                            <div class="contact-icon">
                                <i class="fas fa-phone"></i>
                            </div>
                            <div>
                                <strong>Call Us</strong>
                                <span>+1 (555) 123-4567</span>
                            </div>
                        </div>
                        <div class="contact-item">
                            <div class="contact-icon">
                                <i class="fas fa-envelope"></i>
                            </div>
                            <div>
                                <strong>Email Us</strong>
                                <span>hello@cakeryshop.com</span>
                            </div>
                        </div>
                        <div class="contact-item">
                            <div class="contact-icon">
                                <i class="fas fa-clock"></i>
                            </div>
                            <div>
                                <strong>Opening Hours</strong>
                                <span>Mon - Sat: 8:00 AM - 8:00 PM | Sun: 9:00 AM - 6:00 PM</span>
                            </div>
                        </div>
                    </div>

                    <div class="social-links">
                        <a href="#"><i class="fab fa-facebook-f"></i></a>
                        <a href="#"><i class="fab fa-instagram"></i></a>
                        <a href="#"><i class="fab fa-twitter"></i></a>
                        <a href="#"><i class="fab fa-pinterest-p"></i></a>
                    </div>
                </div>

                <div class="contact-form fade-in">
                    <form onsubmit="handleSubmit(event)">
                        <div class="form-group">
                            <label>Your Name</label>
                            <input type="text" placeholder="John Doe" required>
                        </div>
                        <div class="form-group">
                            <label>Email Address</label>
                            <input type="email" placeholder="john@example.com" required>
                        </div>
                        <div class="form-group">
                            <label>Phone Number</label>
                            <input type="tel" placeholder="+1 (555) 000-0000">
                        </div>
                        <div class="form-group">
                            <label>Cake Preference / Message</label>
                            <textarea placeholder="Tell us about your dream cake..."></textarea>
                        </div>
                        <button type="submit" class="submit-btn">
                            <i class="fas fa-paper-plane"></i> Send Message
                        </button>
                    </form>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <p>Made with <i class="fas fa-heart" style="color:var(--pink);"></i> by CAKERY SHOP &copy; 2026. All rights reserved.</p>
    </footer>

    <script>
        // Mobile Menu Toggle
        function toggleMenu() {
            document.getElementById('navLinks').classList.toggle('active');
        }

        // FAQ Toggle
        function toggleFaq(element) {
            const allFaqs = document.querySelectorAll('.faq-item');
            allFaqs.forEach(faq => {
                if (faq !== element) faq.classList.remove('active');
            });
            element.classList.toggle('active');
        }

        // Form Submit Handler
        function handleSubmit(e) {
            e.preventDefault();
            alert('Thank you for reaching out! We will get back to you within 24 hours.');
            e.target.reset();
        }

        // Scroll Animation Observer
        const observerOptions = {
            threshold: 0.1,
            rootMargin: '0px 0px -50px 0px'
        };

        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.classList.add('visible');
                }
            });
        }, observerOptions);

        document.querySelectorAll('.fade-in').forEach(el => {
            observer.observe(el);
        });

        // Navbar Scroll Effect
        window.addEventListener('scroll', () => {
            const navbar = document.getElementById('navbar');
            if (window.scrollY > 50) {
                navbar.style.padding = '10px 0';
                navbar.style.boxShadow = '0 2px 30px rgba(0,0,0,0.15)';
            } else {
                navbar.style.padding = '15px 0';
                navbar.style.boxShadow = '0 2px 20px rgba(0,0,0,0.1)';
            }
        });

        // Smooth scroll for nav links
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    target.scrollIntoView({ behavior: 'smooth', block: 'start' });
                    document.getElementById('navLinks').classList.remove('active');
                }
            });
        });
    </script>

</body>
</html>
