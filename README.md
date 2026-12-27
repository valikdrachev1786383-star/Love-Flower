[27.12.2026 18:26] ChatGPT | Nano Banana | Seedance: <!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Роза для тебя</title>

  <style>
    :root {
      --night: #080811;
      --pink: #ffb6c9;
      --red: #c30e3b;
      --green: #316b48;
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
      color: #fff1f5;
      font-family: Georgia, "Times New Roman", serif;
      background:
        radial-gradient(ellipse at 50% 40%, #28101f 0%, transparent 48%),
        radial-gradient(ellipse at 50% 100%, #101d19 0%, transparent 45%),
        var(--night);
    }

    /* Мерцающие огоньки на фоне */
    .stars,
    .stars::before,
    .stars::after {
      position: fixed;
      inset: 0;
      pointer-events: none;
      content: "";
      background-repeat: repeat;
    }

    .stars {
      opacity: 0.5;
      background-image:
        radial-gradient(2px 2px at 12% 20%, #ffe5ed 50%, transparent 60%),
        radial-gradient(1px 1px at 72% 14%, #ffd0df 50%, transparent 60%),
        radial-gradient(2px 2px at 88% 48%, #fff 50%, transparent 60%),
        radial-gradient(1px 1px at 22% 66%, #ffd0df 50%, transparent 60%),
        radial-gradient(2px 2px at 66% 82%, #fff 50%, transparent 60%),
        radial-gradient(1px 1px at 42% 32%, #ffb3c9 50%, transparent 60%);
      background-size: 340px 320px;
      animation: twinkle 5s ease-in-out infinite alternate;
    }

    .stars::before {
      opacity: 0.45;
      background-image:
        radial-gradient(1px 1px at 30% 25%, #fff 50%, transparent 60%),
        radial-gradient(2px 2px at 58% 60%, #ffbfd1 50%, transparent 60%),
        radial-gradient(1px 1px at 82% 78%, #fff 50%, transparent 60%);
      background-size: 260px 280px;
      animation: twinkle 7s ease-in-out infinite alternate-reverse;
    }

    .scene {
      position: relative;
      z-index: 1;
      width: min(94vw, 760px);
      height: min(96vh, 900px);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      text-align: center;
    }

    .eyebrow {
      margin: 0 0 7px;
      color: #f4a4bb;
      font: 12px/1.4 Arial, sans-serif;
      letter-spacing: 0.42em;
      text-transform: uppercase;
      opacity: 0;
      animation: appear 1.2s 0.3s forwards;
    }

    h1 {
      z-index: 2;
      margin: 0;
      color: #fff0f4;
      font-size: clamp(27px, 5vw, 46px);
      font-weight: normal;
      text-shadow: 0 0 24px #ff477b88;
      opacity: 0;
      animation: appear 1.4s 0.65s forwards;
    }

    h1 span {
      color: #ff94b1;
      font-style: italic;
    }

    .flower-wrap {
      position: relative;
      width: min(100%, 650px);
      margin-top: -4px;
      filter: drop-shadow(0 20px 35px #0009);
    }

    .flower-glow {
      position: absolute;
      left: 50%;
      top: 31%;
      width: 58%;
      aspect-ratio: 1;
      border-radius: 50%;
      background: #ff174f;
      filter: blur(85px);
      opacity: 0.17;
      transform: translate(-50%, -50%);
      animation: glow 4s ease-in-out infinite alternate;
    }

    svg {
      position: relative;
      display: block;
      width: 100%;
      overflow: visible;
    }

    .plant {
      transform-box: fill-box;
      transform-origin: 50% 90%;
      animation: sway 5s ease-in-out infinite;
    }

    .petal {
      transform-box: fill-box;
      transform-origin: 50% 90%;
    }

    .outer-petal {
      animation: bloom 1.8s cubic-bezier(.2,.8,.2,1) both;
    }

    .middle-petal {
      animation: bloom 1.45s 0.2s cubic-bezier(.2,.8,.2,1) both;
    }

    .inner-petal {
      animation: bloom 1.2s 0.38s cubic-bezier(.2,.8,.2,1) both;
    }

    .leaf {
      transform-box: fill-box;
      transform-origin: 50% 100%;
      animation: leaf-sway 4s ease-in-out infinite alternate;
    }

    .caption {
      margin: -15px 0 0;
      color: #d9a5b1;
      font-size: 15px;
      letter-spacing: 0.12em;
[27.12.2026 18:26] ChatGPT | Nano Banana | Seedance:       opacity: 0;
      animation: appear 1s 1.5s forwards;
    }

    .caption::before,
    .caption::after {
      display: inline-block;
      width: 28px;
      height: 1px;
      margin: 0 12px 5px;
      background: #a45468;
      content: "";
    }

    .falling-petal {
      position: fixed;
      z-index: 3;
      top: -40px;
      width: 18px;
      height: 25px;
      border-radius: 100% 0 100% 0;
      background: linear-gradient(135deg, #ffb3c7, #bd1644 70%);
      opacity: 0.75;
      pointer-events: none;
      animation: fall linear forwards;
    }

    @keyframes appear {
      to { opacity: 1; }
    }

    @keyframes twinkle {
      from { opacity: 0.25; }
      to { opacity: 0.75; }
    }

    @keyframes glow {
      from { opacity: 0.12; transform: translate(-50%, -50%) scale(0.9); }
      to { opacity: 0.24; transform: translate(-50%, -50%) scale(1.12); }
    }

    @keyframes sway {
      0%, 100% { transform: rotate(-1.2deg); }
      50% { transform: rotate(1.2deg); }
    }

    @keyframes leaf-sway {
      from { rotate: -2deg; }
      to { rotate: 3deg; }
    }

    @keyframes bloom {
      from {
        opacity: 0;
        transform: scale(0.35) rotate(-9deg);
      }
      to {
        opacity: 1;
        transform: scale(1) rotate(0);
      }
    }

    @keyframes fall {
      0% {
        transform: translate3d(0, -30px, 0) rotate(0deg);
        opacity: 0;
      }
      10% { opacity: 0.8; }
      100% {
        transform: translate3d(var(--drift), 110vh, 0) rotate(650deg);
        opacity: 0;
      }
    }

    @media (max-height: 700px) {
      .scene { height: 100vh; }
      .flower-wrap { width: min(78vw, 480px); }
      h1 { font-size: clamp(24px, 4vw, 36px); }
    }

    @media (prefers-reduced-motion: reduce) {
      *, *::before, *::after {
        animation-duration: 0.01ms !important;
        animation-iteration-count: 1 !important;
      }
    }
  </style>
</head>

<body>
  <div class="stars"></div>

  <main class="scene">
    <p class="eyebrow">С любовью</p>
    <h1>Ты прекрасна, <span>как эта роза</span></h1>

    <div class="flower-wrap">
      <div class="flower-glow"></div>

      <svg viewBox="0 0 700 760" role="img" aria-label="Пышная красная роза">
        <defs>
          <linearGradient id="stem" x1="0" y1="0" x2="1" y2="0">
            <stop offset="0" stop-color="#16412e"/>
            <stop offset=".48" stop-color="#62a45d"/>
            <stop offset="1" stop-color="#183b2a"/>
          </linearGradient>

          <linearGradient id="leaf" x1="0" y1="0" x2="1" y2="1">
            <stop offset="0" stop-color="#9bc875"/>
            <stop offset=".45" stop-color="#347a4d"/>
            <stop offset="1" stop-color="#123c2b"/>
          </linearGradient>

          <linearGradient id="outerRed" x1="0" y1="0" x2=".9" y2="1">
            <stop offset="0" stop-color="#ff829e"/>
            <stop offset=".28" stop-color="#e52c58"/>
            <stop offset=".72" stop-color="#a60c36"/>
            <stop offset="1" stop-color="#5b0927"/>
          </linearGradient>

          <linearGradient id="middleRed" x1=".1" y1="0" x2=".8" y2="1">
            <stop offset="0" stop-color="#ffb0c0"/>
            <stop offset=".3" stop-color="#f3466e"/>
            <stop offset=".76" stop-color="#c20e43"/>
            <stop offset="1" stop-color="#790b34"/>
          </linearGradient>

          <linearGradient id="innerRed" x1="0" y1="0" x2="1" y2="1">
            <stop offset="0" stop-color="#ffd0d5"/>
            <stop offset=".32" stop-color="#ff6685"/>
            <stop offset=".75" stop-color="#df174d"/>
            <stop offset="1" stop-color="#8b0b37"/>
          </linearGradient>

          <radialGradient id="centerRed" cx=".38" cy=".27" r=".8">
            <stop offset="0" stop-color="#ffb7c7"/>
            <stop offset=".32" stop-color="#f02b5c"/>
            <stop offset="1" stop-color="#740a32"/>
          </radialGradient>

          <filter id="softShadow" x="-40%" y="-40%" width="180%" height="180%">
            <feGaussianBlur in="SourceAlpha" stdDeviation="7"/>
[27.12.2026 18:26] ChatGPT | Nano Banana | Seedance:             <feOffset dy="8"/>
            <feComponentTransfer>
              <feFuncA type="linear" slope=".35"/>
            </feComponentTransfer>
            <feMerge>
              <feMergeNode/>
              <feMergeNode in="SourceGraphic"/>
            </feMerge>
          </filter>

          <!-- Форма одного лепестка: её размеры и поворот меняются ниже -->
          <path id="petalShape"
            d="M 0 8
               C -48 -12 -92 -57 -91 -111
               C -90 -163 -44 -190 -5 -164
               C 9 -205 76 -190 91 -137
               C 108 -78 62 -26 0 8 Z"/>

          <path id="leafShape"
            d="M 0 0
               C 28 -55 88 -80 132 -57
               C 111 -12 57 17 0 0 Z"/>
        </defs>

        <g class="plant">
          <!-- Тень под растением -->
          <ellipse cx="350" cy="713" rx="150" ry="20" fill="#000" opacity=".22"/>

          <!-- Стебель -->
          <path d="M352 700
                   C367 615 338 550 365 476
                   C389 409 388 364 369 317"
                fill="none" stroke="#102b20" stroke-width="24"
                stroke-linecap="round" opacity=".65"/>
          <path d="M350 700
                   C367 615 338 550 365 476
                   C389 409 388 364 369 317"
                fill="none" stroke="url(#stem)" stroke-width="15"
                stroke-linecap="round"/>

          <!-- Шипы -->
          <path d="M359 590 l-24 -19 q28 2 28 19
                   M365 515 l22 -21 q-4 25 -22 21
                   M373 431 l-22 -19 q26 2 23 19"
                fill="#a5c86d" stroke="#345d37" stroke-width="2"/>

          <!-- Листья -->
          <g class="leaf">
            <use href="#leafShape" transform="translate(356 594) rotate(195) scale(1.05)"
                 fill="url(#leaf)" stroke="#153b2a" stroke-width="3"/>
            <path d="M354 594 Q304 571 266 544" fill="none"
                  stroke="#b6d77a" stroke-width="3" opacity=".75"/>
            <path d="M320 579 l-5 -23 M300 567 l-11 -19 M338 587 l-1 -21"
                  fill="none" stroke="#a4c86e" stroke-width="2" opacity=".65"/>
          </g>

          <g class="leaf" style="animation-delay: -1.5s">
            <use href="#leafShape" transform="translate(363 540) rotate(-22) scale(.88)"
                 fill="url(#leaf)" stroke="#153b2a" stroke-width="3"/>
            <path d="M363 540 Q410 512 457 493" fill="none"
                  stroke="#b6d77a" stroke-width="3" opacity=".75"/>
            <path d="M394 526 l7 -20 M415 516 l13 -18 M382 531 l2 -20"
                  fill="none" stroke="#a4c86e" stroke-width="2" opacity=".65"/>
          </g>

          <g class="leaf" style="animation-delay: -2.2s">
            <use href="#leafShape" transform="translate(355 655) rotate(202) scale(.75)"
                 fill="url(#leaf)" stroke="#153b2a" stroke-width="3"/>
            <path d="M355 655 Q321 642 293 620" fill="none"
                  stroke="#b6d77a" stroke-width="2.5" opacity=".7"/>
          </g>

          <!-- Основание бутона -->
          <path d="M367 372
                   C327 357 310 329 313 292
                   L337 308 L342 275 L367 300
                   L390 274 L393 309 L422 293
                   C426 333 407 359 367 372 Z"
                fill="#397747" stroke="#204d35" stroke-width="4"/>

          <!-- Внешний круг крупных лепестков -->
          <g filter="url(#softShadow)">
            <use class="petal outer-petal" href="#petalShape"
                 transform="translate(365 318) rotate(-88) scale(1.22 1.03)"
                 fill="url(#outerRed)" stroke="#7d1235" stroke-width="3"/>
            <use class="petal outer-petal" href="#petalShape"
                 transform="translate(365 318) rotate(-28) scale(1.22 1.03)"
                 fill="url(#outerRed)" stroke="#7d1235" stroke-width="3"/>
            <use class="petal outer-petal" href="#petalShape"
                 transform="translate(365 318) rotate(32) scale(1.22 1.03)"
                 fill="url(#outerRed)" stroke="#7d1235" stroke-width="3"/>
[27.12.2026 18:26] ChatGPT | Nano Banana | Seedance:             <use class="petal outer-petal" href="#petalShape"
                 transform="translate(365 318) rotate(92) scale(1.22 1.03)"
                 fill="url(#outerRed)" stroke="#7d1235" stroke-width="3"/>
            <use class="petal outer-petal" href="#petalShape"
                 transform="translate(365 318) rotate(152) scale(1.22 1.03)"
                 fill="url(#outerRed)" stroke="#7d1235" stroke-width="3"/>
            <use class="petal outer-petal" href="#petalShape"
                 transform="translate(365 318) rotate(212) scale(1.22 1.03)"
                 fill="url(#outerRed)" stroke="#7d1235" stroke-width="3"/>
          </g>

          <!-- Второй слой лепестков -->
          <g>
            <use class="petal middle-petal" href="#petalShape"
                 transform="translate(365 314) rotate(-63) scale(.91 .88)"
                 fill="url(#middleRed)" stroke="#9d1740" stroke-width="3"/>
            <use class="petal middle-petal" href="#petalShape"
                 transform="translate(365 314) rotate(7) scale(.91 .88)"
                 fill="url(#middleRed)" stroke="#9d1740" stroke-width="3"/>
            <use class="petal middle-petal" href="#petalShape"
                 transform="translate(365 314) rotate(77) scale(.91 .88)"
                 fill="url(#middleRed)" stroke="#9d1740" stroke-width="3"/>
            <use class="petal middle-petal" href="#petalShape"
                 transform="translate(365 314) rotate(147) scale(.91 .88)"
                 fill="url(#middleRed)" stroke="#9d1740" stroke-width="3"/>
            <use class="petal middle-petal" href="#petalShape"
                 transform="translate(365 314) rotate(217) scale(.91 .88)"
                 fill="url(#middleRed)" stroke="#9d1740" stroke-width="3"/>
          </g>

          <!-- Внутренние лепестки -->
          <g>
            <use class="petal inner-petal" href="#petalShape"
                 transform="translate(365 304) rotate(-55) scale(.59 .62)"
                 fill="url(#innerRed)" stroke="#a31443" stroke-width="3"/>
            <use class="petal inner-petal" href="#petalShape"
                 transform="translate(365 304) rotate(35) scale(.59 .62)"
                 fill="url(#innerRed)" stroke="#a31443" stroke-width="3"/>
            <use class="petal inner-petal" href="#petalShape"
                 transform="translate(365 304) rotate(125) scale(.59 .62)"
                 fill="url(#innerRed)" stroke="#a31443" stroke-width="3"/>
            <use class="petal inner-petal" href="#petalShape"
                 transform="translate(365 304) rotate(215) scale(.59 .62)"
                 fill="url(#innerRed)" stroke="#a31443" stroke-width="3"/>
          </g>

          <!-- Сердцевина розы -->
          <path d="M349 300
                   C330 280 341 248 365 242
                   C386 236 405 252 397 270
                   C393 281 377 284 369 275
                   C362 268 367 258 376 258
                   C384 258 385 266 380 269
                   C397 260 415 277 408 294
                   C401 314 376 322 357 311 Z"
                fill="url(#centerRed)" stroke="#7d1034" stroke-width="4"/>

          <!-- Блики на лепестках -->
          <path d="M287 251 C304 218 332 205 354 212"
                fill="none" stroke="#ffd5dd" stroke-width="7"
                stroke-linecap="round" opacity=".45"/>
          <path d="M439 270 C454 294 447 318 435 331"
                fill="none" stroke="#ffbecb" stroke-width="5"
                stroke-linecap="round" opacity=".38"/>
          <path d="M324 341 C334 358 350 367 365 369"
                fill="none" stroke="#ffb4c4" stroke-width="4"
                stroke-linecap="round" opacity=".35"/>

          <!-- Капли росы -->
          <g fill="#ffeaf0" opacity=".85">
            <circle cx="285" cy="305" r="4"/>
            <circle cx="426" cy="347" r="3"/>
            <circle cx="319" cy="231" r="2.5"/>
          </g>
          <g fill="#fff" opacity=".8">
            <circle cx="284" cy="304" r="1.4"/>
            <circle cx="425" cy="346" r="1.2"/>
                      </g>
        </g>
      </svg>
    </div>

    <p class="caption">самой прекрасной</p>
  </main>

  <script>
    // Время от времени на экране плавно пролетают лепестки
    function createFallingPetal() {
      const petal = document.createElement("div");
      petal.className = "falling-petal";

      const duration = 7 + Math.random() * 7;
      const startX = Math.random() * window.innerWidth;
      const drift = (Math.random() - 0.5) * 260;

      petal.style.left = `${startX}px`;
      petal.style.animationDuration = `${duration}s`;
      petal.style.setProperty("--drift", `${drift}px`);
      petal.style.transform = `scale(${0.55 + Math.random() * 0.8})`;

      document.body.appendChild(petal);

      window.setTimeout(() => petal.remove(), duration * 1000);
    }

    window.setInterval(createFallingPetal, 850);
  </script>
</body>
</html>
