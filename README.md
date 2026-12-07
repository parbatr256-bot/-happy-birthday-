E3# -happy-birthday-
happy birthday to you my love

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Happy 18th Birthday Helper!</title>
  <!-- Google Fonts -->
  <link href="https://fonts.googleapis.com/css2?family=Caveat:wght@600;700&family=Playfair+Display:ital,wght@0,600;1,600&family=Poppins:wght@400;600;800&display=swap" rel="stylesheet">
  <!-- Three.js for 3D Galaxy -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/three@0.128.0/examples/js/controls/OrbitControls.js"></script>
  <!-- Canvas Confetti -->
  <script src="https://cdn.jsdelivr.net/npm/canvas-confetti@1.6.0/dist/confetti.browser.min.js"></script>

  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    html { scroll-behavior: smooth; }
    body {
      font-family: 'Poppins', sans-serif;
      background-color: #0b0e17;
      color: #ffffff;
      overflow-x: hidden;
    }

    /* Next Section Button */
    .next-btn {
      position: absolute;
      bottom: 25px;
      right: 30px;
      background: rgba(255, 255, 255, 0.15);
      backdrop-filter: blur(8px);
      border: 1px solid rgba(255,255,255,0.3);
      color: #fff;
      padding: 10px 20px;
      border-radius: 30px;
      cursor: pointer;
      font-size: 14px;
      font-weight: 600;
      z-index: 50;
      transition: 0.3s;
      text-decoration: none;
    }
    .next-btn:hover { background: #ff9f1c; color: #000; transform: scale(1.05); }

    section {
      position: relative;
      width: 100vw;
      min-height: 100vh;
      overflow: hidden;
    }

    /* ================= SECTION 1: COUNTDOWN & BALLOONS ================= */
    #sec-countdown {
      background: radial-gradient(circle at center, #141b2d 0%, #070a12 100%);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      user-select: none;
    }
    .age-wrapper {
      position: relative;
      cursor: pointer;
      text-align: center;
      z-index: 10;
    }
    #age-number {
      font-size: clamp(120px, 25vw, 260px);
      font-weight: 800;
      color: #d8dee9;
      line-height: 1;
      transition: transform 0.3s ease, text-shadow 0.3s ease;
    }
    #age-number.fire-glow {
      color: #ff9e00;
      text-shadow: 0 0 20px #ff5400, 0 0 40px #ff0000, 0 -15px 60px #ffbd00;
      animation: shake 0.4s infinite;
    }
    @keyframes shake {
      0%, 100% { transform: translate(0, 0) scale(1.05); }
      25% { transform: translate(-3px, 2px) scale(1.06); }
      50% { transform: translate(3px, -2px) scale(1.05); }
      75% { transform: translate(-2px, -2px) scale(1.06); }
    }
    .tap-hint {
      margin-top: 15px;
      font-size: 14px;
      letter-spacing: 3px;
      text-transform: uppercase;
      color: #8892b0;
      animation: pulse 1.5s infinite;
    }
    @keyframes pulse { 0%, 100% { opacity: 0.4; } 50% { opacity: 1; } }

    /* Happy Birthday Floating Text */
    #bday-banner {
      position: absolute;
      top: 52%;
      left: 50%;
      transform: translate(-50%, -50%);
      display: none;
      flex-wrap: wrap;
      justify-content: center;
      gap: 6px;
      z-index: 20;
      width: 90%;
    }
    .bday-letter {
      font-size: clamp(32px, 6vw, 72px);
      font-weight: 800;
      color: #ffffff;
      text-shadow: 0 6px 20px rgba(0,0,0,0.6);
      display: inline-block;
      animation: floatLetter 2s ease-in-out infinite alternate;
    }
    @keyframes floatLetter {
      0% { transform: translateY(0px) rotate(-3deg); }
      100% { transform: translateY(-18px) rotate(3deg); }
    }

    /* Balloons */
    .balloon {
      position: absolute;
      bottom: -120px;
      width: 65px;
      height: 80px;
      border-radius: 50% 50% 50% 50% / 45% 45% 55% 55%;
      z-index: 15;
      animation: riseUp 6s ease-in forwards;
      box-shadow: inset -8px -8px 15px rgba(0,0,0,0.2);
    }
    .balloon::after {
      content: '';
      position: absolute;
      bottom: -40px;
      left: 50%;
      width: 1.5px;
      height: 40px;
      background: rgba(255,255,255,0.5);
    }
    @keyframes riseUp {
      0% { transform: translateY(0) rotate(0deg); opacity: 1; }
      100% { transform: translateY(-125vh) rotate(15deg); opacity: 0.9; }
    }

    /* ================= SECTION 2: CURVED PHOTO RIBBON ================= */
    #sec-ribbon {
      background: #f5f2eb;
      color: #1e1e1e;
      display: flex;
      align-items: center;
      padding: 40px 6%;
    }
    .ribbon-text {
      width: 38%;
      z-index: 10;
    }
    .ribbon-text h1 {
      font-size: clamp(42px, 5.5vw, 76px);
      line-height: 1.05;
      font-weight: 800;
      color: #1f2421;
    }
    .ribbon-text h1 span {
      color: #f4a200;
      display: block;
    }
    .ribbon-text p {
      margin-top: 20px;
      font-size: 16px;
      color: #555;
      max-width: 340px;
      line-height: 1.6;
    }
    #ribbon-canvas-area {
      position: absolute;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      pointer-events: none;
    }
    .ribbon-card {
      position: absolute;
      width: 95px;
      height: 120px;
      background: #fff;
      padding: 6px;
      box-shadow: 0 8px 20px rgba(0,0,0,0.15);
      border-radius: 4px;
      pointer-events: auto;
      cursor: pointer;
      transition: transform 0.3s ease, filter 0.3s ease, z-index 0s;
      filter: grayscale(100%);
    }
    .ribbon-card img {
      width: 100%;
      height: 100%;
      object-fit: cover;
    }
    .ribbon-card:hover {
      filter: grayscale(0%);
      transform: scale(1.35) !important;
      z-index: 100 !important;
    }

    /* ================= SECTION 3: DRAGGABLE POLAROID BOARD ================= */
    #sec-polaroid {
      background: #e3dcd2;
      background-image: radial-gradient(#c9bfb3 1px, transparent 1px);
      background-size: 24px 24px;
      color: #222;
    }
    .board-hint {
      position: absolute;
      top: 20px;
      left: 50%;
      transform: translateX(-50%);
      background: rgba(255,255,255,0.8);
      padding: 6px 18px;
      border-radius: 20px;
      font-size: 13px;
      color: #444;
      font-weight: 600;
      z-index: 5;
    }
    .polaroid {
      position: absolute;
      width: 190px;
      background: #fff;
      padding: 10px;
      box-shadow: 0 12px 28px rgba(0,0,0,0.18);
      border-radius: 4px;
      cursor: grab;
      user-select: none;
      transition: box-shadow 0.2s;
    }
    .polaroid:active {
      cursor: grabbing;
      box-shadow: 0 20px 40px rgba(0,0,0,0.3);
      z-index: 999 !important;
    }
    .polaroid img {
      width: 100%;
      height: 205px;
      object-fit: cover;
      display: block;
      border-radius: 2px;
      pointer-events: none;
    }
    .heart-pin {
      position: absolute;
      top: -12px;
      right: -8px;
      font-size: 24px;
      filter: drop-shadow(0 3px 4px rgba(0,0,0,0.25));
      pointer-events: none;
    }

    /* ================= SECTION 4: SKETCHBOOK FLIPBOOK ================= */
    #sec-book {
      background: #0d1321;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
    }
    .book-instruction {
      color: #a8b2d1;
      margin-bottom: 20px;
      font-size: 14px;
      letter-spacing: 1px;
    }
    .book-container {
      width: 340px;
      height: 460px;
      position: relative;
      perspective: 1500px;
      cursor: pointer;
    }
    .book-page {
      width: 100%;
      height: 100%;
      position: absolute;
      top: 0;
      left: 0;
      background: #fdfbf7;
      border-radius: 6px 16px 16px 6px;
      box-shadow: 0 15px 35px rgba(0,0,0,0.5);
      transform-origin: left center;
      transition: transform 0.8s cubic-bezier(0.645, 0.045, 0.355, 1);
      padding: 25px;
      color: #222;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      backface-visibility: hidden;
      border-left: 12px solid #2b2d42;
    }
    .book-page.flipped {
      transform: rotateY(-165deg);
      pointer-events: none;
    }
    /* Cover Page */
    .cover-page {
      background: linear-gradient(135deg, #f3e9dc 0%, #d8c3a5 100%);
      align-items: center;
      justify-content: center;
      text-align: center;
      border-left: 14px solid #1d1e2c;
    }
    .cover-title {
      font-family: 'Playfair Display', serif;
      font-size: 38px;
      font-weight: 700;
      background: #fff;
      padding: 10px 22px;
      border: 2px dashed #333;
      transform: rotate(-3deg);
      box-shadow: 4px 4px 0 #333;
    }
    .scrap-photo {
      width: 150px;
      height: 150px;
      object-fit: cover;
      border: 6px solid #fff;
      box-shadow: 0 6px 15px rgba(0,0,0,0.2);
      transform: rotate(3deg);
      margin: 10px auto;
    }
    .scrap-quote {
      font-family: 'Caveat', cursive;
      font-size: 25px;
      line-height: 1.3;
      color: #3a3a3a;
      text-align: center;
      background: rgba(255, 235, 153, 0.45);
      padding: 12px;
      border-radius: 8px;
    }
    .sticker-row {
      display: flex;
      justify-content: space-around;
      font-size: 32px;
    }

    /* ================= SECTION 5: 3D GALAXY WORLD ================= */
    #sec-galaxy {
      background: #03050a;
    }
    #galaxy-canvas {
      width: 100%;
      height: 100%;
      display: block;
    }
    .galaxy-overlay {
      position: absolute;
      top: 25px;
      left: 30px;
      pointer-events: none;
      z-index: 10;
    }
    .galaxy-overlay h2 {
      font-size: 28px;
      color: #fff;
      text-shadow: 0 0 15px rgba(255,255,255,0.6);
    }
    .galaxy-overlay p {
      font-size: 13px;
      color: #94a3b8;
    }
  </style>
</head>
<body>

  <!-- 1. COUNTDOWN & BALLOONS -->
  <section id="sec-countdown">
    <div class="age-wrapper" id="age-trigger">
      <div id="age-number">17</div>
      <div class="tap-hint" id="tap-hint">Tap on 17 to celebrate ✨</div>
    </div>
    <div id="bday-banner"></div>
    <a href="#sec-ribbon" class="next-btn" style="background:#f4a200; color:#000;">Next Surprise ↓</a>
  </section>

  <!-- 2. CURVED PHOTO RIBBON -->
  <section id="sec-ribbon">
    <div class="ribbon-text">
      <h1>Happy<br>Birthday<span>Helper</span></h1>
      <p>May this year bring you closer to everything you're chasing. Keep shining always! ✨</p>
    </div>
    <div id="ribbon-canvas-area"></div>
    <a href="#sec-polaroid" class="next-btn" style="background:#1f2421;">Memory Board ↓</a>
  </section>

  <!-- 3. DRAGGABLE POLAROID BOARD -->
  <section id="sec-polaroid">
    <div class="board-hint">✨ Drag & move the photos anywhere on the board!</div>
    <div id="polaroid-container"></div>
    <a href="#sec-book" class="next-btn" style="background:#2b2d42;">Open Sketchbook ↓</a>
  </section>

  <!-- 4. SKETCHBOOK FLIPBOOK -->
  <section id="sec-book">
    <div class="book-instruction">📖 Tap on the book to flip pages</div>
    <div class="book-container" id="flipbook">
      <!-- Page 5 (Back Cover) -->
      <div class="book-page cover-page" style="z-index: 1;">
        <div style="font-size: 45px;">🌙✨</div>
        <div class="cover-title" style="font-size:26px;">Forever & Always</div>
        <p style="font-family:'Caveat',cursive; font-size:24px; margin-top:15px;">Happy 18th Birthday, Helper! ❤️</p>
        <button onclick="resetBook(event)" style="margin-top:20px; padding:8px 16px; border:none; border-radius:20px; background:#2b2d42; color:#fff; cursor:pointer;">Read Again ↺</button>
      </div>
      <!-- Page 4 -->
      <div class="book-page" style="z-index: 2;">
        <div class="sticker-row"><span>🌸</span><span>🐱</span><span>🎀</span></div>
        <img src="photo4.jpg" class="scrap-photo" alt="Memory">
        <div class="scrap-quote">"To the girl who makes every ordinary moment feel like magic. Happy 18th!"</div>
        <div style="text-align:right; font-size:12px; color:#888;">Page 03</div>
      </div>
      <!-- Page 3 -->
      <div class="book-page" style="z-index: 3;">
        <div class="sticker-row"><span>⭐</span><span>📸</span><span>🦋</span></div>
        <img src="photo3.jpg" class="scrap-photo" style="transform: rotate(-4deg);" alt="Memory">
        <div class="scrap-quote">"Stay as sweet, crazy, and wonderful as you are. The world is brighter with you."</div>
        <div style="text-align:right; font-size:12px; color:#888;">Page 02</div>
      </div>
      <!-- Page 2 -->
      <div class="book-page" style="z-index: 4;">
        <div class="sticker-row"><span>🌷</span><span>🧸</span><span>💫</span></div>
        <img src="photo2.jpg" class="scrap-photo" alt="Memory">
        <div class="scrap-quote">"You are the star in the dark and cold night — shining and shimmering."</div>
        <div style="text-align:right; font-size:12px; color:#888;">Page 01</div>
      </div>
      <!-- Page 1 (Front Cover) -->
      <div class="book-page cover-page" style="z-index: 5;">
        <div class="sticker-row" style="width:100%;"><span>🍒</span><span>🌙</span></div>
        <div class="cover-title">Sketchbook</div>
        <div style="font-size: 50px; margin: 15px 0;">📷</div>
        <div style="font-family:'Caveat', cursive; font-size: 26px; color:#333;">For Helper — 18th Edition</div>
      </div>
    </div>
    <a href="#sec-galaxy" class="next-btn" style="background:#ff9f1c; color:#000;">Enter 3D Galaxy ↓</a>
  </section>

  <!-- 5. 3D GALAXY WORLD -->
  <section id="sec-galaxy">
    <div class="galaxy-overlay">
      <h2>Helper's Universe 🌌</h2>
      <p>Drag with mouse or finger to rotate in 3D space</p>
    </div>
    <canvas id="galaxy-canvas"></canvas>
    <a href="#sec-countdown" class="next-btn">Back to Top ↑</a>
  </section>

  <script>
    // Photo list (Make sure photo1.jpg to photo8.jpg are in the same folder)
    const photos = [
      'photo1.jpg',
      'photo2.jpg',
      'photo3.jpg',
      'photo4.jpg',
      'photo5.jpg',
      'photo6.jpg',
      'photo7.jpg',
      'photo8.jpg'
    ];

    /* ---------------- 1. COUNTDOWN 17 -> 18 & BALLOONS ---------------- */
    let celebrated = false;
    const ageTrigger = document.getElementById('age-trigger');
    const ageNumber = document.getElementById('age-number');
    const tapHint = document.getElementById('tap-hint');
    const bdayBanner = document.getElementById('bday-banner');

    ageTrigger.addEventListener('click', () => {
      if (celebrated) return;
      celebrated = true;
      tapHint.textContent = "IGNITING THE SPARK...";
      ageNumber.classList.add('fire-glow');

      setTimeout(() => {
        ageNumber.classList.remove('fire-glow');
        ageNumber.textContent = '18';
        ageNumber.style.color = '#ffffff';
        ageNumber.style.transform = 'scale(1.15)';
        tapHint.style.display = 'none';

        // Confetti burst
        confetti({ particleCount: 120, spread: 80, origin: { y: 0.6 } });

        // Spawn Balloons
        const colors = ['#ff595e', '#ffca3a', '#8ac926', '#1982c4', '#6a4c93', '#ff70a6'];
        for (let i = 0; i < 22; i++) {
          const b = document.createElement('div');
          b.className = 'balloon';
          b.style.left = Math.random() * 92 + 'vw';
          b.style.backgroundColor = colors[i % colors.length];
          b.style.animationDelay = (Math.random() * 2) + 's';
          document.getElementById('sec-countdown').appendChild(b);
        }

        // Show Bouncing Happy Birthday Text
        const msg = "Happy 🎂 Birthday 🎉";
        bdayBanner.style.display = 'flex';
        [...msg].forEach((char, idx) => {
          const span = document.createElement('span');
          span.className = 'bday-letter';
          span.innerHTML = char === ' ' ? '&nbsp;' : char;
          span.style.animationDelay = (idx * 0.1) + 's';
          bdayBanner.appendChild(span);
        });
      }, 1600);
    });

    /* ---------------- 2. CURVED PHOTO RIBBON ---------------- */
    const ribbonArea = document.getElementById('ribbon-canvas-area');
    const ribbonCards = [];
    const totalRibbonItems = 18;

    for (let i = 0; i < totalRibbonItems; i++) {
      const card = document.createElement('div');
      card.className = 'ribbon-card';
      const img = document.createElement('img');
      img.src = photos[i % photos.length];
      card.appendChild(img);
      ribbonArea.appendChild(card);
      ribbonCards.push({ el: card, offset: i / totalRibbonItems });
    }

    let ribbonTime = 0;
    function animateRibbon() {
      ribbonTime += 0.0018;
      const w = ribbonArea.clientWidth;
      const h = ribbonArea.clientHeight;

      ribbonCards.forEach((item) => {
        let t = (item.offset + ribbonTime) % 1;
        const angle = t * Math.PI * 2;
        const x = w * 0.15 + t * (w * 0.85) + Math.sin(angle * 2) * 90;
        const y = h * 0.52 + Math.cos(angle * 2) * 130 - (t * 60);
        const rot = Math.sin(angle * 2) * 22;

        item.el.style.left = `${x}px`;
        item.el.style.top = `${y}px`;
        item.el.style.transform = `translate(-50%, -50%) rotate(${rot}deg)`;
        item.el.style.zIndex = Math.floor(t * 20);
      });
      requestAnimationFrame(animateRibbon);
    }
    animateRibbon();

    /* ---------------- 3. DRAGGABLE POLAROID BOARD ---------------- */
    const board = document.getElementById('polaroid-container');
    const positions = [
      { left: '12%', top: '14%', rot: -8 },
      { left: '34%', top: '18%', rot: 5 },
      { left: '58%', top: '12%', rot: -4 },
      { left: '78%', top: '20%', rot: 9 },
      { left: '16%', top: '52%', rot: 6 },
      { left: '40%', top: '50%', rot: -7 },
      { left: '63%', top: '54%', rot: 4 },
      { left: '80%', top: '55%', rot: -6 }
    ];

    photos.forEach((src, idx) => {
      const card = document.createElement('div');
      card.className = 'polaroid';
      const pos = positions[idx % positions.length];
      card.style.left = pos.left;
      card.style.top = pos.top;
      card.style.transform = `rotate(${pos.rot}deg)`;
      card.style.zIndex = idx + 1;

      card.innerHTML = `
        <div class="heart-pin">❤️</div>
        <img src="${src}" alt="Photo">
      `;

      // Drag Logic (Mouse + Touch)
      let isDragging = false, startX, startY, origLeft, origTop;
      const onDown = (e) => {
        isDragging = true;
        const clientX = e.touches ? e.touches[0].clientX : e.clientX;
        const clientY = e.touches ? e.touches[0].clientY : e.clientY;
        startX = clientX;
        startY = clientY;
        origLeft = card.offsetLeft;
        origTop = card.offsetTop;
      };
      const onMove = (e) => {
        if (!isDragging) return;
        const clientX = e.touches ? e.touches[0].clientX : e.clientX;
        const clientY = e.touches ? e.touches[0].clientY : e.clientY;
        card.style.left = (origLeft + clientX - startX) + 'px';
        card.style.top = (origTop + clientY - startY) + 'px';
      };
      const onUp = () => { isDragging = false; };

      card.addEventListener('mousedown', onDown);
      window.addEventListener('mousemove', onMove);
      window.addEventListener('mouseup', onUp);

      card.addEventListener('touchstart', onDown, { passive: true });
      window.addEventListener('touchmove', onMove, { passive: true });
      window.addEventListener('touchend', onUp);

      board.appendChild(card);
    });

    /* ---------------- 4. SKETCHBOOK FLIPBOOK ---------------- */
    const pages = Array.from(document.querySelectorAll('.book-page')).reverse();
    let currentPage = 0;

    document.getElementById('flipbook').addEventListener('click', () => {
      if (currentPage < pages.length - 1) {
        pages[currentPage].classList.add('flipped');
        currentPage++;
      }
    });

    function resetBook(e) {
      e.stopPropagation();
      pages.forEach(p => p.classList.remove('flipped'));
      currentPage = 0;
    }

    /* ---------------- 5. 3D GALAXY WORLD (THREE.JS) ---------------- */
    const canvas = document.getElementById('galaxy-canvas');
    const scene = new THREE.Scene();
    const camera = new THREE.PerspectiveCamera(60, window.innerWidth / window.innerHeight, 0.1, 1000);
    camera.position.z = 16;

    const renderer = new THREE.WebGLRenderer({ canvas, antialias: true });
    renderer.setSize(window.innerWidth, window.innerHeight);
    renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));

    const controls = new THREE.OrbitControls(camera, renderer.domElement);
    controls.enableDamping = true;
    controls.autoRotate = true;
    controls.autoRotateSpeed = 0.8;

    // Starfield
    const starGeo = new THREE.BufferGeometry();
    const starCount = 2000;
    const starPos = new Float32Array(starCount * 3);
    for (let i = 0; i < starCount * 3; i++) {
      starPos[i] = (Math.random() - 0.5) * 90;
    }
    starGeo.setAttribute('position', new THREE.BufferAttribute(starPos, 3));
    const starMat = new THREE.PointsMaterial({ color: 0xffffff, size: 0.15 });
    scene.add(new THREE.Points(starGeo, starMat));

    // Floating 3D Photo Cards
    const loader = new THREE.TextureLoader();
    const photoGroup = new THREE.Group();
    const total3DCards = 16;

    for (let i = 0; i < total3DCards; i++) {
      const tex = loader.load(photos[i % photos.length]);
      const planeGeo = new THREE.PlaneGeometry(2.4, 3.0);
      const planeMat = new THREE.MeshBasicMaterial({ map: tex, side: THREE.DoubleSide });
      const mesh = new THREE.Mesh(planeGeo, planeMat);

      // White Polaroid border behind photo
      const frameGeo = new THREE.PlaneGeometry(2.65, 3.4);
      const frameMat = new THREE.MeshBasicMaterial({ color: 0xffffff, side: THREE.DoubleSide });
      const frame = new THREE.Mesh(frameGeo, frameMat);
      frame.position.z = -0.02;
      mesh.add(frame);

      const radius = 7 + (i % 3) * 2.5;
      const theta = (i / total3DCards) * Math.PI * 2;
      const y = ((i % 5) - 2) * 2.2;

      mesh.position.set(Math.cos(theta) * radius, y, Math.sin(theta) * radius);
      mesh.lookAt(0, y, 0);
      photoGroup.add(mesh);
    }
    scene.add(photoGroup);

    function animateGalaxy() {
      requestAnimationFrame(animateGalaxy);
      controls.update();
      renderer.render(scene, camera);
    }
    animateGalaxy();

    window.addEventListener('resize', () => {
      camera.aspect = window.innerWidth / window.innerHeight;
      camera.updateProjectionMatrix();
      renderer.setSize(window.innerWidth, window.innerHeight);
    });
  </script>
</body>
</html>
