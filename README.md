
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>For Jelisha 💖</title>
<meta name="viewport" content="width=device-width,initial-scale=1">
<style>
  :root { --accent: #ff4d6d; --bg1: #ff9a9e; --bg2: #fad0c4; }

  html,body {
    height: 100%;
    margin: 0;
  }

  body {
    background: linear-gradient(135deg, var(--bg1), var(--bg2));
    display: flex;
    justify-content: center;
    align-items: center;
    font-family: 'Segoe UI', sans-serif;
    overflow: hidden;
  }

  /* Centering wrapper so absolute #no can be placed relative to viewport */
  .wrapper {
    position: relative;
    z-index: 3;
    display: flex;
    align-items: center;
    justify-content: center;
    width: min(900px, 95vw);
  }

  .card {
    background: white;
    padding: 30px 40px;
    border-radius: 20px;
    text-align: center;
    box-shadow: 0 15px 40px rgba(0,0,0,0.18);
    animation: pop 0.8s ease;
    z-index: 4;
    min-width: 300px;
  }

  @keyframes pop {
    0% { transform: scale(0.7); opacity: 0; }
    100% { transform: scale(1); opacity: 1; }
  }

  h1 { color: var(--accent); margin-bottom: 8px; font-size: 28px; }
  h2 { margin-top: 6px; color: #333; font-size: 20px; }
  p { color: #555; margin-bottom: 18px; font-size: 18px; }

  .actions { display:flex; gap:12px; justify-content:center; flex-wrap:wrap; }

  button {
    padding: 12px 25px;
    border-radius: 30px;
    border: none;
    font-size: 16px;
    cursor: pointer;
    margin: 10px;
  }

  #yes { background: var(--accent); color: white; z-index: 5; }
  #no {
    background: #ddd;
    position: absolute;
    z-index: 5;
    /* Initial position is to the right of the center card */
    left: calc(50% + 220px);
    top: 50%;
    transform: translateY(-50%);
    transition: left 0.12s ease, top 0.12s ease;
  }

  .hearts {
    position: fixed;
    inset: 0;
    pointer-events: none; /* don't block clicks */
    overflow: hidden;
    z-index: 2;
  }

  .hearts span {
    position: absolute;
    color: var(--accent);
    font-size: 20px;
    will-change: transform, opacity;
    animation: float linear forwards;
    text-shadow: 0 2px 6px rgba(0,0,0,0.2);
  }

  @keyframes float {
    0% { transform: translateY(0) translateX(0) scale(1); opacity: 1; }
    100% { transform: translateY(-100vh) translateX(30px) scale(1.2); opacity: 0; }
  }

  /* Background iframe/video behind everything */
  #video-bg {
    position: fixed;
    inset: 0;
    width: 100%;
    height: 100%;
    z-index: 1;
    opacity: 0.18;
    pointer-events: none;
  }

  /* Responsive tweaks */
  @media (max-width:520px) {
    h1 { font-size: 22px; }
    h2 { font-size: 18px; }
    .card { padding: 20px; border-radius: 16px; }
    #no { left: calc(50% + 140px); }
  }
</style>
</head>
<body>

<div class="wrapper" role="main" aria-label="Valentine card">
  <div class="card" id="card">
    <h1>Hey Jelisha 💕</h1>
    <p>Every moment with you feels like magic,<br>
    and my heart smiles just thinking of you 💗</p>
    <h2>Will you be my Valentine? 💌</h2>

    <div class="actions">
      <button id="yes" aria-label="Yes, I will">Yes 💖</button>
    </div>
  </div>

  <button id="no" aria-label="No, she says no">No 😅</button>
</div>

<div class="hearts" aria-hidden="true"></div>

<!-- YouTube video for music (muted recommended on mobile by default) -->
<iframe id="video-bg"
  src="https://www.youtube.com/embed/LUgpPmj6nR8?autoplay=1&loop=1&playlist=LUgpPmj6nR8&controls=0&mute=1&modestbranding=1"
  frameborder="0"
  allow="autoplay; encrypted-media"
  allowfullscreen
  title="Background music">
</iframe>

<script>
  const noBtn = document.getElementById("no");
  const yesBtn = document.getElementById("yes");
  const hearts = document.querySelector(".hearts");
  const wrapper = document.querySelector('.wrapper');

  // Keep "No" button inside viewport and move it randomly on hover
  function moveNoButton() {
    const padding = 60;
    const vw = Math.max(document.documentElement.clientWidth || 0, window.innerWidth || 0);
    const vh = Math.max(document.documentElement.clientHeight || 0, window.innerHeight || 0);

    const maxX = vw - padding;
    const maxY = vh - padding;

    const x = Math.max(padding/2, Math.random() * maxX);
    const y = Math.max(padding/2, Math.random() * maxY);

    noBtn.style.left = x + "px";
    noBtn.style.top = y + "px";
  }

  noBtn.addEventListener("mouseover", moveNoButton);
  noBtn.addEventListener("focus", moveNoButton); // keyboard accessibility prank

  // Show special message when "Yes" clicked
  yesBtn.addEventListener("click", () => {
    document.body.innerHTML = `
      <div style="text-align:center; margin-top:32vh; font-family:'Segoe UI',sans-serif;">
        <h1>Yes! 💘</h1>
        <p>Jelisha, you just made my heart so happy 💖<br>
        Happy Valentine’s Day 🥰</p>
        <h3>— With all my love 💞</h3>
      </div>
    `;
  });

  // Floating hearts animation
  setInterval(() => {
    const heart = document.createElement("span");
    heart.textContent = "💖";
    const size = 14 + Math.random() * 16;
    heart.style.fontSize = size + "px";
    heart.style.left = Math.random() * 100 + "vw";
    heart.style.bottom = "-30px";
    heart.style.animationDuration = (5 + Math.random() * 4) + "s";
    hearts.appendChild(heart);
    setTimeout(() => heart.remove(), 9000);
  }, 300);

  // Ensure initial "no" button is visible on load
  window.addEventListener('load', moveNoButton);
  window.addEventListener('resize', () => { /* keep it reasonable on resize */ });
</script>

</body>
</html>
