# memoryvault.github.io
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1.0">
<title>ICREATESTUFF VHS VAULT</title>

<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=VT323&display=swap" rel="stylesheet">

<link rel="stylesheet" href="style.css">
</head>

<body>

<div id="password-screen">
    <div class="login-box">
        <h1>VIDEO VAULT</h1>
        <p>ENTER ACCESS CODE</p>

        <input type="password" id="passwordInput">
        <button onclick="checkPassword()">ENTER</button>

        <p id="error"></p>
    </div>
</div>

<div id="main-site">

<header>

<div class="scanline"></div>

<h1>ICREATESTUFF</h1>
<p>BROADCAST ARCHIVE</p>

<nav>
<a href="#vault">VAULT</a>
<a href="#about">ABOUT</a>
<a href="#contact">CONTACT</a>
</nav>

</header>

<section class="hero">

<h2>RECOVERED FOOTAGE</h2>

<p>
Welcome to the archive.
Private uploads.
Behind the scenes.
Exclusive content.
</p>

<button onclick="scrollToVault()">
ENTER VAULT
</button>

</section>

<section id="vault">

<h2>VIDEO VAULT</h2>

<input
type="text"
id="search"
placeholder="SEARCH ARCHIVE..."
onkeyup="searchVideos()">

<div class="video-grid">

<div class="card">
<video controls>
<source src="videos/vlog1.mp4">
</video>
<h3>Urban Exploration</h3>
</div>

<div class="card">
<video controls>
<source src="videos/vlog2.mp4">
</video>
<h3>Behind The Scenes</h3>
</div>

<div class="card">
<video controls>
<source src="videos/vlog3.mp4">
</video>
<h3>Creator Life</h3>
</div>

</div>

</section>

<section id="about">

<h2>ABOUT</h2>

<p>
Digital creator documenting projects,
experiments, adventures and exclusive footage.
</p>

</section>

<section id="contact">

<h2>CONTACT</h2>

<p>your@email.com</p>

<p>YouTube | TikTok | Instagram</p>

</section>

<footer>

<p>© 2026 ICREATESTUFF ARCHIVES</p>

</footer>

</div>

<script src="script.js"></script>

</body>
</html>