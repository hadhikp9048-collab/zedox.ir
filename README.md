<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ZEDOX Online Store</title>
    <style>
        /* Basic Reset */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        /* Body and Global Styles */
        body {
            font-family: 'Arial', sans-serif;
            background-color: #121212;
            color: #fff;
            height: 100%;
            overflow: hidden; /* Prevents scrolling */
        }

        /* Full-Screen Video Background */
        .video-background {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            object-fit: cover; /* Ensures the video covers the entire screen */
            z-index: -1; /* Places video behind content */
        }

        /* Header */
        .header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 20px;
            background-color: rgba(31, 31, 31, 0.7); /* Transparent dark background for header */
            position: fixed;
            top: 0;
            left: 0;
            right: 0;
            z-index: 10;
        }

        .header .logo h1 {
            font-size: 2rem;
            color: #00bcd4;
        }

        .header nav ul {
            list-style-type: none;
        }

        .header nav ul li {
            display: inline-block;
            margin: 0 20px;
        }

        .header nav ul li a {
            text-decoration: none;
            color: #fff;
            font-size: 1rem;
            transition: color 0.3s;
        }

        .header nav ul li a:hover {
            color: #00bcd4;
        }

        /* Hero Section */
        .hero {
            position: relative;
            height: 100vh; /* Full viewport height */
            display: flex;
            justify-content: center;
            align-items: center;
            text-align: center;
            padding-top: 70px; /* Offset for fixed header */
        }

        .hero-content h2 {
            font-size: 3rem;
            color: #fff;
            z-index: 1;
        }

        .hero-content p {
            font-size: 1.5rem;
            color: #fff;
            z-index: 1;
        }

        .hero-content button {
            background-color: #00bcd4;
            border: none;
            color: #fff;
            font-size: 1rem;
            padding: 10px 20px;
            cursor: pointer;
            margin-top: 20px;
            transition: background-color 0.3s;
            z-index: 1;
        }

        .hero-content button:hover {
            background-color: #008c9e;
        }

        /* Products Section */
        .products {
            padding: 50px 0;
            background-color: rgba(31, 31, 31, 0.8); /* Transparent background for products */
            text-align: center;
        }

        .products h2 {
            font-size: 2.5rem;
            margin-bottom: 30px;
        }

        .product-list {
            display: flex;
            justify-content: space-around;
            flex-wrap: wrap;
        }

        .product-card {
            background-color: #333;
            padding: 20px;
            margin: 20px;
            border-radius: 10px;
            text-align: center;
            width: 280px;
        }

        .product-card img {
            width: 100%;
            height: auto;
            border-radius: 10px;
        }

        .product-card h3 {
            font-size: 1.5rem;
            margin: 20px 0;
        }

        .product-card p {
            font-size: 1.2rem;
            color: #00bcd4;
        }

        .product-card .add-to-cart {
            background-color: #00bcd4;
            border: none;
            color: #fff;
            padding: 10px 20px;
            cursor: pointer;
            transition: background-color 0.3s;
        }

        .product-card .add-to-cart:hover {
            background-color: #008c9e;
        }

        /* Contact Section */
        .contact {
            padding: 50px 20px;
            background-color: rgba(18, 18, 18, 0.8); /* Transparent background for contact */
            text-align: center;
        }

        .contact h2 {
            font-size: 2.5rem;
            margin-bottom: 20px;
        }

        .contact form input,
        .contact form textarea {
            width: 80%;
            padding: 10px;
            margin: 10px 0;
            border-radius: 5px;
            border: 1px solid #333;
            background-color: #1e1e1e;
            color: #fff;
        }

        .contact form button {
            background-color: #00bcd4;
            border: none;
            padding: 10px 20px;
            color: #fff;
            font-size: 1rem;
            border-radius: 5px;
            cursor: pointer;
            transition: background-color 0.3s;
        }

        .contact form button:hover {
            background-color: #008c9e;
        }

        /* Footer */
        .footer {
            background-color: #1f1f1f;
            padding: 20px;
            text-align: center;
        }

        .footer p {
            color: #fff;
        }
    </style>
</head>

<body>
    <!-- Video Background -->
    <video class="video-background" autoplay muted loop>
        <source src="bgvideo.mp4" type="video/mp4">
        Your browser does not support the video tag.
    </video>

    <header class="header">
        <div class="logo">
            <h1>ZEDOX</h1>
        </div>
        <nav>
            <ul>
                <li><a href="#home">Home</a></li>
                <li><a href="#products">Products</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>
        </nav>
    </header>

    <section id="home" class="hero">
        <div class="hero-content">
            <h2>Welcome to ZEDOX Store</h2>
            <p>Your one-stop shop for futuristic products</p>
            <button id="shopNowBtn">Shop Now</button>
        </div>
    </section>

    <section id="products" class="products">
        <h2>Featured Products</h2>
        <div class="product-list">
            <!-- Product 1 -->
            <div class="product-card">
                <img src="https://via.placeholder.com/300x300" alt="Product 1">
                <h3>Smart Watch</h3>
                <p>$199.99</p>
                <button class="add-to-cart">Add to Cart</button>
            </div>
            <!-- Product 2 -->
            <div class="product-card">
                <img src="https://via.placeholder.com/300x300" alt="Product 2">
                <h3>Wireless Headphones</h3>
                <p>$149.99</p>
                <button class="add-to-cart">Add to Cart</button>
            </div>
            <!-- Product 3 -->
            <div class="product-card">
                <img src="https://via.placeholder.com/300x300" alt="Product 3">
                <h3>Smartphone</h3>
                <p>$999.99</p>
                <button class="add-to-cart">Add to Cart</button>
            </div>
        </div>
    </section>

    <section id="contact" class="contact">
        <h2>Contact Us</h2>
        <form id="contactForm">
            <input type="text" placeholder="Your Name" required>
            <input type="email" placeholder="Your Email" required>
            <textarea placeholder="Your Message" required></textarea>
            <button type="submit">Send Message</button>
        </form>
    </section>

    <footer class="footer">
        <p>&copy; 2026 ZEDOX Online Store. All Rights Reserved.</p>
    </footer>

    <script>
        // Adding a basic click event for the Shop Now button
        document.getElementById('shopNowBtn').addEventListener('click', function () {
            alert('Redirecting to the products section...');
            window.location.href = '#products';
        });

        // Handling Add to Cart buttons (example)
        const addToCartButtons = document.querySelectorAll('.add-to-cart');
        addToCartButtons.forEach(button => {
            button.addEventListener('click', function () {
                alert('Product added to your cart!');
            });
        });
    </script>
</body>

</html>
