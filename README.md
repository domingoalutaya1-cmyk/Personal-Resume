<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>My Portfolio</title>

<style>
    body {
        font-family: "Poppins", Arial, sans-serif;
        margin: 0;
        background: #fcd5df;
        color: #333;
    }

    .section-box {
        width: 85%;
        max-width: 900px;
        background: white;
        margin: 40px auto;
        padding: 30px;
        border-radius: 20px;
        box-shadow: 0 0 10px rgba(0,0,0,0.1);
        border: 3px solid #ffb6cd;
    }

    h2 {
        color: #ff3f86;
        font-size: 26px;
        margin-bottom: 10px;
        border-bottom: 2px solid #ffc4d7;
        display: inline-block;
        padding-bottom: 4px;
    }

    /* Avatar */
    .avatar-wrapper {
        display: flex;
        align-items: center;
        gap: 20px;
        margin-top: 20px;
    }

    .avatar {
    width: 150px;
    height: 150px;
    border-radius: 50%;
    border: 5px solid #ff80a4;
    object-fit: cover;
}


    .nickname {
        color: #ff5c8a;
        font-style: italic;
        margin-top: -5px;
    }

    /* Navigation Buttons */
    .nav-buttons {
        text-align: center;
        margin-top: 25px;
    }

    .nav-buttons button {
        padding: 10px 20px;
        border: 2px solid #ff7aa8;
        border-radius: 10px;
        background: #ffe5ee;
        color: #ff3f86;
        font-size: 15px;
        margin: 5px;
        cursor: pointer;
        transition: 0.2s;
    }

    .nav-buttons button:hover {
        background: #ffb6cf;
        color: white;
    }

    /* Skills Grid */
    .skill-grid {
        display: grid;
        grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
        gap: 15px;
        margin-top: 20px;
    }

    .skill-card {
        background: #ffeef4;
        padding: 15px;
        border-radius: 12px;
        border: 2px solid #ffc7d9;
    }

    .skill-card h3 {
        color: #ff3f86;
        margin-bottom: 10px;
        font-size: 18px;
    }

    .skill-card p, li {
        color: #444;
        font-size: 14px;
    }
</style>
</head>

<body>

<!-- ABOUT SECTION -->
<div class="section-box" id="about">
    <h2>About Me</h2>

    <div class="avatar-wrapper">
        <img src="https://i.ibb.co/LdG270sW/8d44e8b8-627c-430a-8e5f-0d69e54302c2.jpg
" class="avatar">
        <div>
            <h1 style="margin: 0; color:#333;">Domingo H. Alutaya Jr.</h1>
            <p class="nickname">(Dom / Domi)</p>
        </div>
    </div>

    <p style="margin-top: 20px;">
        I’m a 1st-year BSIT student who enjoys creating and learning new things.
        I like drawing, solving, and practicing basic web development.  
        My goal is to improve my skills and understand how tech works by doing hands-on projects.
    </p>

    <div class="nav-buttons">
        <button onclick="location.href='#skills'">Skills</button>
        <button onclick="location.href='#projects'">Projects</button>
        <button onclick="location.href='#education'">Education</button>
        <button onclick="location.href='#contact'">Contact</button>
    </div>
</div>

<!-- SKILLS SECTION -->
<div class="section-box" id="skills">
    <h2>Skills & Hobbies</h2>

    <div class="skill-grid">
        <div class="skill-card">
            <h3>Technical Skills</h3>
            <ul>
                <li>• Turbo C</li>
                <li>• HTML</li>
                <li>• Python</li>
                <li>• JavaScript</li>
            </ul>
        </div>

        <div class="skill-card">
            <h3>Tools & Platforms</h3>
            <ul>
        
                <li>• SCPK Editor</li>
                <li>• GitHub</li>
                <li>• OnlineGBDr</li>
            </ul>
        </div>

        <div class="skill-card">
            <h3>Soft Skills</h3>
            <ul>
                <li>• Fast Learner</li>
                <li>• Teamwork</li>
                <li>• Problem-Solving</li>
            </ul>
        </div>

        <div class="skill-card">
            <h3>Interests & Hobbies</h3>
            <ul>
                <li>• Drawing</li>
                <li>• Solving Code Problem</li>
                <li>• Watching Videos About Coding</li>
            </ul>
        </div>
    </div>
</div>

<!-- PROJECTS SECTION -->
<div class="section-box" id="projects">
    <h2>Projects</h2>
    <p>• Personal Portfolio Website (This Website)</p>
  	<p>• </p>
</div>

<!-- EDUCATION SECTION -->
<div class="section-box" id="education">
    <h2>Education</h2>
    <p>• EAST SYSTEM COLLEGES RIZAL (BSIT – 1st Year)</p>
  	<p>• PBTS Colleges Macamot (Senior High)</p>
  	<p>• Margarito A. Duavit National Highschool (Junior High)</p>
    <p>• Libis Elementary School (Elementary)</p>
</div>

<!-- CONTACT SECTION -->
<div class="section-box" id="contact">
    <h2>Contact</h2>
    <p>• Email: domingoalutaya1@gmail.com</p>
    <p>• Contact No: 09656231746</p>
  	<p>• Facebook: Domingo Alutaya</p>
</div>

</body>
</html>
