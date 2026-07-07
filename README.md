<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Template Design Sketch</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Arial,sans-serif;
}

body{
    background:#f3f3f3;
    padding:30px;
}

.container{
    max-width:1200px;
    margin:auto;
}

.section{
    background:#fff;
    border:3px dashed #666;
    border-radius:10px;
    padding:25px;
    margin-bottom:25px;
}

/* Header */

header{
    display:flex;
    justify-content:space-between;
    align-items:center;
}

.logo{
    width:170px;
    height:55px;
    border:2px dashed #666;
    display:flex;
    justify-content:center;
    align-items:center;
    font-weight:bold;
}

nav{
    display:flex;
    gap:15px;
}

nav div{
    border:2px dashed #666;
    padding:10px 18px;
}

/* Hero */

.hero{
    display:grid;
    grid-template-columns:1fr 1fr;
    gap:40px;
    align-items:center;
}

.hero h1{
    margin-bottom:15px;
}

.hero p{
    margin-bottom:25px;
}

.buttons{
    display:flex;
    gap:15px;
}

.btn{
    width:140px;
    height:45px;
    border:2px dashed #666;
    display:flex;
    justify-content:center;
    align-items:center;
}

.hero-image{
    height:320px;
    border:2px dashed #666;
    display:flex;
    justify-content:center;
    align-items:center;
    font-size:22px;
}

/* About */

.about{
    display:grid;
    grid-template-columns:250px 1fr;
    gap:25px;
}

.photo{
    height:250px;
    border:2px dashed #666;
    display:flex;
    justify-content:center;
    align-items:center;
}

.about-text{
    border:2px dashed #666;
    padding:20px;
}

/* Cards */

.grid{
    display:grid;
    grid-template-columns:repeat(3,1fr);
    gap:20px;
}

.card{
    height:180px;
    border:2px dashed #666;
    display:flex;
    justify-content:center;
    align-items:center;
    flex-direction:column;
    text-align:center;
}

.icon{
    width:50px;
    height:50px;
    border:2px dashed #666;
    border-radius:50%;
    margin-bottom:15px;
}

/* Testimonials */

.testimonials{
    display:grid;
    grid-template-columns:repeat(3,1fr);
    gap:20px;
}

.review{
    border:2px dashed #666;
    padding:20px;
    text-align:center;
    min-height:150px;
}

/* Contact */

.contact input,
.contact textarea{
    width:100%;
    padding:15px;
    margin:10px 0;
    border:2px dashed #666;
}

.contact textarea{
    height:140px;
    resize:none;
}

.contact button{
    width:180px;
    height:50px;
    border:2px dashed #666;
    background:white;
    cursor:pointer;
    font-size:16px;
}

/* Footer */

footer{
    text-align:center;
    font-weight:bold;
}

/* Responsive */

@media(max-width:900px){

.hero,
.about{
grid-template-columns:1fr;
}

.grid,
.testimonials{
grid-template-columns:1fr 1fr;
}

}

@media(max-width:600px){

header{
flex-direction:column;
gap:20px;
}

nav{
flex-wrap:wrap;
justify-content:center;
}

.hero{
grid-template-columns:1fr;
}

.grid,
.testimonials{
grid-template-columns:1fr;
}

.buttons{
flex-direction:column;
}

}
</style>

</head>
<body>

<div class="container">

<!-- HEADER -->
<div class="section">
<header>

<div class="logo">
TEMPLATE LOGO
</div>

<nav>
<div>Home</div>
<div>About</div>
<div>Services</div>
<div>Projects</div>
<div>Contact</div>
</nav>

</header>
</div>

<!-- HERO -->
<div class="section hero">

<div>
<h1>Hero Banner</h1>

<p>
Main Heading<br>
Short Description<br>
Call to Action
</p>

<div class="buttons">
<div class="btn">Learn More</div>
<div class="btn">Get Started</div>
</div>

</div>

<div class="hero-image">
Banner / Image
</div>

</div>

<!-- ABOUT -->
<div class="section about">

<div class="photo">
Profile Image
</div>

<div class="about-text">

<h2>About Section</h2>
<br>

<p>
Website information goes here.
</p>

<br>

<p>
Mission<br>
Vision<br>
Goals
</p>

</div>

</div>

<!-- SERVICES -->
<div class="section">

<h2 style="margin-bottom:20px;">Services</h2>

<div class="grid">

<div class="card">
<div class="icon"></div>
Service 1
</div>

<div class="card">
<div class="icon"></div>
Service 2
</div>

<div class="card">
<div class="icon"></div>
Service 3
</div>

</div>

</div>

<!-- PROJECTS -->
<div class="section">

<h2 style="margin-bottom:20px;">Featured Projects</h2>

<div class="grid">

<div class="card">
Project Image
<br><br>
Project 1
</div>

<div class="card">
Project Image
<br><br>
Project 2
</div>

<div class="card">
Project Image
<br><br>
Project 3
</div>

</div>

</div>

<!-- TESTIMONIALS -->
<div class="section">

<h2 style="margin-bottom:20px;">Testimonials</h2>

<div class="testimonials">

<div class="review">
★★★★★
<br><br>
Client Review
</div>

<div class="review">
★★★★★
<br><br>
Client Review
</div>

<div class="review">
★★★★★
<br><br>
Client Review
</div>

</div>

</div>

<!-- CONTACT -->
<div class="section contact">

<h2>Contact Us</h2>

<input type="text" placeholder="Your Name">

<input type="email" placeholder="Your Email">

<textarea placeholder="Your Message"></textarea>

<button>Submit</button>

</div>

<!-- FOOTER -->
<div class="section">

<footer>

Social Icons | Privacy Policy | Terms & Conditions

<br><br>

© 2026 Template Website

</footer>

</div>

</div>

</body>
</html>
