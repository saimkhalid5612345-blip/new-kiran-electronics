
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>New Kiran Electronics</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: Arial, sans-serif;
}

html {
    scroll-behavior: smooth;
}

body {
    background: #081525;
    color: white;
}

/* NAVBAR */
header {
    background: #101f32;
    padding: 12px 6%;
    display: flex;
    justify-content: space-between;
    align-items: center;
    border-bottom: 2px solid #d9a52c;
    flex-wrap: wrap;
}

.logo {
    display: flex;
    align-items: center;
    gap: 12px;
}

.logo img {
    width: 65px;
    height: 55px;
    object-fit: contain;
}

.logo h2 {
    color: #f5bd3e;
    font-size: 21px;
}

nav a {
    color: white;
    text-decoration: none;
    margin-left: 22px;
    font-size: 15px;
}

nav a:hover {
    color: #f5bd3e;
}

/* HERO */
.hero {
    min-height: 520px;
    display: flex;
    align-items: center;
    justify-content: center;
    text-align: center;
    padding: 60px 20px;
    background: linear-gradient(135deg, #081525, #193653);
}

.hero h1 {
    font-size: 52px;
    margin-bottom: 20px;
}

.hero h1 span {
    color: #f5bd3e;
}

.hero p {
    color: #c5cfda;
    font-size: 18px;
    margin-bottom: 30px;
}

.btn {
    display: inline-block;
    background: #eeb52f;
    color: #101010;
    padding: 14px 28px;
    border-radius: 6px;
    text-decoration: none;
    font-weight: bold;
    transition: 0.3s;
}

.btn:hover {
    background: white;
    transform: translateY(-3px);
}

/* SECTIONS */
section {
    padding: 75px 8%;
}

.section-title {
    text-align: center;
    font-size: 35px;
    margin-bottom: 15px;
    color: #f5bd3e;
}

.subtitle {
    text-align: center;
    color: #b8c3d0;
    margin-bottom: 40px;
}

/* PRODUCTS */
.products {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 25px;
}

.product-card {
    background: #14283e;
    padding: 35px 20px;
    text-align: center;
    border-radius: 12px;
    border: 1px solid #344b62;
    transition: 0.3s;
}

.product-card:hover {
    transform: translateY(-8px);
    border-color: #eeb52f;
}

.product-card h3 {
    color: #f5bd3e;
    margin-bottom: 12px;
    font-size: 21px;
}

.product-card p {
    color: #c5cfda;
    line-height: 1.6;
}

/* ABOUT */
.about {
    background: #101f32;
    text-align: center;
}

.about p {
    max-width: 800px;
    margin: 20px auto;
    color: #c5cfda;
    line-height: 1.9;
    font-size: 16px;
}

/* CONTACT */
.contact {
    background: #081525;
    text-align: center;
}

.contact-intro {
    color: #c5cfda;
    margin: 15px 0 40px;
}

.contact-details {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 22px;
    margin-top: 35px;
}

.contact-card {
    background: #14283e;
    padding: 30px 20px;
    border-radius: 12px;
    border: 1px solid #344b62;
    transition: 0.3s;
}

.contact-card:hover {
    transform: translateY(-5px);
    border-color: #eeb52f;
}

.contact-card h3 {
    color: #f5bd3e;
    font-size: 21px;
    margin-bottom: 20px;
}

.contact-card p {
    color: #d0d9e4;
    margin: 15px 0;
    line-height: 1.8;
}

.contact-card a {
    color: #f5bd3e;
    text-decoration: none;
    font-weight: bold;
}

.contact-card a:hover {
    color: white;
}

.contact-icon {
    font-size: 25px;
    margin-right: 7px;
}

/* WHATSAPP BUTTON */
.whatsapp-btn {
    display: inline-block;
    margin-top: 20px;
    padding: 13px 23px;
    background: #20bd62;
    color: white !important;
    border-radius: 7px;
    text-decoration: none;
}

.whatsapp-btn:hover {
    background: #159c4e;
}

/* FOOTER */
footer {
    background: #050d17;
    padding: 30px 15px;
    text-align: center;
    color: #aaa;
    border-top: 1px solid #344b62;
}

footer span {
    color: #f5bd3e;
}

/* MOBILE */
@media(max-width: 850px) {

    header {
        flex-direction: column;
        gap: 18px;
    }

    nav a {
        margin: 8px;
        display: inline-block;
    }

    .products {
        grid-template-columns: repeat(2, 1fr);
    }

    .contact-details {
        grid-template-columns: 1fr;
    }

    .hero h1 {
        font-size: 38px;
    }
}

@media(max-width: 550px) {

    .products {
        grid-template-columns: 1fr;
    }

    nav {
        text-align: center;
    }

    .logo h2 {
        font-size: 17px;
    }

    .hero h1 {
        font-size: 32px;
    }

    section {
        padding: 55px 6%;
    }
}

</style>
</head>

<body>

<!-- NAVBAR -->
<header>

    <div class="logo">

        <!-- Logo image -->
        <img src="logo.webp" alt="New Kiran Electronics Logo">

        <h2>NEW KIRAN ELECTRONICS</h2>

    </div>

    <nav>
        <a href="#home">Home</a>
        <a href="#products">Products</a>
        <a href="#about">About Us</a>
        <a href="#contact">Contact</a>
    </nav>

</header>


<!-- HOME SECTION -->
<div class="hero" id="home">

    <div>

        <h1>Welcome to <span>New Kiran Electronics</span></h1>

        <p>
            Your Trusted Place for Quality Speaker Parts
            and Electronic Components.
        </p>

        <a href="#products" class="btn">
            Explore Products
        </a>

    </div>

</div>


<!-- PRODUCTS SECTION -->
<section id="products">

    <h2 class="section-title">Our Products</h2>

    <p class="subtitle">
        Quality Speaker Parts and Electronic Components
    </p>

    <div class="products">

        <div class="product-card">
            <h3>Speaker Cones</h3>
            <p>
                Quality speaker cones for different
                speaker models.
            </p>
        </div>

        <div class="product-card">
            <h3>Voice Coils</h3>
            <p>
                Speaker voice coils for repair
                and replacement.
            </p>
        </div>

        <div class="product-card">
            <h3>Speaker Coils</h3>
            <p>
                Reliable components for
                speaker systems.
            </p>
        </div>

        <div class="product-card">
            <h3>Speaker Parts</h3>
            <p>
                Different parts and components
                for speakers.
            </p>
        </div>

        <div class="product-card">
            <h3>China Products</h3>
            <p>
                Explore our range of China
                speaker components.
            </p>
        </div>

        <div class="product-card">
            <h3>Taiwan Products</h3>
            <p>
                Explore our range of Taiwan
                speaker components.
            </p>
        </div>

    </div>

</section>


<!-- ABOUT SECTION -->
<section class="about" id="about">

    <h2 class="section-title">
        About New Kiran Electronics
    </h2>

    <p>
        New Kiran Electronics deals in speaker parts
        and electronic components. We aim to provide
        quality products and helpful customer service.
        We offer different speaker components including
        speaker cones, voice coils and other parts.
        Contact us to learn more about our products
        and availability.
    </p>

</section>


<!-- CONTACT SECTION -->
<section class="contact" id="contact">

    <h2 class="section-title">Contact Us</h2>

    <p class="contact-intro">
        Get in touch with New Kiran Electronics
        for quality speaker parts and components.
    </p>

    <div class="contact-details">


        <!-- LOCATION -->
        <div class="contact-card">

            <h3>
                <span class="contact-icon">📍</span>
                Our Location
            </h3>

            <p>
                Imran Centre,<br>
                Qazi Centre,<br>
                16-Hall Road,<br>
                Lahore, Pakistan.
            </p>

            <a href="https://www.google.com/maps/search/?api=1&query=16+Hall+Road+Lahore"
               target="_blank">
                📍 View Location
            </a>

        </div>


        <!-- CALL -->
        <div class="contact-card">

            <h3>
                <span class="contact-icon">📞</span>
                Call Us
            </h3>

            <p>
                <strong>Khalid Mahmood</strong>
                <br>
                <a href="tel:03004113646">
                    📞 0300 4113646
                </a>
            </p>

            <hr style="border:0;border-top:1px solid #344b62;margin:18px 0;">

            <p>
                <strong>Talha Khalid</strong>
                <br>
                <a href="tel:03203027140">
                    📞 0320 3027140
                </a>
            </p>

        </div>


        <!-- WHATSAPP -->
        <div class="contact-card">

            <h3>
                <span class="contact-icon">🟢</span>
                WhatsApp
            </h3>

            <p>
                <strong>Talha Khalid</strong>
                <br>
                WhatsApp Contact:
            </p>

            <a class="whatsapp-btn"
               href="https://wa.me/923203027140"
               target="_blank">

               🟢 Chat on WhatsApp

            </a>

            <p>0320 3027140</p>

        </div>


    </div>

</section>


<!-- FOOTER -->
<footer>

    <p>
        © New Kiran Electronics |
        All Rights Reserved
    </p>

    <p style="margin-top:10px;">
        Quality Speaker Parts & Electronic Components
    </p>

</footer>


</body>
</html>
