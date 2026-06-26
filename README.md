<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ChessMaster | Learn Chess from Beginner to Advanced</title>

    <link rel="stylesheet" href="css/style.css">
    <link rel="stylesheet" href="css/themes.css">

    <link
        href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap"
        rel="stylesheet">

    <link
        rel="stylesheet"
        href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.6.0/css/all.min.css">
</head>

<body>

<header>

<nav class="navbar">

<div class="logo">
<i class="fas fa-chess-knight"></i>
<span>ChessMaster</span>
</div>

<ul class="nav-links">

<li><a href="index.html">Home</a></li>

<li><a href="play.html">Play</a></li>

<li><a href="lessons.html">Lessons</a></li>

<li><a href="puzzles.html">Puzzles</a></li>

<li><a href="quiz.html">Quiz</a></li>

<li><a href="openings.html">Openings</a></li>

<li><a href="endgames.html">Endgames</a></li>

<li><a href="tactics.html">Tactics</a></li>

<li><a href="dashboard.html">Dashboard</a></li>

<li><a href="profile.html">Profile</a></li>

</ul>

<div class="nav-buttons">

<button id="themeToggle">
<i class="fas fa-moon"></i>
</button>

<button class="menu-btn">
<i class="fas fa-bars"></i>
</button>

</div>

</nav>

</header>

<main>

<section class="hero">

<div class="hero-content">

<h1>Master Chess Faster</h1>

<p>

Learn chess through interactive lessons, puzzles,
practice games, quizzes, opening guides, tactics,
endgames, and AI-powered analysis.

</p>

<div class="hero-buttons">

<a href="lessons.html" class="btn primary">
Start Learning
</a>

<a href="play.html" class="btn secondary">
Play Chess
</a>

</div>

</div>

<div class="hero-image">

<img
src="assets/images/chess-hero.png"
alt="Chess Illustration">

</div>

</section>

<section class="features">

<h2>Everything You Need to Improve</h2>

<div class="feature-grid">

<div class="card">

<i class="fas fa-book"></i>

<h3>Lessons</h3>

<p>

Step-by-step beginner lessons with
interactive boards.

</p>

</div>

<div class="card">

<i class="fas fa-puzzle-piece"></i>

<h3>Puzzles</h3>

<p>

Hundreds of tactical puzzles to sharpen
your calculation.

</p>

</div>

<div class="card">

<i class="fas fa-chess-board"></i>

<h3>Play</h3>

<p>

Practice with a legal chessboard powered
by chess.js.

</p>

</div>

<div class="card">

<i class="fas fa-brain"></i>

<h3>AI Coach</h3>

<p>

Analyze your games using Stockfish.

</p>

</div>

<div class="card">

<i class="fas fa-chart-line"></i>

<h3>Dashboard</h3>

<p>

Track lessons completed,
quiz scores,
and puzzle ratings.

</p>

</div>

<div class="card">

<i class="fas fa-award"></i>

<h3>Achievements</h3>

<p>

Unlock badges as your
chess improves.

</p>

</div>

</div>

</section>

<section class="roadmap">

<h2>Your Learning Journey</h2>

<div class="timeline">

<div class="step">

<h3>1</h3>

<p>Learn the pieces</p>

</div>

<div class="step">

<h3>2</h3>

<p>Master basic tactics</p>

</div>

<div class="step">

<h3>3</h3>

<p>Study openings</p>

</div>

<div class="step">

<h3>4</h3>

<p>Practice endgames</p>

</div>

<div class="step">

<h3>5</h3>

<p>Play and analyze games</p>

</div>

</div>

</section>

<section class="cta">

<h2>Become a Better Chess Player Today</h2>

<p>

Thousands of puzzles,
interactive lessons,
and AI analysis await.

</p>

<a href="lessons.html" class="btn primary">

Start Free

</a>

</section>

</main>

<footer>

<div class="footer-content">

<div>

<h3>ChessMaster</h3>

<p>

Helping beginners become stronger players.

</p>

</div>

<div>

<h4>Quick Links</h4>

<ul>

<li><a href="lessons.html">Lessons</a></li>

<li><a href="puzzles.html">Puzzles</a></li>

<li><a href="play.html">Play</a></li>

<li><a href="dashboard.html">Dashboard</a></li>

</ul>

</div>

<div>

<h4>Follow</h4>

<div class="social">

<a href="#"><i class="fab fa-facebook"></i></a>

<a href="#"><i class="fab fa-youtube"></i></a>

<a href="#"><i class="fab fa-github"></i></a>

</div>

</div>

</div>

<div class="copyright">

© 2026 ChessMaster. All Rights Reserved.

</div>

</footer>

<script src="js/theme.js"></script>

<script src="js/app.js"></script>

</body>
</html>
/* =========================
   ChessMaster Main Styles
========================= */

*{
    margin:0;
    padding:0;
    box-sizing:border-box;
}

html{
    scroll-behavior:smooth;
}

body{
    font-family:'Poppins',sans-serif;
    background:var(--bg);
    color:var(--text);
    transition:.3s;
    line-height:1.6;
}

/* =========================
   Navbar
========================= */

.navbar{
    display:flex;
    justify-content:space-between;
    align-items:center;

    padding:18px 8%;

    background:var(--card);

    box-shadow:0 2px 8px rgba(0,0,0,.1);

    position:sticky;
    top:0;
    z-index:1000;
}

.logo{
    display:flex;
    align-items:center;
    gap:10px;

    font-size:28px;
    font-weight:700;

    color:var(--primary);
}

.nav-links{
    display:flex;
    gap:25px;

    list-style:none;
}

.nav-links a{

    text-decoration:none;

    color:var(--text);

    font-weight:500;

    transition:.3s;

}

.nav-links a:hover{

    color:var(--primary);

}

.nav-buttons{

display:flex;

gap:15px;

}

.nav-buttons button{

background:none;

border:none;

font-size:22px;

cursor:pointer;

color:var(--text);

}

.menu-btn{

display:none;

}

/* =========================
Hero
========================= */

.hero{

display:grid;

grid-template-columns:1fr 1fr;

align-items:center;

padding:80px 8%;

gap:60px;

}

.hero h1{

font-size:56px;

margin-bottom:20px;

}

.hero p{

font-size:18px;

margin-bottom:30px;

}

.hero-image img{

width:100%;

max-width:500px;

display:block;

margin:auto;

}

.hero-buttons{

display:flex;

gap:20px;

}

/* ===================== */

.btn{

display:inline-block;

padding:14px 30px;

border-radius:10px;

text-decoration:none;

font-weight:600;

transition:.3s;

}

.primary{

background:var(--primary);

color:white;

}

.primary:hover{

transform:translateY(-3px);

}

.secondary{

background:transparent;

border:2px solid var(--primary);

color:var(--primary);

}

.secondary:hover{

background:var(--primary);

color:white;

}

/* ========================= */

.features{

padding:70px 8%;

text-align:center;

}

.feature-grid{

margin-top:40px;

display:grid;

grid-template-columns:repeat(auto-fit,minmax(250px,1fr));

gap:30px;

}

.card{

padding:30px;

background:var(--card);

border-radius:16px;

box-shadow:0 8px 20px rgba(0,0,0,.08);

transition:.3s;

}

.card:hover{

transform:translateY(-8px);

}

.card i{

font-size:40px;

color:var(--primary);

margin-bottom:20px;

}

/* ========================= */

.roadmap{

padding:70px 8%;

text-align:center;

}

.timeline{

display:flex;

justify-content:space-between;

flex-wrap:wrap;

gap:20px;

margin-top:40px;

}

.step{

flex:1;

min-width:150px;

background:var(--card);

padding:20px;

border-radius:12px;

}

/* ========================= */

.cta{

padding:80px 8%;

text-align:center;

}

.cta h2{

font-size:42px;

margin-bottom:20px;

}

/* ========================= */

footer{

background:var(--card);

padding:60px 8% 20px;

margin-top:60px;

}

.footer-content{

display:grid;

grid-template-columns:repeat(auto-fit,minmax(250px,1fr));

gap:30px;

}

.footer-content ul{

list-style:none;

margin-top:10px;

}

.footer-content a{

text-decoration:none;

color:var(--text);

}

.social{

display:flex;

gap:15px;

margin-top:10px;

}

.social i{

font-size:24px;

}

.copyright{

text-align:center;

margin-top:30px;

opacity:.7;

}

/* =========================
Responsive
========================= */

@media(max-width:900px){

.hero{

grid-template-columns:1fr;

text-align:center;

}

.hero-buttons{

justify-content:center;

}

.nav-links{

display:none;

position:absolute;

top:80px;

left:0;

width:100%;

background:var(--card);

flex-direction:column;

padding:20px;

}

.nav-links.active{

display:flex;

}

.menu-btn{

display:block;

}

}
:root{

--primary:#2ecc71;

--bg:#f8f9fb;

--text:#222;

--card:#ffffff;

}

body.dark{

--bg:#121212;

--text:#eeeeee;

--card:#1f1f1f;

}

body{

background:var(--bg);

color:var(--text);

transition:.3s;

}
const menuButton = document.querySelector(".menu-btn");
const navLinks = document.querySelector(".nav-links");

menuButton.addEventListener("click", () => {
    navLinks.classList.toggle("active");
});

document.querySelectorAll(".nav-links a").forEach(link => {

    link.addEventListener("click", () => {

        navLinks.classList.remove("active");

    });

});
const themeButton = document.getElementById("themeToggle");

// Load saved theme
const savedTheme = localStorage.getItem("theme");

if (savedTheme === "dark") {
    document.body.classList.add("dark");
    themeButton.innerHTML = '<i class="fas fa-sun"></i>';
}

// Toggle theme
themeButton.addEventListener("click", () => {

    document.body.classList.toggle("dark");

    if (document.body.classList.contains("dark")) {

        localStorage.setItem("theme", "dark");

        themeButton.innerHTML = '<i class="fas fa-sun"></i>';

    } else {

        localStorage.setItem("theme", "light");

        themeButton.innerHTML = '<i class="fas fa-moon"></i>';

    }

});
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Play Chess | ChessMaster</title>

    <link rel="stylesheet" href="css/style.css">
    <link rel="stylesheet" href="css/themes.css">
    <link rel="stylesheet" href="css/board.css">

    <link
        href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap"
        rel="stylesheet">

    <link
        rel="stylesheet"
        href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.6.0/css/all.min.css">

    <!-- cm-chessboard styles -->
    <link rel="stylesheet"
        href="https://cdn.jsdelivr.net/npm/cm-chessboard@8/assets/chessboard.css">
</head>

<body>

<header>
    <nav class="navbar">
        <div class="logo">
            <i class="fas fa-chess-knight"></i>
            <span>ChessMaster</span>
        </div>

        <ul class="nav-links">
            <li><a href="index.html">Home</a></li>
            <li><a href="play.html">Play</a></li>
            <li><a href="lessons.html">Lessons</a></li>
            <li><a href="puzzles.html">Puzzles</a></li>
            <li><a href="quiz.html">Quiz</a></li>
        </ul>

        <div class="nav-buttons">
            <button id="themeToggle">
                <i class="fas fa-moon"></i>
            </button>

            <button class="menu-btn">
                <i class="fas fa-bars"></i>
            </button>
        </div>
    </nav>
</header>

<main class="play-container">

    <!-- LEFT: Chess Board -->
    <section class="board-section">

        <div id="board"></div>

        <div class="board-controls">

            <button id="undoBtn" class="btn secondary">
                Undo
            </button>

            <button id="restartBtn" class="btn primary">
                Restart
            </button>

            <button id="flipBtn" class="btn secondary">
                Flip Board
            </button>

        </div>

    </section>

    <!-- RIGHT: Game Panel -->
    <aside class="game-panel">

        <h2>Game Status</h2>

        <div id="status">Ready to play</div>

        <h3>Move History</h3>

        <ol id="moveList"></ol>

    </aside>

</main>

<!-- Libraries -->
<script src="https://cdn.jsdelivr.net/npm/chess.js@1.0.0-beta.8/dist/chess.min.js"></script>

<script type="module"
    src="https://cdn.jsdelivr.net/npm/cm-chessboard@8/src/Chessboard.js"></script>

<!-- Your scripts -->
<script src="js/theme.js"></script>
<script src="js/app.js"></script>
<script src="js/board.js"></script>

</body>
</html>
/* =========================
   ChessMaster Play Page
   Board Layout Styles
========================= */

.play-container{
    display:grid;
    grid-template-columns:2fr 1fr;
    gap:30px;

    padding:30px 8%;
    align-items:start;
}

/* =========================
   Chess Board Section
========================= */

.board-section{
    display:flex;
    flex-direction:column;
    align-items:center;
    gap:20px;
}

#board{
    width:min(600px, 90vw);
    aspect-ratio:1/1;

    box-shadow:0 10px 30px rgba(0,0,0,.2);
    border-radius:12px;
    overflow:hidden;
}

/* =========================
   Board Controls
========================= */

.board-controls{
    display:flex;
    gap:15px;
    flex-wrap:wrap;
    justify-content:center;
}

.board-controls .btn{
    padding:12px 20px;
    border-radius:10px;
    border:none;
    cursor:pointer;
    font-weight:600;
    transition:.3s;
}

/* =========================
   Game Panel (Right Side)
========================= */

.game-panel{
    background:var(--card);
    padding:20px;
    border-radius:14px;
    box-shadow:0 8px 20px rgba(0,0,0,.08);

    display:flex;
    flex-direction:column;
    gap:15px;

    min-height:500px;
}

.game-panel h2,
.game-panel h3{
    margin-bottom:5px;
}

#status{
    padding:10px;
    background:rgba(0,0,0,.05);
    border-radius:8px;
    font-weight:500;
}

/* =========================
   Move History
========================= */

#moveList{
    list-style:none;
    padding-left:0;

    max-height:300px;
    overflow-y:auto;

    display:flex;
    flex-direction:column;
    gap:6px;
}

#moveList li{
    padding:6px 10px;
    background:rgba(0,0,0,.05);
    border-radius:6px;

    font-size:14px;
}

/* =========================
   Buttons reuse
========================= */

.btn{
    display:inline-block;
    text-decoration:none;
    font-weight:600;
}

.primary{
    background:var(--primary);
    color:white;
}

.secondary{
    border:2px solid var(--primary);
    color:var(--primary);
    background:transparent;
}

.primary:hover,
.secondary:hover{
    transform:translateY(-2px);
}

/* =========================
   Responsive Design
========================= */

@media(max-width:900px){

.play-container{
    grid-template-columns:1fr;
}

.game-panel{
    order:2;
}

.board-section{
    order:1;
}

#board{
    width:95vw;
}

}

/* =========================
   Mobile Small Devices
========================= */

@media(max-width:500px){

.board-controls{
    flex-direction:column;
    width:100%;
}

.board-controls .btn{
    width:100%;
}

}
