<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Thiệp Mời Kỷ Yếu - 12A3</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@500;700&family=Roboto:wght@300;400;500&display=swap" rel="stylesheet">
  
  <style>
    /* ... (Giữ nguyên phần CSS cũ của bạn) ... */
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      font-family: 'Roboto', sans-serif;
      background: linear-gradient(135deg, #001f3f 0%, #0a192f 100%);
      min-height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      padding: 20px;
      overflow: hidden;
      position: relative;
      color: #e0e0e0;
    }

    .sparkles {
      position: fixed;
      inset: 0;
      pointer-events: none;
      z-index: -1;
      overflow: hidden;
    }

    .sparkle {
      position: absolute;
      width: 5px;
      height: 5px;
      background: #ffd700;
      border-radius: 50%;
      box-shadow: 
        0 0 8px #ffd700,
        0 0 16px #ffeb3b,
        0 0 24px rgba(255,215,0,0.6);
      opacity: 0;
      animation: sparkleFall linear infinite;
      transform-origin: center;
    }

    @keyframes sparkleFall {
      0% { transform: translateY(-20vh) scale(0.4) rotate(0deg); opacity: 0; }
      15% { opacity: 0.85; transform: translateY(0) scale(1.3) rotate(180deg); }
      40% { opacity: 1; transform: translateY(40vh) scale(1) rotate(360deg); }
      70% { opacity: 0.9; transform: translateY(70vh) scale(0.7) rotate(540deg); }
      100% { transform: translateY(120vh) scale(0.2) rotate(720deg); opacity: 0; }
    }

    .floating-items {
      position: fixed;
      inset: 0;
      pointer-events: none;
      z-index: -1;
    }

    .item {
      position: absolute;
      opacity: 0;
      animation: floatItem 22s linear infinite;
      will-change: transform, opacity;
      filter: drop-shadow(0 12px 24px rgba(0,0,0,0.4));
    }

    .pencil { width: 48px; height: 160px; background: linear-gradient(180deg, #001f3f 0%, #4169e1 100%); border-radius: 24px 24px 0 0; }
    .eraser { width: 72px; height: 48px; background: linear-gradient(135deg, #778899 0%, #a9a9a9 100%); border-radius: 12px; }
    .notebook { width: 110px; height: 150px; background: #0a192f; border: 7px solid #ffd700; border-radius: 8px; }

    @keyframes floatItem {
      0% { transform: translateY(110vh) rotate(0deg) translateX(0); opacity: 0; }
      50% { transform: translateY(-15vh) rotate(360deg) translateX(40px) scale(1.12); opacity: 0.95; }
      100% { transform: translateY(-125vh) rotate(720deg) translateX(-30px) scale(0.75); opacity: 0; }
    }

    .card {
      background: rgba(10, 25, 47, 0.45);
      backdrop-filter: blur(26px);
      border-radius: 36px;
      padding: 55px 40px;
      width: 100%;
      max-width: 540px;
      text-align: center;
      box-shadow: 0 25px 80px rgba(0,0,0,0.5), inset 0 0 0 1px rgba(255,215,0,0.3);
      border: 1px solid rgba(255,215,0,0.25);
      position: relative;
      z-index: 1;
      cursor: pointer;
      transition: all 0.7s cubic-bezier(0.23, 1, 0.32, 1);
    }

    .card:hover { transform: translateY(-12px) scale(1.015); box-shadow: 0 35px 100px rgba(0,0,0,0.6), inset 0 0 0 1px rgba(255,215,0,0.5); }

    h1 {
      font-family: 'Playfair Display', serif;
      font-size: 3.9rem;
      margin-bottom: 12px;
      color: #ffd700;
      letter-spacing: 3px;
      text-shadow: 0 4px 16px rgba(255,215,0,0.4);
    }

    .class-name {
      font-family: 'Playfair Display', serif;
      font-size: 3.4rem;
      color: #4169e1;
      margin: 8px 0 40px;
      font-weight: 700;
      letter-spacing: 1px;
    }

    .info {
      font-size: 1.55rem;
      line-height: 1.75;
      margin: 20px 0;
      font-weight: 400;
      color: #e0e0e0;
    }

    .highlight {
      color: #ffd700;
      font-weight: 600;
    }

    .tap-text {
      margin-top: 45px;
      font-size: 1.38rem;
      font-style: italic;
      color: #a9a9a9;
      opacity: 0.92;
    }

    .footer {
      margin-top: 55px;
      font-size: 1.42rem;
      font-style: italic;
      color: #e0e0e0;
      letter-spacing: 0.5px;
    }

    @media (max-width: 480px) {
      .card { padding: 45px 28px; }
      h1 { font-size: 3.3rem; }
      .class-name { font-size: 2.9rem; }
      .info { font-size: 1.4rem; }
    }
  </style>
</head>
<body>

<div class="sparkles" id="sparkles"></div>
<div class="floating-items" id="floatingItems"></div>

<div class="card" onclick="startMusic()">
  <h1>THIỆP MỜI</h1>
  <div class="class-name">LỄ KỶ YẾU 12A3</div>
  
  <div class="info">
    <strong>Cao Tấn Dũng</strong> trân trọng kính mời bạn
  </div>

  <div class="info">
    <span class="highlight">Ngày:</span> 18 tháng 1 năm 2026<br>
    <span class="highlight">Thời gian:</span> 9h30 – 10h00<br>
    <span class="highlight">Địa điểm:</span> Trường THPT Hương Khê
  </div>

  <div class="tap-text">
    Nhấn nhẹ để mở nhạc và xem kỷ vật tuổi học trò trôi nổi...
  </div>

  <div class="footer">
    Hãy ghi lại những khoảnh khắc thanh xuân ✏️📓✨
  </div>
</div>

<iframe id="hiddenPlayer" 
  width="1" height="1" 
  src="https://www.youtube.com/embed/bJvSlUTeGXc?enablejsapi=1&autoplay=0&controls=0&showinfo=0&rel=0&modestbranding=1&iv_load_policy=3&fs=0&mute=0"
  frameborder="0" 
  allow="autoplay; encrypted-media" 
  style="position:absolute; left:-9999px; opacity:0;">
</iframe>

<script>
// (Giữ nguyên phần Script của bạn)
function createSparkle() {
  const sparkle = document.createElement('div');
  sparkle.className = 'sparkle';
  sparkle.style.left = Math.random() * 100 + 'vw';
  const duration = Math.random() * 8 + 10;
  sparkle.style.animationDuration = duration + 's';
  sparkle.style.animationDelay = Math.random() * 8 + 's';
  sparkle.style.opacity = Math.random() * 0.5 + 0.5;
  sparkle.style.width = (Math.random() * 3 + 3) + 'px';
  sparkle.style.height = sparkle.style.width;
  document.getElementById('sparkles').appendChild(sparkle);
  setTimeout(() => sparkle.remove(), (duration + 5) * 1000);
}
setInterval(createSparkle, 200);

function createFloatingItem() {
  const types = ['pencil', 'eraser', 'notebook'];
  const type = types[Math.floor(Math.random() * types.length)];
  const item = document.createElement('div');
  item.className = `item ${type}`;
  item.style.left = Math.random() * 85 + 7.5 + '%';
  item.style.transform = `scale(${Math.random() * 0.4 + 0.7})`;
  const duration = Math.random() * 10 + 18;
  item.style.animationDuration = duration + 's';
  item.style.animationDelay = Math.random() * 15 + 's';
  document.getElementById('floatingItems').appendChild(item);
  setTimeout(() => item.remove(), (duration + 5) * 1000);
}
setInterval(createFloatingItem, 2200);

function startMusic() {
  const player = document.getElementById('hiddenPlayer');
  player.src = player.src.replace("autoplay=0", "autoplay=1");
  document.querySelector('.tap-text').style.opacity = '0';
  setTimeout(() => document.querySelector('.tap-text').style.display = 'none', 800);
  document.querySelector('.card').style.boxShadow = '0 40px 110px rgba(65,105,225,0.4), inset 0 0 0 1px rgba(255,215,0,0.6)';
  setTimeout(() => {
    document.querySelector('.card').style.boxShadow = '0 25px 80px rgba(0,0,0,0.5), inset 0 0 0 1px rgba(255,215,0,0.3)';
  }, 3200);
}
</script>

</body>
</html>
