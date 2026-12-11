<!DOCTYPE html>
<html lang="zh-HK">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>全港21日心情日記挑戰｜I'm Fine | HKU CSRP</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link href="https://fonts.googleapis.com/css2?family=LXGW+WenKai+TC:wght@400;700&family=Noto+Sans+TC:wght@400;500;700&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg: #FFF9F0;
      --ink: #26463E;
      --muted: #6C7A75;
      --pen-blue: #2B59C3;
      --marquee-bg: #FDE992;
      --mint: #88C0AE;
      --peach: #FFA87D;
      --note-yellow: #FFF2B2;
      --note-pink: #FFDCE5;
      --note-blue: #D8ECFF;
      --urgent: #E86F51;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }
    html { scroll-behavior: smooth; }
    body {
      background: var(--bg);
      color: var(--ink);
      font-family: 'Noto Sans TC', sans-serif;
      line-height: 1.7;
      overflow-x: hidden;
      word-break: keep-all;
      overflow-wrap: break-word;
      text-wrap: pretty;
    }

    .hand { font-family: 'LXGW WenKai TC', cursive; }
    .doodle { color: var(--pen-blue); font-family: 'LXGW WenKai TC', cursive; font-size: 0.92rem; }
    /* Prevent awkward mid-phrase line breaks */
    .nw { white-space: nowrap; }

    /* Slanted Yellow Top Banner */
    .banner-stage {
      position: relative;
      width: 100%;
      padding-top: 24px;
      padding-bottom: 14px;
      overflow: hidden;
    }
    .marquee-wrap {
      width: 106vw;
      margin-left: -3vw;
      background: var(--marquee-bg);
      transform: rotate(-1.3deg);
      box-shadow: 0 2px 8px rgba(0,0,0,0.04);
      overflow: hidden;
      white-space: nowrap;
      padding: 8px 0;
      font-size: 0.88rem;
      font-weight: 500;
    }
    .marquee-track {
      display: inline-block;
      animation: scroll-left 30s linear infinite;
    }
    .marquee-track:hover { animation-play-state: paused; }
    .marquee-item { margin-right: 40px; display: inline-block; }
    @keyframes scroll-left {
      0% { transform: translateX(0); }
      100% { transform: translateX(-50%); }
    }

    /* Night mode preview toggle */
    .night-toggle {
      position: fixed;
      top: 8px;
      right: 12px;
      z-index: 95;
      background: rgba(255,255,255,0.92);
      border: 1px solid #ddd;
      border-radius: 999px;
      padding: 3px 9px;
      font-size: 0.7rem;
      cursor: pointer;
      color: var(--ink);
      box-shadow: 0 2px 6px rgba(0,0,0,0.06);
      white-space: nowrap;
    }

    /* Smooth Physics-Based Interactive Stickman */
    #stickman-container {
      position: fixed;
      top: 0;
      right: max(8px, calc(50% - 420px));
      z-index: 80;
      cursor: pointer;
      user-select: none;
      -webkit-tap-highlight-color: transparent;
      will-change: transform;
    }
    #stickman-inner {
      transition: transform 0.22s cubic-bezier(.34,1.56,.64,1);
      transform-origin: center center;
    }
    #stickman-inner.pop { transform: scale(1.15) rotate(-4deg); }
    .stickman-bubble {
      position: absolute;
      right: 64px;
      top: -6px;
      background: #fff;
      border: 1.5px solid var(--pen-blue);
      color: var(--ink);
      border-radius: 14px;
      padding: 8px 12px;
      font-size: 0.82rem;
      width: max-content;
      max-width: min(210px, 60vw);
      box-shadow: 3px 3px 0 rgba(43,89,195,0.15);
      opacity: 0;
      transform: translateY(6px) scale(0.94);
      transition: opacity 0.22s ease, transform 0.24s cubic-bezier(.34,1.56,.64,1);
      pointer-events: none;
    }
    .stickman-bubble.show { opacity: 1; transform: translateY(0) scale(1); }
    .stickman-hint {
      text-align: center;
      font-size: 0.7rem;
      color: var(--pen-blue);
      margin-top: -6px;
      white-space: nowrap;
    }
    @keyframes floatSoft {
      0%, 100% { transform: translateY(0px); }
      50% { transform: translateY(-4px); }
    }
    @keyframes breatheSleep {
      0%, 100% { transform: scaleY(1); }
      50% { transform: scaleY(1.05); }
    }
    .anim-float { animation: floatSoft 2.2s ease-in-out infinite; }
    .anim-sleep { animation: breatheSleep 2.8s ease-in-out infinite; transform-origin: bottom center; }

    /* Container (Mobile-first padding) */
    .container {
      max-width: 700px;
      margin: 0 auto;
      padding: 16px 18px 96px;
    }

    /* 2. Top-left Real-Time Live Clock Bar (Always neat single line) */
    .live-status {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      font-size: clamp(0.68rem, 2.9vw, 0.82rem);
      color: var(--muted);
      font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
      margin-bottom: 16px;
      background: rgba(255,255,255,0.8);
      padding: 4px 10px;
      border-radius: 999px;
      border: 1px solid #EAE2D6;
      white-space: nowrap;
      max-width: 100%;
    }
    .status-dot {
      width: 7px;
      height: 7px;
      border-radius: 50%;
      background: #2ECC71;
      display: inline-block;
      flex-shrink: 0;
      box-shadow: 0 0 0 3px rgba(46,204,113,0.2);
    }
    .status-dot.night {
      background: #95A5A6;
      box-shadow: 0 0 0 3px rgba(149,165,166,0.2);
    }

    /* 1 & 8. Hero with Exact 3rd Logo & Single-line Mobile Heading */
    .hero-head {
      display: flex;
      align-items: center;
      gap: 14px;
      margin-bottom: 14px;
    }
    .brand-logo-wrap {
      width: clamp(56px, 15vw, 76px);
      aspect-ratio: 3 / 4;
      display: flex;
      align-items: center;
      justify-content: center;
      flex-shrink: 0;
    }
    .brand-logo-wrap img {
      width: 100%;
      height: 100%;
      object-fit: contain;
      mix-blend-mode: multiply;
      display: block;
    }
    .hero-titles {
      flex: 1;
      min-width: 0;
    }
    h1 {
      font-size: clamp(1.16rem, 5.2vw, 1.78rem);
      line-height: 1.25;
      letter-spacing: -0.02em;
      white-space: nowrap;
      margin-bottom: 4px;
    }
    /* 4. Subheading with "|" */
    .subtitle {
      color: var(--muted);
      font-size: clamp(0.75rem, 3.1vw, 0.9rem);
      line-height: 1.45;
    }
    .hero-desc {
      margin: 12px 0 20px;
      font-size: clamp(0.9rem, 3.7vw, 0.98rem);
      line-height: 1.75;
    }

    /* Buttons */
    .cta-row { display: flex; gap: 10px; flex-wrap: wrap; margin: 20px 0 44px; }
    .btn {
      padding: 10px 18px;
      border-radius: 10px;
      font-size: 0.92rem;
      font-weight: 600;
      text-decoration: none;
      cursor: pointer;
      border: 1.5px solid var(--ink);
      transition: transform 0.14s, box-shadow 0.14s;
      display: inline-flex;
      align-items: center;
      gap: 6px;
      white-space: nowrap;
    }
    .btn:hover { transform: translateY(-2px); box-shadow: 3px 3px 0 rgba(38,70,62,0.18); }
    .btn-primary { background: var(--ink); color: #fff; }
    .btn-secondary { background: #fff; color: var(--ink); }

    /* Section Headings */
    h2 {
      font-size: clamp(1.18rem, 4.6vw, 1.35rem);
      margin-bottom: 16px;
      display: flex;
      align-items: baseline;
      flex-wrap: wrap;
      gap: 8px;
    }

    /* Timeline (How to join) */
    .timeline-card {
      background: #fff;
      border: 1px solid #EAE2D6;
      border-radius: 16px;
      padding: 18px 18px;
      margin-bottom: 12px;
    }
    .tl-item {
      display: grid;
      grid-template-columns: 64px 1fr;
      gap: 12px;
      padding: 12px 0;
      border-bottom: 1px dashed #E5DDD0;
    }
    .tl-item:last-child { border-bottom: none; padding-bottom: 2px; }
    .tl-step { font-weight: 700; color: var(--pen-blue); font-size: 0.85rem; white-space: nowrap; }
    .tl-content strong { display: block; margin-bottom: 3px; font-size: 0.95rem; }
    .tl-content p { font-size: 0.87rem; color: var(--muted); line-height: 1.65; }

    /* Sticky Notes (Rewards) */
    .notes-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(190px, 1fr));
      gap: 18px;
      margin-bottom: 52px;
    }
    .note {
      padding: 18px 16px;
      border-radius: 4px 4px 16px 4px;
      box-shadow: 0 6px 14px rgba(0,0,0,0.06);
      transition: transform 0.2s cubic-bezier(.34,1.56,.64,1);
    }
    .note:nth-child(1) { background: var(--note-yellow); transform: rotate(-1.5deg); }
    .note:nth-child(2) { background: var(--note-pink); transform: rotate(1.2deg); }
    .note:nth-child(3) { background: var(--note-blue); transform: rotate(-1deg); }
    .note:hover { transform: rotate(0deg) scale(1.02); z-index: 2; }
    .note h3 { font-size: 1.1rem; margin-bottom: 8px; white-space: nowrap; }
    .note p { font-size: 0.87rem; margin-bottom: 10px; line-height: 1.6; }
    .note-tag {
      display: inline-block;
      font-size: 0.78rem;
      color: var(--pen-blue);
      font-family: 'LXGW WenKai TC', cursive;
      font-weight: 700;
      white-space: nowrap;
    }

    /* Mood Drawing Board */
    .draw-section {
      background: #fff;
      border: 1.5px solid #E5DDD0;
      border-radius: 16px;
      padding: 18px;
      margin-bottom: 44px;
    }
    .draw-tools {
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 10px;
      margin-bottom: 12px;
    }
    .colors { display: flex; align-items: center; gap: 8px; flex-wrap: wrap; }
    .swatch {
      width: 24px;
      height: 24px;
      border-radius: 50%;
      border: 2px solid #fff;
      box-shadow: 0 0 0 1.5px #ccc;
      cursor: pointer;
    }
    .swatch.active { box-shadow: 0 0 0 2px var(--ink); transform: scale(1.12); }
    .mini-btn {
      font-size: 0.8rem;
      padding: 6px 11px;
      border-radius: 8px;
      border: 1px solid var(--ink);
      background: #fff;
      color: var(--ink);
      cursor: pointer;
      white-space: nowrap;
      transition: background 0.15s, color 0.15s;
    }
    .mini-btn:hover, .mini-btn.active { background: var(--ink); color: #fff; }
    canvas#moodBoard {
      width: 100%;
      height: 240px;
      background: #FFFDF9;
      border: 1.5px dashed #D8CFC0;
      border-radius: 10px;
      cursor: crosshair;
      touch-action: none;
      display: block;
    }

    /* Footer */
    footer {
      border-top: 1px solid #E5DDD0;
      padding-top: 20px;
      font-size: 0.83rem;
      color: var(--muted);
      display: flex;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 10px;
    }

    /* Floating Urgent Support Button */
    .urgent-btn {
      position: fixed;
      bottom: 18px;
      right: 16px;
      z-index: 90;
      background: var(--urgent);
      color: #fff;
      text-decoration: none;
      padding: 10px 16px;
      border-radius: 999px;
      font-weight: 700;
      font-size: 0.88rem;
      box-shadow: 0 6px 16px rgba(232,111,81,0.35);
      display: inline-flex;
      align-items: center;
      gap: 6px;
      white-space: nowrap;
    }
    .urgent-btn:hover { filter: brightness(0.95); }

    /* Toast */
    #toast {
      position: fixed;
      bottom: 72px;
      left: 50%;
      transform: translateX(-50%);
      background: var(--ink);
      color: #fff;
      padding: 8px 16px;
      border-radius: 999px;
      font-size: 0.82rem;
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.2s;
      z-index: 100;
      white-space: nowrap;
    }
    #toast.show { opacity: 1; }

    /* Mobile optimization for Stickman */
    @media (max-width: 600px) {
      #stickman-container { right: 6px; }
      #stickman-svg svg { transform: scale(0.84); transform-origin: right top; }
    }
  </style>
</head>
<body>

  <!-- Preload the 3 logos for the drawing board export (hidden) -->
  <div style="display:none;" aria-hidden="true">
    <img id="exportLogoCsrp" src="logo-csrp.png" alt="HKU CSRP" />
    <img id="exportLogoHkex" src="logo-hkex.png" alt="HKEX Foundation" />
    <img id="exportLogoImfine" src="logo-imfine.png" alt="還好 i'm Fine" />
  </div>

  <!-- Slanted Yellow Top Banner -->
  <div class="banner-stage">
    <div class="marquee-wrap">
      <div class="marquee-track hand">
        <span class="marquee-item">✍️ 全港21日心情日記挑戰</span>
        <span class="marquee-item">🏛️ 香港大學香港賽馬會防止自殺研究中心（HKJC Centre for Suicide Research and Prevention, HKU）</span>
        <span class="marquee-item">🍣 壽司郎／三哥現金券剩餘名額：<strong>142 / 200</strong></span>
        <span class="marquee-item">📱 終極大獎 Apple iPad（價值 $3,599）進行中</span>
        <span class="marquee-item">✍️ 全港21日心情日記挑戰</span>
        <span class="marquee-item">🏛️ 香港大學香港賽馬會防止自殺研究中心（HKJC Centre for Suicide Research and Prevention, HKU）</span>
        <span class="marquee-item">🍣 壽司郎／三哥現金券剩餘名額：<strong>142 / 200</strong></span>
        <span class="marquee-item">📱 終極大獎 Apple iPad（價值 $3,599）進行中</span>
      </div>
    </div>
  </div>

  <!-- Demo toggle for Night Mode -->
  <button class="night-toggle" onclick="toggleNightDemo()">🌙 試睇夜晚模式</button>

  <!-- Smooth Interactive Stickman -->
  <div id="stickman-container" onclick="pokeStickman()" title="撳我睇下！">
    <div id="stickman-bubble" class="stickman-bubble hand"></div>
    <div id="stickman-inner">
      <div id="stickman-svg"></div>
      <div class="stickman-hint hand" id="stickman-label">撳我！</div>
    </div>
  </div>

  <main class="container">
    <!-- 2. Real-Time Live Clock (Single line, no orphan characters) -->
    <div class="live-status">
      <span class="status-dot" id="liveDot"></span>
      <span class="nw">Hong Kong <strong id="hkClock">--:--:--</strong></span>
      <span>·</span>
      <span id="lightStatus" class="nw">lights on</span>
      <span>·</span>
      <span class="nw">21日挑戰</span>
    </div>

    <!-- Hero -->
    <header>
      <div class="hero-head">
        <!-- 8. Exact 3rd Logo (Save as logo-imfine.png) -->
        <div class="brand-logo-wrap">
          <img id="brandLogoImg" src="logo-imfine.png" alt="還好 i'm Fine Logo" onerror="this.style.display='none'; this.nextElementSibling.style.display='block';" />
          <div style="display:none; text-align:center; line-height:1.15; font-weight:700; font-size:0.8rem;">
            <span style="color:#88C0AE;">i'm</span><br>
            <span style="color:#FFA87D;">fine</span><br>
            <span style="color:#FFA87D; font-size:0.7rem;">還好</span> <span style="color:#88C0AE; font-size:0.7rem;">Fine</span>
          </div>
        </div>
        <div class="hero-titles">
          <!-- 1. Fits cleanly on one line on mobile -->
          <h1>全港21日心情日記挑戰</h1>
          <!-- 4. Subheading with "|" -->
          <div class="subtitle">
            <span class="nw">香港大學香港賽馬會防止自殺研究中心</span>
            <span class="nw">(HKU CSRP)</span> | <span class="nw">I'm Fine</span>
          </div>
        </div>
      </div>

      <!-- 1. Revised caption with clean phrase grouping -->
      <p class="hero-desc">
        每日花兩分鐘喺 <strong class="nw">I'm Fine</strong> 揀個 <span class="nw">Emoji</span>，寫低至少 <strong class="nw">25 字真實心情</strong>，陪自己養成照顧情緒嘅習慣，累積 <span class="nw">7 / 14 / 21 日</span>，有機會拎走<span class="nw">限定紀念品</span>、<span class="nw">壽司郎現金券</span>同 <span class="nw">Apple iPad</span>！
      </p>

      <!-- How to join (3 steps, Step 3 updated) -->
      <section id="rules" class="timeline-card">
        <h2 class="hand" style="margin-bottom:8px;">
          <span class="nw">點樣參加？</span>
          <span class="doodle nw">日記內容完全保密，唔會公開！</span>
        </h2>
        <div class="tl-item">
          <div class="tl-step">Step 01</div>
          <div class="tl-content">
            <strong>每日去 <span class="nw">I'm Fine</span>「寫心情」</strong>
            <p>揀返當下心情狀態，自由寫低至少 <span class="nw">25 字</span>真實感受（每日上限計 <span class="nw">1 篇</span>）。</p>
          </div>
        </div>
        <div class="tl-item">
          <div class="tl-step">Step 02</div>
          <div class="tl-content">
            <strong>累積達標 <span class="nw">7 / 14 / 21 日</span></strong>
            <p>唔怕中途漏咗一日，只要喺活動期內累積寫滿對應日數就達標！</p>
          </div>
        </div>
        <!-- 3. New Step 3 -->
        <div class="tl-item">
          <div class="tl-step">Step 03</div>
          <div class="tl-content">
            <strong>畫低今日心情，上 <span class="nw">Threads</span> 贏 <span class="nw">iPad</span>！</strong>
            <p>寫滿 <span class="nw">21 日</span>後，喺下面畫板畫低今日嘅心情並儲圖，放上 <span class="nw">Threads</span> 並 <span class="nw">Tag @imfine.hk</span>，獲得最多 <span class="nw">Like</span> 嘅 <span class="nw">N 位</span>參加者即可贏走 <span class="nw">Apple iPad</span>！</p>
          </div>
        </div>
      </section>

      <div class="cta-row">
        <a href="https://dev.imfine.hk/zh-HK/mood-journal" target="_blank" rel="noopener noreferrer" class="btn btn-primary">
          ✍️ 立即去 I'm Fine 寫心情 →
        </a>
        <a href="#rewards" class="btn btn-secondary">🎁 睇 7 / 14 / 21 日獎賞</a>
      </div>
    </header>

    <!-- Rewards Sticky Notes -->
    <section id="rewards">
      <h2 class="hand">
        <span class="nw">三階梯獎賞</span>
        <span class="doodle nw">（寫得越多，獎品越豐富！）</span>
      </h2>
      <div class="notes-grid">
        <div class="note">
          <h3 class="hand">Day 7｜起步期</h3>
          <p>累積寫滿 <span class="nw">7 篇</span>日記（每篇 <span class="nw">≥ 25 字</span>）＋ 於 <span class="nw">IG / Threads</span> 轉發 <code class="nw">@imfine.hk</code> 海報。</p>
          <p><strong>🎁「<span class="nw">I'm Fine</span>」限定紀念品</strong></p>
          <span class="note-tag">★ 人人有份！</span>
        </div>
        <div class="note">
          <h3 class="hand">Day 14｜進階階段</h3>
          <p>累積寫滿 <span class="nw">14 篇</span>心情日記（每篇 <span class="nw">≥ 25 字</span>）。</p>
          <p><strong>🍣 <span class="nw">壽司郎／三哥現金券</span></strong></p>
          <span class="note-tag">★ 頭 200 位先到先得！</span>
        </div>
        <div class="note">
          <h3 class="hand">Day 21｜終極大獎</h3>
          <p>累積寫滿 <span class="nw">21 篇</span>日記 ＋ 喺下面畫板畫低今日心情，放上 <span class="nw">Threads</span> 並 <span class="nw">Tag <code class="nw">@imfine.hk</code></span>，最多 <span class="nw">Like</span> 嘅 <span class="nw">N 位</span>得獎！</p>
          <p><strong>📱 <span class="nw">Apple iPad</span>（價值 <span class="nw">$3,599</span>）</strong></p>
          <span class="note-tag">★ 完成 21 日習慣養成！</span>
        </div>
      </div>
    </section>

    <!-- 5. Poster Kit section removed as requested -->

    <!-- 6 & 7. Mood Drawing Board (With Eraser + 3-Logo Bottom-Right Export) -->
    <section class="draw-section" id="drawBoardSection">
      <h2 class="hand" style="margin-bottom:6px;">畫低你今日嘅心情～</h2>
      <p class="subtitle" style="margin-bottom:14px;">畫完即刻儲低（右下角會自動印上活動 <span class="nw">Logo</span>），放上 <span class="nw">Threads</span> 並 <span class="nw">Tag @imfine.hk</span> 參加終極大獎！</p>
      <div class="draw-tools">
        <div class="colors">
          <div class="swatch active" style="background:#26463E" onclick="setColor('#26463E', this)" title="深綠"></div>
          <div class="swatch" style="background:#2B59C3" onclick="setColor('#2B59C3', this)" title="藍色"></div>
          <div class="swatch" style="background:#E86F51" onclick="setColor('#E86F51', this)" title="橙紅"></div>
          <div class="swatch" style="background:#F4A261" onclick="setColor('#F4A261', this)" title="暖黃"></div>
          <div class="swatch" style="background:#2A9D8F" onclick="setColor('#2A9D8F', this)" title="薄荷綠"></div>
          <!-- 6. Eraser button -->
          <button id="eraserBtn" class="mini-btn" onclick="toggleEraser()">🧹 擦膠</button>
        </div>
        <div style="display:flex; gap:6px; flex-wrap:wrap;">
          <button class="mini-btn" onclick="clearBoard()">🗑️ 清空</button>
          <button class="mini-btn" onclick="saveBoard()">💾 儲低幅畫</button>
        </div>
      </div>
      <canvas id="moodBoard"></canvas>
    </section>

    <!-- Footer -->
    <footer>
      <div>
        <strong><span class="nw">I'm Fine</span> 一站式青年情緒支援搜尋平台</strong><br>
        主辦：<span class="nw">香港大學香港賽馬會防止自殺研究中心</span> <span class="nw">(HKU CSRP)</span>
      </div>
      <div class="nw">
        IG / Threads：@imfine.hk ｜ 小紅書：@imfinehk
      </div>
    </footer>
  </main>

  <!-- Floating Urgent Support Button -->
  <a href="https://dev.imfine.hk/zh-HK/resources" target="_blank" rel="noopener noreferrer" class="urgent-btn">
    🆘 緊急支援
  </a>

  <div id="toast"></div>

  <script>
    // --- Real-Time Hong Kong Clock ---
    let forceNight = false;
    function getHKHour() {
      const hkStr = new Date().toLocaleString('en-US', { timeZone: 'Asia/Hong_Kong', hour12: false });
      return parseInt(hkStr.split(',')[1].trim().split(':')[0], 10);
    }
    function isNightTime() {
      const h = getHKHour();
      return forceNight || h >= 22 || h < 6;
    }
    function updateClock() {
      const nowHK = new Date().toLocaleTimeString('en-GB', { timeZone: 'Asia/Hong_Kong', hour12: false });
      document.getElementById('hkClock').textContent = nowHK;
      const night = isNightTime();
      document.getElementById('lightStatus').textContent = night ? 'lights off 🌙' : 'lights on';
      document.getElementById('liveDot').classList.toggle('night', night);
    }
    setInterval(updateClock, 1000);
    updateClock();

    // --- Smooth Physics-Driven Stickman ---
    const smContainer = document.getElementById('stickman-container');
    const smInner = document.getElementById('stickman-inner');
    const smSvg = document.getElementById('stickman-svg');
    const smBubble = document.getElementById('stickman-bubble');
    const smLabel = document.getElementById('stickman-label');

    const selfCareQuotes = [
      "今日辛苦你喇，飲啖水先～ 💧",
      "6-7!! 放鬆下雙膊頭先，唔使太緊張 ✌️",
      "唔開心係好正常嘅，畀自己唞一陣啦 🌱",
      "寫低 25 隻字，其實好快就搞掂！✍️",
      "你嘅感受值得被看見，I'm Fine 陪住你 💛"
    ];

    const svgs = {
      sleepBar: `<svg class="anim-sleep" width="68" height="40" viewBox="0 0 68 40" fill="none" stroke="#2B59C3" stroke-width="2.2" stroke-linecap="round">
        <circle cx="14" cy="26" r="6"/><path d="M11 26 q1.5 1.5 3 0 M15 26 q1.5 1.5 3 0" stroke-width="1.3"/>
        <line x1="20" y1="27" x2="46" y2="27"/>
        <line x1="46" y1="27" x2="56" y2="22"/><line x1="46" y1="27" x2="57" y2="31"/>
        <path d="M46 6 a6 6 0 1 0 6 8 a5 5 0 1 1 -6 -8z" stroke-width="1.8"/>
        <text x="23" y="16" fill="#2B59C3" stroke="none" font-size="10" font-family="sans-serif">Zzz</text>
      </svg>`,
      wave: `<svg class="anim-float" width="56" height="68" viewBox="0 0 56 68" fill="none" stroke="#2B59C3" stroke-width="2.4" stroke-linecap="round">
        <circle cx="28" cy="14" r="8"/><line x1="28" y1="22" x2="28" y2="44"/>
        <line x1="28" y1="28" x2="14" y2="38"/><line x1="28" y1="28" x2="44" y2="16"/>
        <line x1="28" y1="44" x2="18" y2="62"/><line x1="28" y1="44" x2="38" y2="62"/>
      </svg>`,
      walk1: `<svg width="56" height="68" viewBox="0 0 56 68" fill="none" stroke="#2B59C3" stroke-width="2.4" stroke-linecap="round">
        <circle cx="28" cy="14" r="8"/><line x1="28" y1="22" x2="28" y2="44"/>
        <line x1="28" y1="28" x2="16" y2="36"/><line x1="28" y1="28" x2="40" y2="36"/>
        <line x1="28" y1="44" x2="16" y2="60"/><line x1="28" y1="44" x2="38" y2="58"/>
      </svg>`,
      walk2: `<svg width="56" height="68" viewBox="0 0 56 68" fill="none" stroke="#2B59C3" stroke-width="2.4" stroke-linecap="round">
        <circle cx="28" cy="14" r="8"/><line x1="28" y1="22" x2="28" y2="44"/>
        <line x1="28" y1="28" x2="18" y2="22"/><line x1="28" y1="28" x2="38" y2="38"/>
        <line x1="28" y1="44" x2="22" y2="62"/><line x1="28" y1="44" x2="34" y2="62"/>
      </svg>`,
      pose67: `<svg class="anim-float" width="64" height="70" viewBox="0 0 64 70" fill="none" stroke="#2B59C3" stroke-width="2.4" stroke-linecap="round">
        <circle cx="32" cy="16" r="8"/><line x1="32" y1="24" x2="32" y2="46"/>
        <polyline points="32,30 16,34 12,24"/><polyline points="32,30 48,34 52,20"/>
        <line x1="32" y1="46" x2="22" y2="64"/><line x1="32" y1="46" x2="42" y2="64"/>
        <text x="4" y="18" fill="#E86F51" stroke="none" font-size="12" font-weight="bold">6</text>
        <text x="50" y="16" fill="#E86F51" stroke="none" font-size="12" font-weight="bold">7!</text>
      </svg>`,
      heart: `<svg class="anim-float" width="56" height="68" viewBox="0 0 56 68" fill="none" stroke="#2B59C3" stroke-width="2.4" stroke-linecap="round">
        <circle cx="28" cy="16" r="8"/><line x1="28" y1="24" x2="28" y2="46"/>
        <polyline points="28,30 14,18 22,8"/><polyline points="28,30 42,18 34,8"/>
        <line x1="28" y1="46" x2="20" y2="62"/><line x1="28" y1="46" x2="36" y2="62"/>
        <text x="22" y="10" fill="#E86F51" stroke="none" font-size="11">❤️</text>
      </svg>`,
      stretch: `<svg class="anim-float" width="56" height="68" viewBox="0 0 56 68" fill="none" stroke="#2B59C3" stroke-width="2.4" stroke-linecap="round">
        <circle cx="28" cy="16" r="8"/><line x1="28" y1="24" x2="28" y2="46"/>
        <line x1="28" y1="28" x2="12" y2="12"/><line x1="28" y1="28" x2="44" y2="12"/>
        <line x1="28" y1="46" x2="20" y2="62"/><line x1="28" y1="46" x2="36" y2="62"/>
      </svg>`
    };

    let currentY = 4, targetY = 4, currentTilt = 0;
    let lastScrollY = window.scrollY;
    let isPoked = false, currentPoseKey = '', poseIndex = 0;
    let walkFrame = 0, lastWalkTime = 0;
    let bubbleTimer, pokeResetTimer;

    function setStickmanPose(key) {
      if (currentPoseKey === key) return;
      currentPoseKey = key;
      smSvg.innerHTML = svgs[key];
    }

    function animateStickman(now) {
      const sy = window.scrollY;
      const scrollVel = sy - lastScrollY;
      lastScrollY = sy;

      const maxScroll = Math.max(1, document.documentElement.scrollHeight - window.innerHeight);
      const scrollRatio = Math.min(1, sy / maxScroll);

      if (sy <= 15) {
        targetY = 4;
      } else {
        const minVH = window.innerHeight * 0.18;
        const maxVH = window.innerHeight * 0.58;
        targetY = minVH + (maxVH - minVH) * scrollRatio;
      }

      const dy = targetY - currentY;
      currentY += dy * 0.10;
      const targetTilt = Math.max(-10, Math.min(10, dy * 0.14));
      currentTilt += (targetTilt - currentTilt) * 0.15;

      smContainer.style.transform = `translate3d(0, ${currentY.toFixed(2)}px, 0) rotate(${currentTilt.toFixed(2)}deg)`;

      if (!isPoked) {
        if (isNightTime()) {
          setStickmanPose('sleepBar');
          smLabel.textContent = "瞓緊覺 Zzz";
        } else if (sy <= 15 && Math.abs(dy) < 2) {
          setStickmanPose('sleepBar');
          smLabel.textContent = "撳我！";
        } else if (Math.abs(dy) > 3.5 || Math.abs(scrollVel) > 2) {
          if (now - lastWalkTime > 150) {
            walkFrame = 1 - walkFrame;
            lastWalkTime = now;
          }
          setStickmanPose(walkFrame ? 'walk1' : 'walk2');
          smLabel.textContent = "跟緊你～";
        } else {
          setStickmanPose('wave');
          smLabel.textContent = "撳我！";
        }
      }
      requestAnimationFrame(animateStickman);
    }
    requestAnimationFrame(animateStickman);

    function pokeStickman() {
      clearTimeout(bubbleTimer);
      clearTimeout(pokeResetTimer);
      isPoked = true;

      smInner.classList.remove('pop');
      void smInner.offsetWidth;
      smInner.classList.add('pop');
      setTimeout(() => smInner.classList.remove('pop'), 220);

      if (isNightTime()) {
        setStickmanPose('wave');
        smBubble.textContent = "咁夜仲未瞓呀？瞓唔著唔緊要，想搵人傾計的話，I'm Fine 24/7 喺度陪你 🌙";
      } else {
        const poses = ['pose67', 'heart', 'stretch', 'wave'];
        const chosen = poses[poseIndex % poses.length];
        setStickmanPose(chosen);
        smBubble.textContent = chosen === 'pose67'
          ? "6-7!! 放鬆下雙膊頭先，唔使太緊張 ✌️"
          : selfCareQuotes[poseIndex % selfCareQuotes.length];
        poseIndex++;
      }

      smBubble.classList.add('show');
      bubbleTimer = setTimeout(() => smBubble.classList.remove('show'), 3500);
      pokeResetTimer = setTimeout(() => { isPoked = false; }, 3800);
    }

    function toggleNightDemo() {
      forceNight = !forceNight;
      isPoked = false;
      updateClock();
      showToast(forceNight ? "已切換至夜晚模式：撳 Stickman 試下深夜彩蛋！" : "已返回日間模式");
    }

    function showToast(msg) {
      const t = document.getElementById('toast');
      t.textContent = msg;
      t.classList.add('show');
      setTimeout(() => t.classList.remove('show'), 2300);
    }

    // --- 6 & 7. Drawing Board + Eraser + 3-Logo Bottom-Right Export ---
    const canvas = document.getElementById('moodBoard');
    const ctx = canvas.getContext('2d');
    const BOARD_BG = '#FFFDF9';
    let drawing = false;
    let strokeColor = '#26463E';
    let isErasing = false;
    let lastCanvasWidth = 0;

    function initCanvas(force = false) {
      const rect = canvas.getBoundingClientRect();
      // Prevent mobile address bar scroll from wiping user's drawing
      if (!force && Math.abs(rect.width - lastCanvasWidth) < 2) return;
      lastCanvasWidth = rect.width;
      canvas.width = rect.width;
      canvas.height = rect.height;
      ctx.fillStyle = BOARD_BG;
      ctx.fillRect(0, 0, canvas.width, canvas.height);
    }
    window.addEventListener('resize', () => initCanvas(false));
    initCanvas(true);

    function getPos(e) {
      const rect = canvas.getBoundingClientRect();
      const clientX = e.touches ? e.touches[0].clientX : e.clientX;
      const clientY = e.touches ? e.touches[0].clientY : e.clientY;
      return { x: clientX - rect.left, y: clientY - rect.top };
    }
    function startDraw(e) {
      drawing = true;
      const p = getPos(e);
      ctx.beginPath();
      ctx.moveTo(p.x, p.y);
    }
    function draw(e) {
      if (!drawing) return;
      e.preventDefault();
      const p = getPos(e);
      ctx.lineTo(p.x, p.y);
      ctx.strokeStyle = isErasing ? BOARD_BG : strokeColor;
      ctx.lineWidth = isErasing ? 18 : 3;
      ctx.lineCap = 'round';
      ctx.lineJoin = 'round';
      ctx.stroke();
    }
    function stopDraw() { drawing = false; }

    canvas.addEventListener('mousedown', startDraw);
    canvas.addEventListener('mousemove', draw);
    window.addEventListener('mouseup', stopDraw);
    canvas.addEventListener('touchstart', startDraw, { passive: false });
    canvas.addEventListener('touchmove', draw, { passive: false });
    canvas.addEventListener('touchend', stopDraw);

    function setColor(c, el) {
      isErasing = false;
      strokeColor = c;
      document.getElementById('eraserBtn').classList.remove('active');
      document.querySelectorAll('.swatch').forEach(s => s.classList.remove('active'));
      el.classList.add('active');
    }

    function toggleEraser() {
      isErasing = !isErasing;
      const btn = document.getElementById('eraserBtn');
      btn.classList.toggle('active', isErasing);
      if (isErasing) {
        document.querySelectorAll('.swatch').forEach(s => s.classList.remove('active'));
        showToast('已切換至擦膠模式');
      }
    }

    function clearBoard() {
      ctx.fillStyle = BOARD_BG;
      ctx.fillRect(0, 0, canvas.width, canvas.height);
    }

    function drawFallbackWatermark(c, w, h) {
      c.save();
      c.textAlign = 'right';
      c.font = 'bold 11px "Noto Sans TC", sans-serif';
      c.fillStyle = 'rgba(38, 70, 62, 0.72)';
      c.fillText("HKU CSRP  |  HKEX Foundation  |  還好 i'm Fine", w - 12, h - 10);
      c.restore();
    }

    function saveBoard() {
      const out = document.createElement('canvas');
      out.width = canvas.width;
      out.height = canvas.height;
      const octx = out.getContext('2d');
      octx.drawImage(canvas, 0, 0);

      // 7. Draw all 3 logos neatly at bottom-right corner
      const logoItems = [
        { el: document.getElementById('exportLogoCsrp'), h: 24, blend: 'source-over' },
        { el: document.getElementById('exportLogoHkex'), h: 24, blend: 'source-over' },
        { el: document.getElementById('exportLogoImfine'), h: 36, blend: 'multiply' }
      ].filter(item => item.el && item.el.complete && item.el.naturalWidth > 0);

      let dataUrl = null;
      if (logoItems.length > 0) {
        try {
          const padRight = 10;
          const padBottom = 8;
          const gap = 8;
          // Draw from right to left so they align cleanly to the bottom-right corner
          let cursorX = out.width - padRight;
          for (let i = logoItems.length - 1; i >= 0; i--) {
            const { el, h, blend } = logoItems[i];
            const w = h * (el.naturalWidth / el.naturalHeight);
            cursorX -= w;
            const y = out.height - padBottom - h;
            octx.save();
            octx.globalCompositeOperation = blend;
            octx.drawImage(el, cursorX, y, w, h);
            octx.restore();
            cursorX -= gap;
          }
          dataUrl = out.toDataURL('image/png');
        } catch (err) {
          // Local file:// CORS fallback
          octx.drawImage(canvas, 0, 0);
          drawFallbackWatermark(octx, out.width, out.height);
          dataUrl = out.toDataURL('image/png');
        }
      } else {
        drawFallbackWatermark(octx, out.width, out.height);
        dataUrl = out.toDataURL('image/png');
      }

      const link = document.createElement('a');
      link.download = 'imfine-mood-doodle.png';
      link.href = dataUrl;
      link.click();
      showToast('已儲存你的心情塗鴉（連右下角 3 個 Logo）！');
    }
  </script>
</body>
</html>
