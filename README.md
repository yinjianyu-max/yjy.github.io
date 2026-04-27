<!DOCTYPE html>
<html lang="zh">
<head>
<meta charset="UTF-8">
<title>Portfolio</title>

<style>
body {
    margin: 0;
    background: #030303;
    color: white;
    font-family: 'Segoe UI', sans-serif;
    overflow-x: hidden;
}

/* 鼠标光 */
.cursor {
    width: 400px;
    height: 400px;
    position: fixed;
    background: radial-gradient(circle, rgba(255,255,255,0.12), transparent 60%);
    pointer-events: none;
    transform: translate(-50%, -50%);
}

/* 导航 */
nav {
    position: fixed;
    width: 100%;
    padding: 20px 50px;
    display: flex;
    justify-content: space-between;
    backdrop-filter: blur(10px);
    z-index: 10;
}

nav a {
    color: white;
    margin-left: 20px;
    text-decoration: none;
}

/* 首屏 */
.hero {
    height: 100vh;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    font-size: 70px;
    letter-spacing: 8px;
}

/* 副标题 */
.subtitle {
    font-size: 16px;
    opacity: 0.5;
    margin-top: 20px;
}

/* 分区 */
.section {
    padding: 120px 80px;
}

/* 标题动画 */
.title {
    font-size: 42px;
    margin-bottom: 50px;
    opacity: 0;
    transform: translateY(60px);
    transition: 1s;
}

.title.show {
    opacity: 1;
    transform: translateY(0);
}

/* 卡片 */
.grid {
    display: flex;
    gap: 30px;
    flex-wrap: wrap;
}

.card {
    width: 300px;
    height: 200px;
    background: #0f0f0f;
    border-radius: 20px;
    padding: 25px;
    position: relative;
    overflow: hidden;
    transition: 0.5s;
}

/* 光扫 */
.card::before {
    content: "";
    position: absolute;
    width: 200%;
    height: 200%;
    background: linear-gradient(120deg, transparent, rgba(255,255,255,0.25), transparent);
    transform: rotate(25deg);
    top: -120%;
    left: -120%;
    transition: 0.7s;
}

.card:hover::before {
    top: 120%;
    left: 120%;
}

.card:hover {
    transform: translateY(-12px) scale(1.05);
}

/* 视差 */
.parallax {
    transition: transform 0.1s;
}
</style>

</head>

<body>

<div class="cursor" id="cursor"></div>

<nav>
    <div>PORTFOLIO</div>
    <div>
        <a href="#about">About</a>
        <a href="#work">Work</a>
        <a href="#contact">Contact</a>
    </div>
</nav>

<div class="hero parallax">
    YOUR NAME
    <div class="subtitle">Creative / Thinker / Artist</div>
</div>

<div id="about" class="section">
    <div class="title">About</div>
    <p class="parallax">
        在这里写你的思想。可以写你对世界的理解、存在的意义，
        做成“有深度的人”，这比普通介绍强很多。
    </p>
</div>

<div id="work" class="section">
    <div class="title">Work</div>

    <div class="grid">
        <div class="card">作品 01</div>
        <div class="card">作品 02</div>
        <div class="card">作品 03</div>
    </div>
</div>

<div id="contact" class="section">
    <div class="title">Contact</div>
    <p>Email / IG / WeChat</p>
</div>

<script>

/* 鼠标光 */
const cursor = document.getElementById('cursor');
document.addEventListener('mousemove', e => {
    cursor.style.left = e.clientX + 'px';
    cursor.style.top = e.clientY + 'px';
});

/* 标题出现 */
const titles = document.querySelectorAll('.title');

window.addEventListener('scroll', () => {
    titles.forEach(el => {
        const rect = el.getBoundingClientRect();
        if (rect.top < window.innerHeight - 100) {
            el.classList.add('show');
        }
    });
});

/* 视差 */
const parallaxEls = document.querySelectorAll('.parallax');

window.addEventListener('scroll', () => {
    let scroll = window.scrollY;
    parallaxEls.forEach(el => {
        el.style.transform = `translateY(${scroll * -0.08}px)`;
    });
});

</script>

</body>
</html>
