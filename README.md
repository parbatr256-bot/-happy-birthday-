# -happy-birthday-
happy birthday to you my love

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Happy 18th Birthday, Isha!</title>
  <style>
    :root {
      --bg-dark: #070b16;
      --bg-cream: #f6f3ec;
      --bg-board: #d8c7b2;
      --accent: #ff7b00;
      --text-dark: #141414;
      --text-light: #f8fafc;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      background: var(--bg-dark);
      color: var(--text-light);
      overflow-x: hidden;
    }

    /* Top Control Bar (Upload Photos, Upload Song, Play Song) */
    .top-controls {
      position: fixed;
      top: 16px;
      left: 16px;
      right: 16px;
      z-index: 10000;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
      flex-wrap: wrap;
      pointer-events: none;
    }

    .control-group {
      display: flex;
      gap: 8px;
      flex-wrap: wrap;
      pointer-events: auto;
    }

    .pill-btn {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      padding: 10px 15px;
      border-radius: 999px;
      border: 1px solid rgba(255, 255, 255, 0.24);
      background: rgba(15, 23, 42, 0.86);
      color: #ffffff;
      font-size: 13px;
      font-weight: 700;
      cursor: pointer;
      backdrop-filter: blur(10px);
      box-shadow: 0 8px 24px rgba(0, 0, 0, 0.35);
      transition: transform 0.2s ease, background 0.2s ease;
    }

    .pill-btn:hover {
      transform: scale(1.04);
      background: var(--accent);
    }

    .pill-btn.primary {
      background: var(--accent);
      border-color: var(--accent);
    }

    .pill-btn.primary:hover {
      background: #e56d00;
    }

    /* Quick Section Navigation */
    .quick-nav {
      position: fixed;
      bottom: 16px;
      left: 50%;
      transform: translateX(-50%);
      z-index: 9999;
      display: flex;
      gap: 8px;
      padding: 8px 12px;
      border-radius: 999px;
      background: rgba(15, 23, 42, 0.82);
      backdrop-filter: blur(10px);
      border: 1px solid rgba(255, 255, 255, 0.14);
      flex-wrap: wrap;
      justify-content: center;
    }

    .quick-nav a {
      color: #fff;
      text-decoration: none;
      font-size: 12px;
      padding: 5px 10px;
      border-radius: 999px;
      transition: background 0.2s ease;
    }

    .quick-nav a:hover {
      background: rgba(255, 123, 0, 0.35);
    }

    /* =========================================
       SECTION 1: AGE ZOOM & BALLOONS
    ========================================= */
    #sec-age {
      position: relative;
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      background: radial-gradient(circle at center, #142246 0%, #060913 75%);
      overflow: hidden;
      cursor: pointer;
      user-select: none;
    }

    .age-number {
      font-size: clamp(120px, 28vw, 320px);
      font-weight: 900;
      line-height: 1;
      letter-spacing: -6px;
      color: #e6ecf8;
      text-shadow: 0 20px 60px rgba(0, 0, 0, 0.75);
      transition: transform 0.65s cubic-bezier(0.22, 1, 0.36, 1), opacity 0.5s ease;
      z-index: 2;
    }

    .age-number.zoom-out {
      transform: scale(2.8);
      opacity: 0.15;
    }

    .age-hint {
      margin-top: 18px;
      font-size: 14px;
      letter-spacing: 2px;
      text-transform: uppercase;
      opacity: 0.82;
      z-index: 3;
      text-align: center;
      padding: 0 16px;
    }

    .balloon-layer {
      position: absolute;
      inset: 0;
      pointer-events: none;
      overflow: hidden;
      z-index: 4;
    }

    .balloon {
      position: absolute;
      bottom: -140px;
      width: 64px;
      height: 82px;
      border-radius: 50% 50% 45% 45%;
      opacity: 0.92;
      animation: floatUp linear forwards;
      box-shadow: inset -10px -12px 20px rgba(0, 0, 0, 0.22), 0 10px 25px rgba(0, 0, 0, 0.25);
    }

    .balloon::after {
      content: "";
      position: absolute;
      bottom: -36px;
      left: 50%;
      width: 2px;
      height: 36px;
      background: rgba(255, 255, 255, 0.45);
      transform: translateX(-50%);
    }

    @keyframes floatUp {
      0% {
        transform: translateY(0) translateX(0) rotate(-4deg);
      }
      50% {
        transform: translateY(-55vh) translateX(22px) rotate(5deg);
      }
      100% {
        transform: translateY(-120vh) translateX(-18px) rotate(-3deg);
      }
    }

    /* =========================================
       SECTION 2: HAPPY BIRTHDAY + PHOTO RIBBON
    ========================================= */
    #sec-ribbon {
      min-height: 100vh;
      background: var(--bg-cream);
      color: var(--text-dark);
      padding: 90px 24px 100px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      position: relative;
      overflow: hidden;
    }

    .ribbon-header {
      max-width: 960px;
      margin: 0 auto;
      width: 100%;
    }

    .ribbon-title {
      font-size: clamp(46px, 9vw, 108px);
      font-weight: 900;
      line-height: 0.96;
      letter-spacing: -2px;
    }

    .ribbon-title span {
      color: var(--accent);
      display: block;
    }

    .ribbon-subtitle {
      margin-top: 18px;
      font-size: clamp(15px, 2vw, 20px);
      color: #4b5563;
      max-width: 540px;
    }

    .ribbon-track-wrap {
      margin-top: 48px;
      width: 100%;
      overflow: hidden;
      padding: 28px 0;
    }

    .ribbon-track {
      display: flex;
      gap: 14px;
      width: max-content;
      animation: ribbonScroll 26s linear infinite;
    }

    .ribbon-track:hover {
      animation-play-state: paused;
    }

    .ribbon-card {
      width: 110px;
      height: 110px;
      border-radius: 14px;
      overflow: hidden;
      flex-shrink: 0;
      box-shadow: 0 10px 24px rgba(0, 0, 0, 0.14);
      transform: translateY(calc(sin(var(--i, 0) * 0.9) * 18px)) rotate(calc(sin(var(--i, 0) * 1.3) * 8deg));
      transition: transform 0.25s ease, filter 0.25s ease;
      filter: grayscale(65%);
    }

    .ribbon-card:hover {
      transform: scale(1.14) rotate(0deg);
      filter: grayscale(0%);
      z-index: 5;
    }

    .ribbon-card img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      display: block;
    }

    @keyframes ribbonScroll {
      0% { transform: translateX(0); }
      100% { transform: translateX(-50%); }
    }

    /* =========================================
       SECTION 3: DRAGGABLE POLAROID BOARD
    ========================================= */
    #sec-polaroid {
      position: relative;
      min-height: 100vh;
      background:
        radial-gradient(circle at 20% 20%, rgba(255, 255, 255, 0.22), transparent 45%),
        var(--bg-board);
      color: var(--text-dark);
      padding: 80px 20px 100px;
      overflow: hidden;
    }

    .board-label {
      text-align: center;
      font-size: 14px;
      font-weight: 600;
      color: rgba(20, 20, 20, 0.65);
      margin-bottom: 18px;
    }

    .polaroid-stage {
      position: relative;
      width: 100%;
      max-width: 1200px;
      height: 680px;
      margin: 0 auto;
    }

    .polaroid {
      position: absolute;
      width: 175px;
      background: #ffffff;
      padding: 10px 10px 34px;
      border-radius: 4px;
      box-shadow: 0 14px 28px rgba(0, 0, 0, 0.22);
      cursor: grab;
      user-select: none;
      touch-action: none;
      transition: box-shadow 0.2s ease;
    }

    .polaroid:active {
      cursor: grabbing;
      box-shadow: 0 22px 42px rgba(0, 0, 0, 0.35);
    }

    .polaroid .pin {
      position: absolute;
      top: -8px;
      left: 50%;
      transform: translateX(-50%);
      width: 16px;
      height: 16px;
      border-radius: 50%;
      background: radial-gradient(circle at 35% 35%, #ff6b6b, #c81e1e);
      box-shadow: 0 3px 6px rgba(0, 0, 0, 0.35);
    }

    .polaroid img {
      width: 100%;
      height: 155px;
      object-fit: cover;
      display: block;
      pointer-events: none;
      border-radius: 2px;
    }

    .polaroid .caption {
      margin-top: 8px;
      text-align: center;
      font-size: 13px;
      font-weight: 700;
      color: #1f2937;
    }

    /* =========================================
       SECTION 4: INTERACTIVE FLIP SKETCHBOOK
    ========================================= */
    #sec-sketchbook {
      min-height: 100vh;
      background: #0b0e17;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      padding: 80px 18px 100px;
      gap: 22px;
    }

    .book-wrapper {
      width: min(820px, 96vw);
      height: min(520px, 68vw);
      perspective: 1800px;
      cursor: pointer;
    }

    .book {
      width: 100%;
      height: 100%;
      display: grid;
      grid-template-columns: 1fr 1fr;
      background: #fffdf8;
      border-radius: 14px;
      box-shadow: 0 28px 70px rgba(0, 0, 0, 0.65);
      overflow: hidden;
      position: relative;
      border: 8px solid #e7dec8;
    }

    .book-spine {
      position: absolute;
      top: 0;
      bottom: 0;
      left: 50%;
      width: 24px;
      transform: translateX(-50%);
      background: repeating-linear-gradient(
        to bottom,
        #111827 0px,
        #111827 8px,
        transparent 8px,
        transparent 18px
      );
      z-index: 4;
      pointer-events: none;
    }

    .page {
      padding: 28px;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      text-align: center;
      color: #1f2937;
      background: #fffdf9;
    }

    .page.left-page {
      border-right: 1px solid #e5e7eb;
    }

    .page img {
      width: 100%;
      max-height: 220px;
      object-fit: cover;
      border-radius: 8px;
      margin-bottom: 14px;
      box-shadow: 0 8px 18px rgba(0, 0, 0, 0.12);
    }

    .page h3 {
      font-size: 20px;
      margin-bottom: 8px;
      color: #111827;
    }

    .page p {
      font-size: 14px;
      line-height: 1.5;
      color: #4b5563;
    }

    .book-controls {
      display: flex;
      gap: 12px;
      align-items: center;
    }

    .book-btn {
      background: var(--accent);
      color: #fff;
      border: none;
      padding: 10px 18px;
      border-radius: 999px;
      font-weight: 700;
      cursor: pointer;
      font-size: 14px;
    }

    .book-btn:hover {
      background: #e66e00;
    }

    /* =========================================
       SECTION 5: 3D STARFIELD PHOTO SPACE
    ========================================= */
    #sec-space {
      position: relative;
      height: 100vh;
      background: radial-gradient(circle at center, #11182e 0%, #03050a 80%);
      overflow: hidden;
    }

    #starCanvas {
      position: absolute;
      inset: 0;
      width: 100%;
      height: 100%;
      display: block;
    }

    .space-layer {
      position: relative;
      width: 100%;
      height: 100%;
      z-index: 2;
      pointer-events: none;
    }

    .space-photo {
      position: absolute;
      width: 150px;
      background: rgba(255, 255, 255, 0.95);
      padding: 7px 7px 24px;
      border-radius: 6px;
      box-shadow: 0 14px 35px rgba(0, 0, 0, 0.65);
      transition: transform 0.25s ease-out;
    }

    .space-photo img {
      width: 100%;
      height: 120px;
      object-fit: cover;
      border-radius: 3px;
      display: block;
    }

    .space-photo span {
      display: block;
      margin-top: 5px;
      font-size: 11px;
      font-weight: 700;
      color: #111827;
      text-align: center;
    }

    @media (max-width: 700px) {
      .book {
        grid-template-columns: 1fr;
        grid-template-rows: 1fr 1fr;
      }
      .book-spine {
        display: none;
      }
      .polaroid-stage {
        height: 920px;
      }
    }
  </style>
</head>
<body>

  <!-- TOP PHOTO & SONG UPLOAD + MUSIC PLAYER BAR -->
  <div class="top-controls">
    <div class="control-group">
      <label class="pill-btn primary" for="photoUploadInput">
        + Add Isha's Photos
      </label>
      <input type="file" id="photoUploadInput" accept="image/*" multiple hidden />

      <label class="pill-btn" for="songUploadInput">
        + Add Custom Song
      </label>
      <input type="file" id="songUploadInput" accept="audio/*" hidden />
    </div>

    <div class="control-group">
      <button class="pill-btn" id="musicToggleBtn">Play Birthday Song</button>
    </div>
  </div>

  <audio id="customAudio" loop preload="auto"></audio>

  <!-- QUICK JUMP BAR -->
  <nav class="quick-nav">
    <a href="#sec-age">1. Age 18</a>
    <a href="#sec-ribbon">2. Happy Birthday Isha</a>
    <a href="#sec-polaroid">3. Polaroid Board</a>
    <a href="#sec-sketchbook">4. Sketchbook</a>
    <a href="#sec-space">5. 3D Space</a>
  </nav>

  <!-- 1. AGE ZOOM & BALLOONS -->
  <section id="sec-age" title="Click anywhere to celebrate!">
    <div class="balloon-layer" id="balloonLayer"></div>
    <div class="age-number" id="ageNumber">17</div>
    <div class="age-hint">Click anywhere to turn 18, play song & launch balloons</div>
  </section>

  <!-- 2. HAPPY BIRTHDAY RIBBON -->
  <section id="sec-ribbon">
    <div class="ribbon-header">
      <h1 class="ribbon-title">
        Happy Birthday
        <span id="birthdayNameText">Isha</span>
      </h1>
      <p class="ribbon-subtitle" id="birthdaySubtitleText">
        Welcome to 18, Isha! May this new chapter bring endless joy, adventure, and everything you dream of.
      </p>
    </div>

    <div class="ribbon-track-wrap">
      <div class="ribbon-track" id="ribbonTrack"></div>
    </div>
  </section>

  <!-- 3. DRAGGABLE POLAROID BOARD -->
  <section id="sec-polaroid">
    <p class="board-label">Drag any Polaroid card around the board</p>
    <div class="polaroid-stage" id="polaroidStage"></div>
  </section>

  <!-- 4. INTERACTIVE FLIP SKETCHBOOK -->
  <section id="sec-sketchbook">
    <div class="book-wrapper" id="bookWrapper" title="Click to flip page">
      <div class="book">
        <div class="book-spine"></div>
        <div class="page left-page" id="leftPage"></div>
        <div class="page right-page" id="rightPage"></div>
      </div>
    </div>
    <div class="book-controls">
      <button class="book-btn" id="prevPageBtn">Prev Page</button>
      <span id="pageIndicator">Spread 1 / 3</span>
      <button class="book-btn" id="nextPageBtn">Next Page</button>
    </div>
  </section>

  <!-- 5. 3D STARFIELD SPACE -->
  <section id="sec-space">
    <canvas id="starCanvas"></canvas>
    <div class="space-layer" id="spaceLayer"></div>
  </section>

  <script>
    /* =====================================================================
       CONFIG — Pre-set for Isha (Age 18).
       You can also click "+ Add Isha's Photos" on the webpage to upload
       photos directly from your phone or computer gallery!
    ===================================================================== */
    const CONFIG = {
      ageInitial: "17",
      ageTarget: "18",
      personName: "Isha",
      subtitle: "Welcome to 18, Isha! May this new chapter bring endless joy, adventure, and everything you dream of.",
      customSongUrl: "",

      // Default placeholder photos (automatically replaced when you click "+ Add Isha's Photos")
      photos: [
        "https://images.unsplash.com/photo-1524504388940-b1c1722653e1?w=600&auto=format&fit=crop&q=80",
        "https://images.unsplash.com/photo-1517841905240-472988babdf9?w=600&auto=format&fit=crop&q=80",
        "https://images.unsplash.com/photo-1534528741775-53994a69daeb?w=600&auto=format&fit=crop&q=80",
        "https://images.unsplash.com/photo-1488426862026-3ee34a7d66df?w=600&auto=format&fit=crop&q=80",
        "https://images.unsplash.com/photo-1502823403499-6ccfcf4fb453?w=600&auto=format&fit=crop&q=80",
        "https://images.unsplash.com/photo-1529626455594-4ff0802cfb7e?w=600&auto=format&fit=crop&q=80",
        "https://images.unsplash.com/photo-1507003211169-0a1dd7228f2d?w=600&auto=format&fit=crop&q=80",
        "https://images.unsplash.com/photo-1494790108377-be9c29b29330?w=600&auto=format&fit=crop&q=80"
      ],

      polaroids: [
        { caption: "Cute", x: 60, y: 40, rot: -6, imgIndex: 0 },
        { caption: "Baddie", x: 310, y: 70, rot: 5, imgIndex: 1 },
        { caption: "Dream Girl", x: 560, y: 35, rot: -4, imgIndex: 2 },
        { caption: "Queen 18", x: 820, y: 65, rot: 7, imgIndex: 3 },
        { caption: "Sweetest", x: 130, y: 330, rot: 4, imgIndex: 4 },
        { caption: "Beautiful", x: 390, y: 350, rot: -7, imgIndex: 5 },
        { caption: "Sunshine", x: 650, y: 320, rot: 6, imgIndex: 6 },
        { caption: "Angel", x: 890, y: 350, rot: -5, imgIndex: 7 }
      ],

      sketchbookSpreads: [
        {
          left: {
            imgIndex: 0,
            title: "Chapter 18",
            text: "Here's to the little moments that made every single day brighter, Isha."
          },
          right: {
            imgIndex: 1,
            title: "Sweet Memories",
            text: "Stepping into 18 with warmth, grace, and an unstoppable smile."
          }
        },
        {
          left: {
            imgIndex: 2,
            title: "Golden Days",
            text: "Every laugh and adventure deserves a special page in this book."
          },
          right: {
            imgIndex: 3,
            title: "Big Dreams",
            text: "Wishing you endless happiness, peace, and success in adulthood."
          }
        },
        {
          left: {
            imgIndex: 4,
            title: "Stay Shining",
            text: "Keep being wonderfully, unapologetically yourself."
          },
          right: {
            imgIndex: 5,
            title: "Happy 18th Birthday, Isha!",
            text: "Today is all about celebrating you. Have the best year yet!"
          }
        }
      ],

      spaceCards: [
        { label: "Starlight", x: 14, y: 20, depth: 1.2, imgIndex: 0 },
        { label: "Isha 18", x: 72, y: 18, depth: 0.9, imgIndex: 1 },
        { label: "Galaxy", x: 45, y: 44, depth: 1.5, imgIndex: 2 },
        { label: "Nebula", x: 22, y: 68, depth: 0.8, imgIndex: 3 },
        { label: "Cosmos", x: 75, y: 64, depth: 1.3, imgIndex: 4 }
      ]
    };

    /* =====================================================================
       0. MUSIC BOX HAPPY BIRTHDAY SONG & CUSTOM SONG UPLOAD
    ===================================================================== */
    const musicToggleBtn = document.getElementById("musicToggleBtn");
    const customAudio = document.getElementById("customAudio");
    const songUploadInput = document.getElementById("songUploadInput");
    let isPlayingMusic = false;
    let audioCtx = null;
    let melodyTimer = null;

    const BIRTHDAY_MELODY = [
      [261.63, 0.75], [261.63, 0.25], [293.66, 1.0], [261.63, 1.0], [349.23, 1.0], [329.63, 2.0],
      [261.63, 0.75], [261.63, 0.25], [293.66, 1.0], [261.63, 1.0], [392.00, 1.0], [349.23, 2.0],
      [261.63, 0.75], [261.63, 0.25], [523.25, 1.0], [440.00, 1.0], [349.23, 1.0], [329.63, 1.0], [293.66, 2.0],
      [466.16, 0.75], [466.16, 0.25], [440.00, 1.0], [349.23, 1.0], [392.00, 1.0], [349.23, 2.2]
    ];

    function playNote(freq, durationSec) {
      if (!audioCtx) {
        audioCtx = new (window.AudioContext || window.webkitAudioContext)();
      }
      if (audioCtx.state === "suspended") {
        audioCtx.resume();
      }

      const now = audioCtx.currentTime;
      const osc = audioCtx.createOscillator();
      const oscHarmonic = audioCtx.createOscillator();
      const gain = audioCtx.createGain();

      osc.type = "sine";
      osc.frequency.setValueAtTime(freq, now);

      oscHarmonic.type = "triangle";
      oscHarmonic.frequency.setValueAtTime(freq * 2, now);

      const harmonicGain = audioCtx.createGain();
      harmonicGain.gain.setValueAtTime(0.06, now);

      gain.gain.setValueAtTime(0.001, now);
      gain.gain.exponentialRampToValueAtTime(0.22, now + 0.03);
      gain.gain.exponentialRampToValueAtTime(0.001, now + durationSec);

      osc.connect(gain);
      oscHarmonic.connect(harmonicGain);
      harmonicGain.connect(gain);
      gain.connect(audioCtx.destination);

      osc.start(now);
      oscHarmonic.start(now);
      osc.stop(now + durationSec + 0.05);
      oscHarmonic.stop(now + durationSec + 0.05);
    }

    function startBuiltInSong() {
      let step = 0;
      const beatMs = 420;

      function scheduleNext() {
        if (!isPlayingMusic) return;
        const [freq, beats] = BIRTHDAY_MELODY[step];
        const durationMs = beats * beatMs;
        playNote(freq, (durationMs / 1000) * 1.15);

        step = (step + 1) % BIRTHDAY_MELODY.length;
        const pauseBetweenLoops = step === 0 ? 900 : 0;
        melodyTimer = setTimeout(scheduleNext, durationMs + pauseBetweenLoops);
      }

      scheduleNext();
    }

    function stopBuiltInSong() {
      clearTimeout(melodyTimer);
      melodyTimer = null;
    }

    function startMusic() {
      if (isPlayingMusic) return;
      isPlayingMusic = true;
      musicToggleBtn.textContent = "Pause Song";

      if (CONFIG.customSongUrl) {
        customAudio.src = CONFIG.customSongUrl;
        customAudio.play().catch(() => {});
      } else {
        startBuiltInSong();
      }
    }

    function stopMusic() {
      isPlayingMusic = false;
      musicToggleBtn.textContent = "Play Birthday Song";
      if (CONFIG.customSongUrl) {
        customAudio.pause();
      } else {
        stopBuiltInSong();
      }
    }

    musicToggleBtn.addEventListener("click", (e) => {
      e.stopPropagation();
      if (isPlayingMusic) {
        stopMusic();
      } else {
        startMusic();
      }
    });

    songUploadInput.addEventListener("change", (e) => {
      const file = e.target.files[0];
      if (!file) return;
      stopMusic();
      CONFIG.customSongUrl = URL.createObjectURL(file);
      startMusic();
    });

    /* =====================================================================
       1. AGE ZOOM & BALLOONS LOGIC (17 -> 18)
    ===================================================================== */
    const ageNumberEl = document.getElementById("ageNumber");
    const secAgeEl = document.getElementById("sec-age");
    const balloonLayerEl = document.getElementById("balloonLayer");
    ageNumberEl.textContent = CONFIG.ageInitial;

    let turnedEighteen = false;
    const balloonColors = ["#ff595e", "#ffca3a", "#8ac926", "#1982c4", "#ff70a6", "#ff9f1c"];

    function launchBalloons(count = 22) {
      for (let i = 0; i < count; i++) {
        const b = document.createElement("div");
        b.className = "balloon";
        b.style.left = Math.random() * 94 + "%";
        b.style.background = balloonColors[i % balloonColors.length];
        b.style.animationDuration = (4.5 + Math.random() * 3.5) + "s";
        b.style.animationDelay = (Math.random() * 0.6) + "s";
        balloonLayerEl.appendChild(b);
        setTimeout(() => b.remove(), 8500);
      }
    }

    secAgeEl.addEventListener("click", () => {
      if (!isPlayingMusic) startMusic();
      ageNumberEl.classList.add("zoom-out");
      launchBalloons(22);
      setTimeout(() => {
        turnedEighteen = !turnedEighteen;
        ageNumberEl.textContent = turnedEighteen ? CONFIG.ageTarget : CONFIG.ageInitial;
        ageNumberEl.classList.remove("zoom-out");
      }, 450);
    });

    /* =====================================================================
       2. BIRTHDAY RIBBON RENDERER
    ===================================================================== */
    document.getElementById("birthdayNameText").textContent = CONFIG.personName;
    document.getElementById("birthdaySubtitleText").textContent = CONFIG.subtitle;

    const ribbonTrackEl = document.getElementById("ribbonTrack");

    function renderRibbon() {
      ribbonTrackEl.innerHTML = "";
      const ribbonList = [...CONFIG.photos, ...CONFIG.photos];
      ribbonList.forEach((src, idx) => {
        const card = document.createElement("div");
        card.className = "ribbon-card";
        card.style.setProperty("--i", idx);
        card.innerHTML = `<img src="${src}" alt="Isha Memory ${idx + 1}" />`;
        ribbonTrackEl.appendChild(card);
      });
    }

    /* =====================================================================
       3. DRAGGABLE POLAROID BOARD RENDERER
    ===================================================================== */
    const polaroidStageEl = document.getElementById("polaroidStage");
    let topZ = 10;

    function renderPolaroids() {
      polaroidStageEl.innerHTML = "";
      CONFIG.polaroids.forEach((item) => {
        const el = document.createElement("div");
        el.className = "polaroid";
        el.style.left = item.x + "px";
        el.style.top = item.y + "px";
        el.style.transform = `rotate(${item.rot}deg)`;
        el.style.zIndex = topZ++;

        const imgSrc = CONFIG.photos[item.imgIndex % CONFIG.photos.length];
        el.innerHTML = `
          <div class="pin"></div>
          <img src="${imgSrc}" alt="${item.caption}" />
          <div class="caption">${item.caption}</div>
        `;

        let isDragging = false;
        let startX = 0, startY = 0, origX = 0, origY = 0;

        el.addEventListener("pointerdown", (e) => {
          isDragging = true;
          el.setPointerCapture(e.pointerId);
          el.style.zIndex = ++topZ;
          startX = e.clientX;
          startY = e.clientY;
          origX = parseFloat(el.style.left) || 0;
          origY = parseFloat(el.style.top) || 0;
        });

        el.addEventListener("pointermove", (e) => {
          if (!isDragging) return;
          const dx = e.clientX - startX;
          const dy = e.clientY - startY;
          el.style.left = (origX + dx) + "px";
          el.style.top = (origY + dy) + "px";
        });

        el.addEventListener("pointerup", () => {
          isDragging = false;
        });

        polaroidStageEl.appendChild(el);
      });
    }

    /* =====================================================================
       4. FLIP SKETCHBOOK RENDERER
    ===================================================================== */
    let currentSpread = 0;
    const leftPageEl = document.getElementById("leftPage");
    const rightPageEl = document.getElementById("rightPage");
    const pageIndicatorEl = document.getElementById("pageIndicator");

    function renderSpread() {
      const spread = CONFIG.sketchbookSpreads[currentSpread];
      const leftImg = CONFIG.photos[spread.left.imgIndex % CONFIG.photos.length];
      const rightImg = CONFIG.photos[spread.right.imgIndex % CONFIG.photos.length];

      leftPageEl.innerHTML = `
        <img src="${leftImg}" alt="${spread.left.title}" />
        <h3>${spread.left.title}</h3>
        <p>${spread.left.text}</p>
      `;

      rightPageEl.innerHTML = `
        <img src="${rightImg}" alt="${spread.right.title}" />
        <h3>${spread.right.title}</h3>
        <p>${spread.right.text}</p>
      `;

      pageIndicatorEl.textContent = `Spread ${currentSpread + 1} / ${CONFIG.sketchbookSpreads.length}`;
    }

    function nextSpread() {
      currentSpread = (currentSpread + 1) % CONFIG.sketchbookSpreads.length;
      renderSpread();
    }

    function prevSpread() {
      currentSpread = (currentSpread - 1 + CONFIG.sketchbookSpreads.length) % CONFIG.sketchbookSpreads.length;
      renderSpread();
    }

    document.getElementById("bookWrapper").addEventListener("click", nextSpread);
    document.getElementById("nextPageBtn").addEventListener("click", nextSpread);
    document.getElementById("prevPageBtn").addEventListener("click", prevSpread);

    /* =====================================================================
       5. 3D STARFIELD & PARALLAX SPACE RENDERER
    ===================================================================== */
    const canvas = document.getElementById("starCanvas");
    const ctx = canvas.getContext("2d");
    const spaceLayerEl = document.getElementById("spaceLayer");

    let stars = [];
    function initStars() {
      canvas.width = canvas.offsetWidth;
      canvas.height = canvas.offsetHeight;
      stars = Array.from({ length: 220 }, () => ({
        x: Math.random() * canvas.width,
        y: Math.random() * canvas.height,
        r: Math.random() * 1.8 + 0.4,
        alpha: Math.random() * 0.8 + 0.2
      }));
    }

    function drawStars() {
      ctx.clearRect(0, 0, canvas.width, canvas.height);
      for (const s of stars) {
        ctx.beginPath();
        ctx.arc(s.x, s.y, s.r, 0, Math.PI * 2);
        ctx.fillStyle = `rgba(255, 255, 255, ${s.alpha})`;
        ctx.fill();
      }
      requestAnimationFrame(drawStars);
    }

    window.addEventListener("resize", initStars);
    initStars();
    drawStars();

    let spaceElements = [];
    function renderSpaceCards() {
      spaceLayerEl.innerHTML = "";
      spaceElements = CONFIG.spaceCards.map((item) => {
        const div = document.createElement("div");
        div.className = "space-photo";
        div.style.left = item.x + "%";
        div.style.top = item.y + "%";
        const imgSrc = CONFIG.photos[item.imgIndex % CONFIG.photos.length];
        div.innerHTML = `<img src="${imgSrc}" alt="${item.label}" /><span>${item.label}</span>`;
        spaceLayerEl.appendChild(div);
        return { div, depth: item.depth };
      });
    }

    document.getElementById("sec-space").addEventListener("mousemove", (e) => {
      const rect = e.currentTarget.getBoundingClientRect();
      const nx = (e.clientX - rect.left) / rect.width - 0.5;
      const ny = (e.clientY - rect.top) / rect.height - 0.5;

      spaceElements.forEach(({ div, depth }) => {
        const tx = -nx * 45 * depth;
        const ty = -ny * 35 * depth;
        div.style.transform = `translate(${tx}px, ${ty}px)`;
      });
    });

    /* =====================================================================
       PHOTO UPLOAD HANDLER (Replaces all sections automatically)
    ===================================================================== */
    function renderAllGalleries() {
      renderRibbon();
      renderPolaroids();
      renderSpread();
      renderSpaceCards();
    }

    document.getElementById("photoUploadInput").addEventListener("change", (e) => {
      const files = Array.from(e.target.files || []);
      if (!files.length) return;

      CONFIG.photos = files.map((file) => URL.createObjectURL(file));
      renderAllGalleries();
    });

    // Initial render
    renderAllGalleries();
  </script>
</body>
</html>
