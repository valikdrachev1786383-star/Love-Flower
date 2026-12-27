<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Роза-комплимент</title>

  <style>
    :root {
      --pink: #ffb0c5;
      --rose: #da2854;
      --dark: #120b16;
    }

    * {
      box-sizing: border-box;
    }

    body {
      min-height: 100vh;
      margin: 0;
      overflow: hidden;
      display: grid;
      place-items: center;
      color: #fff1f4;
      font-family: Georgia, "Times New Roman", serif;
      background:
        radial-gradient(ellipse at 50% 40%, #472034 0, transparent 42%),
        radial-gradient(ellipse at 50% 100%, #172c25 0, transparent 45%),
        var(--dark);
    }

    .stars {
      position: fixed;
      inset: 0;
      pointer-events: none;
      opacity: .65;
      background-image:
        radial-gradient(2px 2px at 15% 18%, #fff 45%, transparent 60%),
        radial-gradient(1px 1px at 29% 67%, #ffd7e1 45%, transparent 60%),
        radial-gradient(2px 2px at 80% 23%, #fff 45%, transparent 60%),
        radial-gradient(1px 1px at 72% 76%, #ffe2e9 45%, transparent 60%),
        radial-gradient(2px 2px at 91% 57%, #fff 45%, transparent 60%),
        radial-gradient(1px 1px at 45% 32%, #ffd7e1 45%, transparent 60%);
      background-size: 330px 300px;
      animation: starsTwinkle 4s ease-in-out infinite alternate;
    }

    .scene {
      position: relative;
      z-index: 1;
      width: min(94vw, 650px);
      text-align: center;
    }

    .subtitle {
      margin: 0 0 8px;
      color: #e9a1b3;
      font: 12px Arial, sans-serif;
      letter-spacing: .38em;
      text-transform: uppercase;
      animation: fadeIn 1.2s .3s both;
    }

    h1 {
      margin: 0;
      color: #fff0f4;
      font-size: clamp(27px, 5vw, 43px);
      font-weight: normal;
      text-shadow: 0 0 22px #ff588566;
      animation: fadeIn 1.2s .6s both;
    }

    h1 span {
      color: #ff9db6;
      font-style: italic;
    }

    .flower-area {
      position: relative;
      width: min(100%, 610px);
      margin: -4px auto 0;
    }

    .flower-glow {
      position: absolute;
      z-index: -1;
      top: 33%;
      left: 50%;
      width: 55%;
      aspect-ratio: 1;
      border-radius: 50%;
      background: #ff164f;
      filter: blur(75px);
      opacity: .2;
      transform: translate(-50%, -50%);
      animation: glow 4s ease-in-out infinite alternate;
    }

    svg {
      display: block;
      width: 100%;
      height: auto;
      overflow: visible;
    }

    /* Стебель и листья слегка покачиваются */
    .plant {
      transform-box: view-box;
      transform-origin: 50% 90%;
      animation: sway 5s ease-in-out infinite;
    }

    /* Вся головка розы раскрывается и затем закрывается */
    .blossom {
      transform-box: view-box;
      transform-origin: 50% 36%;
      transform: scale(.035);
      opacity: 0;
      transition:
        transform 2.4s cubic-bezier(.2, .8, .2, 1),
        opacity 1.1s ease;
    }

    .scene.open .blossom {
      transform: scale(1);
      opacity: 1;
    }

    .bud {
      opacity: 1;
      transform: scale(1);
      transform-box: view-box;
      transform-origin: 50% 36%;
      transition: opacity .7s ease, transform 1s ease;
    }

    .scene.open .bud {
      opacity: 0;
      transform: scale(.5);
    }

    .scene.closed .blossom {
      transform: scale(.035);
      opacity: 0;
      transition:
        transform 2s cubic-bezier(.6, 0, .8, .3),
        opacity 1.5s ease;
    }

    .scene.closed .bud {
      opacity: 1;
      transform: scale(1);
      transition-delay: .65s;
    }

    /* Комплименты появляются по одному поверх раскрытой розы */
    .compliment-box {
      position: absolute;
      top: 34%;
      left: 50%;
      z-index: 2;
      width: min(76%, 390px);
      min-height: 76px;
      display: grid;
      place-items: center;
      padding: 12px 18px;
      border: 1px solid #ffd4df55;
      border-radius: 50%;
      background: radial-gradient(ellipse, #4e1027bb, #5a102255 68%, transparent 100%);
      opacity: 0;
       transform: translate(-50%, -50%) scale(.75);
      transition: opacity .8s ease, transform .8s ease;
      pointer-events: none;
    }

    .scene.open .compliment-box {
      opacity: 1;
      transform: translate(-50%, -50%) scale(1);
      transition-delay: 1.5s;
    }

    .scene.closed .compliment-box {
      opacity: 0;
      transform: translate(-50%, -50%) scale(.7);
      transition-delay: 0s;
    }

    .compliment {
      position: absolute;
      width: 100%;
      padding: 0 12px;
      color: #fff0f4;
      font-size: clamp(17px, 3.5vw, 25px);
      line-height: 1.35;
      text-shadow:
        0 0 7px #ffb4c8,
        0 0 20px #ff4273,
        0 0 35px #ff164f;
      opacity: 0;
      transform: translateY(8px);
      transition: opacity .8s ease, transform .8s ease;
    }

    .compliment.visible {
      opacity: 1;
      transform: translateY(0);
      animation: shimmer 2.2s ease-in-out infinite;
    }

    .caption {
      margin: -22px 0 0;
      color: #d7a2af;
      font-size: 14px;
      letter-spacing: .12em;
      animation: fadeIn 1.2s 1s both;
    }

    .caption::before,
    .caption::after {
      display: inline-block;
      width: 25px;
      height: 1px;
      margin: 0 11px 5px;
      background: #a45468;
      content: "";
    }

    .falling-petal {
      position: fixed;
      z-index: 3;
      top: -35px;
      width: 15px;
      height: 23px;
      border-radius: 100% 0 100% 0;
      background: linear-gradient(135deg, #ffc1d0, #c51949 75%);
      opacity: .8;
      pointer-events: none;
      animation: fall linear forwards;
    }

    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(8px); }
      to { opacity: 1; transform: translateY(0); }
    }

    @keyframes starsTwinkle {
      from { opacity: .3; }
      to { opacity: .8; }
    }

    @keyframes glow {
      from { opacity: .13; transform: translate(-50%, -50%) scale(.9); }
      to { opacity: .26; transform: translate(-50%, -50%) scale(1.12); }
    }

    @keyframes sway {
      0%, 100% { transform: rotate(-1deg); }
      50% { transform: rotate(1deg); }
    }

    @keyframes shimmer {
      0%, 100% {
        text-shadow: 0 0 7px #ffb4c8, 0 0 18px #ff4273;
      }
      50% {
        text-shadow: 0 0 11px #fff, 0 0 25px #ff75a0, 0 0 38px #ff164f;
      }
    }

    @keyframes fall {
      0% {
        transform: translate(0, -30px) rotate(0deg);
        opacity: 0;
      }
      10% { opacity: .8; }
      100% {
        transform: translate(var(--drift), 110vh) rotate(650deg);
        opacity: 0;
      }
    }

    @media (max-height: 700px) {
      .scene { width: min(82vw, 470px); }
      h1 { font-size: clamp(24px, 4vw, 34px); }
    }

    @media (prefers-reduced-motion: reduce) {
      *, *::before, *::after {
        animation-duration: .01ms !important;
        animation-iteration-count: 1 !important;
      }
    }
  </style>
</head>

<body>
  <div class="stars"></div>

  <main class="scene" id="scene">
    <p class="subtitle">для самой прекрасной</p>
    <h1>Ты — <span>чудо</span></h1>

    <div class="flower-area">
      <div class="flower-glow"></div>

      <div class="compliment-box" id="complimentBox" aria-live="polite">
        <div class="compliment"></div>
      </div>

      <svg viewBox="0 0 700 760" role="img" aria-label="Раскрывающаяся красная роза">
        <defs>
          <linearGradient id="stem" x1="0" y1="0" x2="1" y2="0">
            <stop offset="0" stop-color="#173a29"/>
            <stop offset=".5" stop-color="#73ad63"/>
            <stop offset="1" stop-color="#1b442d"/>
          </linearGradient>

          <linearGradient id="leaf" x1="0" y1="0" x2="1" y2="1">
            <stop offset="0" stop-color="#b4d77b"/>
            <stop offset=".45" stop-color="#478553"/>
            <stop offset="1" stop-color="#173b2a"/>
          </linearGradient>

          <linearGradient id="petalOuter" x1=".1" y1="0" x2=".9" y2="1">
            <stop offset="0" stop-color="#ffb6c5"/>
            <stop offset=".24" stop-color="#f2486e"/>
             <stop offset=".65" stop-color="#c31443"/>
            <stop offset="1" stop-color="#720c32"/>
          </linearGradient>

          <linearGradient id="petalInner" x1="0" y1="0" x2="1" y2="1">
            <stop offset="0" stop-color="#ffe0e4"/>
            <stop offset=".32" stop-color="#ff7b98"/>
            <stop offset=".75" stop-color="#dc174e"/>
            <stop offset="1" stop-color="#790c34"/>
          </linearGradient>

          <radialGradient id="heart" cx=".35" cy=".25" r=".8">
            <stop offset="0" stop-color="#ffd5dd"/>
            <stop offset=".35" stop-color="#f23161"/>
            <stop offset="1" stop-color="#700a31"/>
          </radialGradient>

          <filter id="shadow" x="-40%" y="-40%" width="180%" height="180%">
            <feGaussianBlur in="SourceAlpha" stdDeviation="6"/>
            <feOffset dy="7"/>
            <feComponentTransfer>
              <feFuncA type="linear" slope=".35"/>
            </feComponentTransfer>
            <feMerge>
              <feMergeNode/>
              <feMergeNode in="SourceGraphic"/>
            </feMerge>
          </filter>

          <path id="petal"
            d="M0 0
               C-30 -20 -79 -66 -75 -117
               C-72 -163 -31 -180 -4 -148
               C10 -183 55 -166 68 -128
               C85 -79 42 -25 0 0Z"/>

          <path id="leafShape"
            d="M0 0
               C30 -48 83 -70 120 -48
               C101 -8 52 18 0 0Z"/>
        </defs>

        <g class="plant">
          <!-- Стебель -->
          <path d="M350 690 C371 611 337 542 361 466
                   C384 400 386 351 365 315"
                fill="none" stroke="#10291e" stroke-width="23"
                stroke-linecap="round"/>
          <path d="M350 690 C371 611 337 542 361 466
                   C384 400 386 351 365 315"
                fill="none" stroke="url(#stem)" stroke-width="14"
                stroke-linecap="round"/>

          <!-- Шипы -->
          <path d="M359 589l-22-19q25 2 24 19
                   M362 514l22-20q-4 23-22 20
                   M374 431l-21-18q25 2 22 18"
                fill="#a9c96d" stroke="#315d37" stroke-width="2"/>

          <!-- Листья и прожилки -->
          <g>
            <use href="#leafShape" transform="translate(356 595) rotate(195) scale(1.08)"
                 fill="url(#leaf)" stroke="#173e2b" stroke-width="3"/>
            <path d="M354 594Q305 571 266 544M322 578l-6-22M300 567l-11-18"
                  fill="none" stroke="#c3dd85" stroke-width="2.5" opacity=".75"/>
          </g>

          <g>
            <use href="#leafShape" transform="translate(363 539) rotate(-22) scale(.9)"
                 fill="url(#leaf)" stroke="#173e2b" stroke-width="3"/>
            <path d="M363 539Q410 512 457 492M394 526l7-20M415 516l13-18"
                  fill="none" stroke="#c3dd85" stroke-width="2.5" opacity=".75"/>
          </g>

          <!-- Закрытый бутон, виден до раскрытия и после закрытия -->
          <g class="bud">
            <path d="M365 383
                     C327 354 328 305 351 266
                     C362 244 380 244 393 267
                     C416 307 409 356 365 383Z"
                  fill="url(#petalOuter)" stroke="#791136" stroke-width="4"/>
            <path d="M365 378C344 345 350 303 370 270
                     C388 309 389 349 365 378Z"
                  fill="url(#petalInner)" opacity=".9"/>
            <path d="M343 355l-22-31 31 13M388 355l24-31-33 13"
                  fill="#43804b" stroke="#285333" stroke-width="4"
                  stroke-linejoin="round"/>
          </g>

          <!-- Раскрытая многослойная роза -->
          <g class="blossom" filter="url(#shadow)">
            <!-- Нижний зелёный чашелистик -->
            <path d="M365 381
                     C330 364 306 340 307 306
                     L337 321 339 286 365 310
                     391 285 392 321 423 304
                     C425 343 402 366 365 381Z"
                  fill="#39794a" stroke="#204e36" stroke-width="4"/>

            <!-- Большие внешние лепестки -->
             <g fill="url(#petalOuter)" stroke="#861239" stroke-width="3">
              <use href="#petal" transform="translate(365 326) rotate(-90) scale(1.22)"/>
              <use href="#petal" transform="translate(365 326) rotate(-30) scale(1.22)"/>
              <use href="#petal" transform="translate(365 326) rotate(30) scale(1.22)"/>
              <use href="#petal" transform="translate(365 326) rotate(90) scale(1.22)"/>
              <use href="#petal" transform="translate(365 326) rotate(150) scale(1.22)"/>
              <use href="#petal" transform="translate(365 326) rotate(210) scale(1.22)"/>
            </g>

            <!-- Средний слой лепестков -->
            <g fill="url(#petalInner)" stroke="#a71943" stroke-width="3">
              <use href="#petal" transform="translate(365 314) rotate(-58) scale(.89)"/>
              <use href="#petal" transform="translate(365 314) rotate(14) scale(.89)"/>
              <use href="#petal" transform="translate(365 314) rotate(86) scale(.89)"/>
              <use href="#petal" transform="translate(365 314) rotate(158) scale(.89)"/>
              <use href="#petal" transform="translate(365 314) rotate(230) scale(.89)"/>
            </g>

            <!-- Внутренние лепестки -->
            <g fill="url(#petalInner)" stroke="#a71943" stroke-width="3">
              <use href="#petal" transform="translate(365 304) rotate(-48) scale(.57)"/>
              <use href="#petal" transform="translate(365 304) rotate(42) scale(.57)"/>
              <use href="#petal" transform="translate(365 304) rotate(132) scale(.57)"/>
              <use href="#petal" transform="translate(365 304) rotate(222) scale(.57)"/>
            </g>

            <!-- Закрученная сердцевина -->
            <path d="M349 306
                     C328 286 341 252 365 245
                     C389 239 405 257 396 276
                     C390 289 373 288 367 278
                     C362 270 369 261 377 264
                     C385 266 383 274 378 276
                     C395 269 409 287 401 302
                     C392 322 369 326 350 314Z"
                  fill="url(#heart)" stroke="#831039" stroke-width="4"/>

            <!-- Блики на лепестках -->
            <path d="M289 270C306 232 333 216 354 220"
                  fill="none" stroke="#ffe0e6" stroke-width="7"
                  stroke-linecap="round" opacity=".55"/>
            <path d="M436 277C450 298 444 322 433 335"
                  fill="none" stroke="#ffd5df" stroke-width="5"
                  stroke-linecap="round" opacity=".45"/>

            <!-- Капельки росы -->
            <circle cx="296" cy="307" r="4" fill="#fff0f4"/>
            <circle cx="429" cy="347" r="3" fill="#fff0f4"/>
            <circle cx="322" cy="237" r="2.5" fill="#fff"/>
          </g>
        </g>
      </svg>
    </div>

    <p class="caption">и пусть этот миг будет только твоим</p>
  </main>

  <script>
    const scene = document.getElementById("scene");
    const compliment = document.querySelector(".compliment");

    const compliments = [
      "Ты невероятно прекрасна",
      "В тебе столько света",
      "Твоя улыбка украшает мир",
      "Ты — настоящее чудо",
      "С тобой всё становится теплее",
      "Ты прекрасна и неповторима"
    ];

    let complimentIndex = 0;
    let complimentTimer;

    function showNextCompliment() {
      compliment.classList.remove("visible");

      window.setTimeout(() => {
        compliment.textContent = compliments[complimentIndex];
        compliment.classList.add("visible");
        complimentIndex = (complimentIndex + 1) % compliments.length;
      }, 450);
    }

    // Роза начинает раскрываться после загрузки страницы
    window.setTimeout(() => {
      scene.classList.add("open");
      showNextCompliment();
      complimentTimer = window.setInterval(showNextCompliment, 2600);

      // Ждём окончания раскрытия, затем держим розу открытой 15 секунд
      window.setTimeout(() => {
        window.clearInterval(complimentTimer);
        scene.classList.remove("open");
        scene.classList.add("closed");
        }, 2400 + 15000);
    }, 500);

    // Лепестки плавно пролетают на фоне
    function createFallingPetal() {
      const petal = document.createElement("div");
      const duration = 7 + Math.random() * 6;

      petal.className = "falling-petal";
      petal.style.left = `${Math.random() * window.innerWidth}px`;
      petal.style.animationDuration = `${duration}s`;
      petal.style.setProperty("--drift", `${(Math.random() - 0.5) * 240}px`);
      petal.style.transform = `scale(${0.6 + Math.random() * 0.8})`;

      document.body.appendChild(petal);
      window.setTimeout(() => petal.remove(), duration * 1000);
    }

    window.setInterval(createFallingPetal, 900);
  </script>
</body>
</html>
