# kpbappy.github.<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>KPBAPPY | Md Kazimul Parvej Bappy</title>

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;500;700&display=swap" rel="stylesheet">

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:'Poppins', sans-serif;
}

body{
    background:#0f172a;
    color:white;
    line-height:1.6;
}

header{
    display:flex;
    justify-content:space-between;
    align-items:center;
    padding:20px 8%;
    background:#111827;
}

.logo{
    font-size:22px;
    font-weight:700;
    color:#38bdf8;
}

nav a{
    color:white;
    text-decoration:none;
    margin-left:20px;
    font-weight:500;
    transition:0.3s;
}

nav a:hover{
    color:#38bdf8;
}

.hero{
    display:flex;
    justify-content:center;
    align-items:center;
    flex-direction:column;
    text-align:center;
    padding:120px 20px;
    background:linear-gradient(to right,#0ea5e9,#6366f1);
}

.hero h1{
    font-size:42px;
    margin-bottom:10px;
}

.hero h2{
    font-weight:300;
}

.btn{
    margin-top:25px;
    padding:12px 30px;
    background:white;
    color:black;
    border-radius:30px;
    text-decoration:none;
    font-weight:600;
}

section{
    padding:80px 8%;
    text-align:center;
}

.section-title{
    font-size:30px;
    margin-bottom:40px;
    color:#38bdf8;
}

.card-container{
    display:flex;
    justify-content:center;
    flex-wrap:wrap;
    gap:25px;
}

.card{
    background:#1f2937;
    padding:30px;
    border-radius:15px;
    width:280px;
    transition:0.3s;
}

.card:hover{
    transform:translateY(-8px);
}

footer{
    background:#111827;
    text-align:center;
    padding:25px;
}

@media(max-width:768px){
    .hero h1{
        font-size:30px;
    }
}
</style>
</head>

<body>

<header>
    <div class="logo">KPBAPPY.COM</div>
    <nav>
        <a href="#about">About</a>
        <a href="#education">Education</a>
        <a href="#skills">Skills</a>
        <a href="#contact">Contact</a>
    </nav>
</header>

<section class="hero">
    <h1>Md. Kazimul Parvej Bappy</h1>
    <h2>BSN | University of Dhaka</h2>
    <a href="#contact" class="btn">Contact Me</a>
</section>

<section id="about">
    <h2 class="section-title">About Me</h2>
    <p>
        I am a Bachelor of Science in Nursing (BSN) student under University of Dhaka.
        I am passionate about healthcare, education, and digital content creation.
        My goal is to serve humanity through professional nursing practice and knowledge sharing.
    </p>
</section>

<section id="education">
    <h2 class="section-title">Education</h2>
    <div class="card-container">
        <div class="card">
            <h3>BSN</h3>
            <p>University of Dhaka</p>
        </div>
        <div class="card">
            <h3>Field of Study</h3>
            <p>Nursing Science & Clinical Practice</p>
        </div>
    </div>
</section>

<section id="skills">
    <h2 class="section-title">Professional Skills</h2>
    <div class="card-container">
        <div class="card">
            <h3>Clinical Knowledge</h3>
            <p>Medical-Surgical, Obstetrics, Community Health</p>
        </div>
        <div class="card">
            <h3>Communication</h3>
            <p>Patient Care & Health Education</p>
        </div>
        <div class="card">
            <h3>Digital Skills</h3>
            <p>Content Creation, Basic Web Development</p>
        </div>
    </div>
</section>

<section id="contact">
    <h2 class="section-title">Contact</h2>
    <p>Email: yourmail@gmail.com</p>
    <p>Facebook: fb.com/yourprofile</p>
</section>

<footer>
    <p>© 2026 KPBAPPY.COM | All Rights Reserved</p>
</footer>

</body>
</html>
