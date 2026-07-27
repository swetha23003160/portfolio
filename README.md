# Ex01 Portfolio
## Date:27/07/2026

## AIM
To create a Portfolio using HTML and CSS.

## ALGORITHM
### STEP 1
Create an HTML file (index.html)

### STEP 2
Create a CSS file (style.css)

### STEP 3
Include a navigation bar with links to different sections.

### STEP 4
Add structured sections for introduction, about, projects, and contact details.

### STEP 5
Define global styles for fonts, colors, and layout.

### STEP 6
Style the header, navigation bar, and sections.

### STEP 7
Use Flexbox or CSS Grid for layout design.

### STEP 8
Add hover effects and transitions for interactivity.

### STEP 9
Add Images and Media.

### STEP 10
Use optimized images for a professional look.

### STEP 11
Open the HTML file in a browser to check layout and functionality.

### STEP 12
Fix styling issues and refine content placement.

### STEP 13
Deploy the Portfolio.

### STEP 14
Upload to GitHub Pages for free hosting.

## PROGRAM
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Portfolio</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<header>
    <h1>Swetha Murali</h1>
    <nav>
        <a href="#about">About</a>
        <a href="#skills">Skills</a>
        <a href="#projects">Projects</a>
        <a href="#contact">Contact</a>
    </nav>
</header>

<section class="hero">
    <img src="profile.jpg" alt="My Photo">
    <div class="hero-text">
        <h2>Hello, I'm Swetha 👋</h2>
        <p>A passionate Computer Science Student and Web Developer.</p>
        <a href="#contact" class="btn">Contact Me</a>
    </div>
</section>

<section id="about">
    <h2>About Me</h2>
    <p>
        I am a Computer Science Engineering student with an interest in
        Web Development, Java Programming, HTML, CSS, JavaScript and Python.
        I enjoy creating responsive websites and learning new technologies.
    </p>
</section>

<section id="skills">
    <h2>My Skills</h2>

    <div class="skills">
        <div class="card">HTML</div>
        <div class="card">CSS</div>
        <div class="card">JavaScript</div>
        <div class="card">Java</div>
        <div class="card">Python</div>
        <div class="card">SQL</div>
        <div class="card">Git & GitHub</div>
        <div class="card">Responsive Design</div>
    </div>
</section>

<section id="projects">
    <h2>Projects</h2>

    <div class="project-box">
        <h3>RFID Door Lock System</h3>
        <p>
            Smart door locking system using RFID technology for secure access.
        </p>
    </div>

    <div class="project-box">
        <h3>Touch Sensor using 555 Timer</h3>
        <p>
            Electronic touch sensor project developed using 555 Timer IC.
        </p>
    </div>

    <div class="project-box">
        <h3>Personal Portfolio Website</h3>
        <p>
            Responsive portfolio website using HTML and CSS.
        </p>
    </div>

</section>

<section id="contact">
    <h2>Contact Me</h2>

    <p>📧 Email: yourmail@gmail.com</p>
    <p>📱 Phone: +91 XXXXX XXXXX</p>
    <p>📍 Chennai, Tamil Nadu</p>

</section>

<footer>
    <p>© 2026 Swetha Murali | All Rights Reserved</p>
</footer>

</body>
</html>
css
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Arial, Helvetica, sans-serif;
}

body{
    background:#f5f5f5;
    color:#333;
}

header{
    background:#2c3e50;
    color:white;
    display:flex;
    justify-content:space-between;
    align-items:center;
    padding:20px 60px;
}

header nav a{
    color:white;
    text-decoration:none;
    margin-left:20px;
    font-size:18px;
}

header nav a:hover{
    color:#00d9ff;
}

.hero{
    display:flex;
    justify-content:center;
    align-items:center;
    padding:60px;
    gap:60px;
    flex-wrap:wrap;
}

.hero img{
    width:250px;
    height:250px;
    border-radius:50%;
    object-fit:cover;
    border:6px solid #2c3e50;
    box-shadow:0 5px 15px rgba(0,0,0,.3);
}

.hero-text h2{
    font-size:40px;
    margin-bottom:20px;
}

.hero-text p{
    font-size:20px;
    margin-bottom:20px;
}

.btn{
    display:inline-block;
    padding:12px 25px;
    background:#3498db;
    color:white;
    text-decoration:none;
    border-radius:5px;
}

.btn:hover{
    background:#2980b9;
}

section{
    padding:60px 80px;
}

section h2{
    text-align:center;
    margin-bottom:40px;
    color:#2c3e50;
    font-size:35px;
}

.skills{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(180px,1fr));
    gap:20px;
}

.card{
    background:white;
    padding:20px;
    text-align:center;
    border-radius:10px;
    font-weight:bold;
    box-shadow:0 5px 15px rgba(0,0,0,.1);
    transition:.3s;
}

.card:hover{
    transform:translateY(-8px);
    background:#3498db;
    color:white;
}

.project-box{
    background:white;
    margin-bottom:20px;
    padding:20px;
    border-radius:10px;
    box-shadow:0 5px 15px rgba(0,0,0,.1);
}

.project-box h3{
    color:#3498db;
    margin-bottom:10px;
}

#contact{
    text-align:center;
}

#contact p{
    margin:10px;
    font-size:18px;
}

footer{
    background:#2c3e50;
    color:white;
    text-align:center;
    padding:20px;
}

@media(max-width:768px){

header{
    flex-direction:column;
}

header nav{
    margin-top:15px;
}

.hero{
    flex-direction:column;
    text-align:center;
}

.hero-text h2{
    font-size:30px;
}

section{
    padding:40px 20px;
}

}
```

## OUTPUT
![alt text](<Screenshot 2026-07-27 105748.png>)


## RESULT
The program for creating Portfolio using HTML and CSS is executed successfully.
