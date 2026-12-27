<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Для самой прекрасной</title>

  <style>
    :root {
      color-scheme: dark;
      --bg: #100a12;
      --pink: #ff9eb5;
      --soft-pink: #f4b2c1;
    }

    * {
      box-sizing: border-box;
    }

    body {
      min-height: 100vh;
      margin: 0;
      overflow-x: hidden;
      color: #fff0f3;
      font-family: Georgia, "Times New Roman", serif;
      background:
        radial-gradient(ellipse at 50% 42%, #4a1d32 0, transparent 39%),
        radial-gradient(ellipse at 50% 100%, #1b3027 0, transparent 42%),
        var(--bg);
    }

    .stars {
      position: fixed;
      inset: 0;
      z-index: 0;
      pointer-events: none;
      opacity: .65;
      background-image:
        radial-gradient(2px 2px at 12% 18%, #fff 45%, transparent 60%),
        radial-gradient(1px 1px at 25% 72%, #ffdce5 45%, transparent 60%),
        radial-gradient(2px 2px at 83% 21%, #fff 45%, transparent 60%),
        radial-gradient(1px 1px at 75% 76%, #ffe2e9 45%, transparent 60%),
        radial-gradient(2px 2px at 92% 55%, #fff 45%, transparent 60%),
        radial-gradient(1px 1px at 46% 31%, #ffd7e1 45%, transparent 60%);
      background-size: 340px 310px;
      animation: twinkle 4s ease-in-out infinite alternate;
    }

    .page {
      position: relative;
      z-index: 1;
      width: min(94vw, 700px);
      min-height: 100vh;
      margin: 0 auto;
      padding: 42px 0 28px;
      display: flex;
      flex-direction: column;
      align-items: center;
      text-align: center;
    }

    .subtitle {
      margin: 0 0 9px;
      color: #e6a0b2;
      font: 12px Arial, sans-serif;
      letter-spacing: .38em;
      text-transform: uppercase;
      animation: fadeIn 1.2s .2s both;
    }

    h1 {
      margin: 0;
      color: #fff0f3;
      font-size: clamp(30px, 6vw, 48px);
      font-weight: normal;
      text-shadow: 0 0 24px #ff628966;
      animation: fadeIn 1.2s .4s both;
    }

    h1 span {
      color: var(--pink);
      font-style: italic;
    }

    .flower-wrap {
      position: relative;
      width: min(100%, 660px);
      margin: 2px auto -5px;
      aspect-ratio: 1.08 / 1;
      display: grid;
      place-items: center;
    }

    .flower-glow {
      position: absolute;
      top: 47%;
      left: 50%;
      width: 54%;
      aspect-ratio: 1;
      border-radius: 50%;
      background: #f01851;
      filter: blur(75px);
      opacity: .23;
      transform: translate(-50%, -50%);
      animation: glow 4s ease-in-out infinite alternate;
      pointer-events: none;
    }

    #flower {
      position: relative;
      width: 100%;
      height: 100%;
      display: block;
      overflow: visible;
    }

    .compliment-box {
      position: relative;
      width: min(82%, 440px);
      min-height: 58px;
      margin-top: -3px;
      display: grid;
      place-items: center;
      padding: 8px 18px;
      opacity: 0;
      transform: translateY(8px);
      transition: opacity .7s ease, transform .7s ease;
    }

    .compliment-box.visible {
      opacity: 1;
      transform: translateY(0);
    }

    .compliment {
      position: absolute;
      width: 100%;
      color: #fff0f4;
      font-size: clamp(18px, 4vw, 26px);
      line-height: 1.35;
      text-shadow:
        0 0 8px #ffb4c8,
        0 0 22px #ff4273,
        0 0 36px #ff164f;
      opacity: 0;
      transform: translateY(7px);
      transition: opacity .55s ease, transform .55s ease;
    }

    .compliment.visible {
      opacity: 1;
      transform: translateY(0);
      animation: shimmer 2.4s ease-in-out infinite;
    }

    .caption {
      margin: 7px 0 0;
      color: #d7a2af;
      font-size: 14px;
      letter-spacing: .12em;
      animation: fadeIn 1.2s .9s both;
    }

    .caption::before,
    .caption::after {
      display: inline-block;
      width: 24px;
      height: 1px;
      margin: 0 10px 5px;
      background: #a45468;
      content: "";
    }

    .falling-petal {
      position: fixed;
      top: -30px;
      z-index: 3;
      width: 14px;
      height: 21px;
      border-radius: 100% 0 100% 0;
      background: linear-gradient(135deg, #ffd0da, #d32150 78%);
      opacity: .8;
      pointer-events: none;
      animation: fall linear forwards;
    }

    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(9px); }
      to { opacity: 1; transform: translateY(0); }
    }

    @keyframes twinkle {
      from { opacity: .3; }
      to { opacity: .8; }
    }

    @keyframes glow {
      from {
        opacity: .15;
        transform: translate(-50%, -50%) scale(.9);
      }
      to {
        opacity: .28;
        transform: translate(-50%, -50%) scale(1.12);
      }
    }

    @keyframes shimmer {
      0%, 100% {
        text-shadow: 0 0 8px #ffb4c8, 0 0 18px #ff4273;
      }
      50% {
        text-shadow: 0 0 12px #fff, 0 0 26px #ff75a0, 0 0 38px #ff164f;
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

    @media (max-height: 720px) {
      .page {
        padding-top: 20px;
      }

      .flower-wrap {
        width: min(76vw, 510px);
      }
    }

    @media (prefers-reduced-motion: reduce) {
      *, *::before, *::after {
        animation-duration: .01ms !important;
        animation-iteration-count: 1 !important;
        scroll-behavior: auto !important;
      }
    }
  </style>
</head>

<body>
  <div class="stars"></div>

  <main class="page">
    <p class="subtitle">для самой прекрасной</p>
    <h1>Ты — <span>чудо</span></h1>

    <div class="flower-wrap">
      <div class="flower-glow"></div>
      <canvas id="flower" aria-label="Раскрывающаяся алая роза"></canvas>
    </div>

    <div class="compliment-box" id="complimentBox" aria-live="polite">
      <div class="compliment" id="compliment"></div>
    </div>

    <p class="caption">и пусть этот миг будет только твоим</p>
  </main>

  <script>
    const canvas = document.getElementById("flower");
    const ctx = canvas.getContext("2d");
    const complimentBox = document.getElementById("complimentBox");
    const compliment = document.getElementById("compliment");

    const compliments = [
      "Ты невероятно прекрасна",
      "В тебе столько света",
      "Твоя улыбка украшает мир",
      "Ты — настоящее чудо",
      "С тобой всё становится теплее",
      "Ты прекрасна и неповторима"
    ];

    let width = 0;
    let height = 0;
    let pixelRatio = 1;
    let animationStart = null;
    let complimentIndex = 0;
    let complimentTimer = null;

    const OPEN_DELAY = 500;
    const OPEN_DURATION = 5200;
    const HOLD_DURATION = 15000;
    const CLOSE_DURATION = 4200;

    function resizeCanvas() {
      const rect = canvas.getBoundingClientRect();

      width = rect.width;
      height = rect.height;
      pixelRatio = Math.min(window.devicePixelRatio || 1, 2);

      canvas.width = Math.round(width * pixelRatio);
      canvas.height = Math.round(height * pixelRatio);
      ctx.setTransform(pixelRatio, 0, 0, pixelRatio, 0, 0);
    }

    window.addEventListener("resize", resizeCanvas);
    resizeCanvas();

    function clamp(value, min = 0, max = 1) {
      return Math.max(min, Math.min(max, value));
    }

    function smoothStep(value) {
      const t = clamp(value);
      return t * t * (3 - 2 * t);
    }

    function easeOutCubic(value) {
      const t = clamp(value);
      return 1 - Math.pow(1 - t, 3);
    }

    function mix(a, b, amount) {
      return a + (b - a) * amount;
    }

    function angleDifference(from, to) {
      let difference = (to - from) % (Math.PI * 2);

      if (difference > Math.PI) difference -= Math.PI * 2;
      if (difference < -Math.PI) difference += Math.PI * 2;

      return difference;
    }

    function drawPetal({
      cx,
      cy,
      radius,
      angle,
      startRadius,
      length,
      petalWidth,
      hue,
       lightness,
      alpha,
      bend,
      time,
      detail = true
    }) {
      if (alpha <= 0 || length <= 1 || petalWidth <= 1) return;

      ctx.save();
      ctx.translate(cx, cy);
      ctx.rotate(angle);

      const tipY = -(startRadius + length);
      const rootY = -startRadius;
      const tipX = bend * length;

      const gradient = ctx.createLinearGradient(0, rootY, tipX, tipY);
      gradient.addColorStop(0, `hsla(${hue}, 68%, ${Math.max(20, lightness - 25)}%, ${alpha})`);
      gradient.addColorStop(.28, `hsla(${hue}, 78%, ${lightness}%, ${alpha})`);
      gradient.addColorStop(.68, `hsla(${hue}, 88%, ${Math.min(88, lightness + 10)}%, ${alpha})`);
      gradient.addColorStop(1, `hsla(${hue}, 92%, ${Math.min(94, lightness + 17)}%, ${alpha})`);

      const half = petalWidth / 2;

      ctx.beginPath();
      ctx.moveTo(-petalWidth * .12, rootY);

      ctx.bezierCurveTo(
        -half * .82, rootY - length * .18,
        -half * 1.08 + tipX * .18, tipY + length * .28,
        tipX, tipY
      );

      ctx.bezierCurveTo(
        half * 1.05 + tipX * .8, tipY + length * .13,
        half * .92 + tipX * .42, rootY - length * .12,
        petalWidth * .12, rootY
      );

      ctx.quadraticCurveTo(0, rootY + length * .08, -petalWidth * .12, rootY);
      ctx.closePath();

      ctx.globalAlpha = alpha;
      ctx.shadowColor = `hsla(${hue}, 85%, 24%, .32)`;
      ctx.shadowBlur = radius * .025;
      ctx.shadowOffsetY = radius * .012;
      ctx.fillStyle = gradient;
      ctx.fill();

      ctx.shadowColor = "transparent";
      ctx.lineWidth = Math.max(1, radius * .004);
      ctx.strokeStyle = `hsla(${hue - 4}, 72%, 27%, ${alpha * .54})`;
      ctx.stroke();

      if (detail && length > radius * .18) {
        ctx.beginPath();
        ctx.moveTo(-petalWidth * .08, rootY - length * .1);
        ctx.quadraticCurveTo(
          tipX * .05 - petalWidth * .04,
          rootY - length * .48,
          tipX * .82,
          tipY + length * .12
        );

        ctx.strokeStyle = `hsla(${hue + 5}, 100%, 92%, ${alpha * .21})`;
        ctx.lineWidth = Math.max(1, radius * .006);
        ctx.lineCap = "round";
        ctx.stroke();

        const shine = .12 + .12 * Math.sin(time * 1.5 + angle * 3);
        ctx.beginPath();
        ctx.ellipse(
          -petalWidth * .19,
          rootY - length * .39,
          petalWidth * .055,
          length * .105,
          -.28,
          0,
          Math.PI * 2
        );
        ctx.fillStyle = `rgba(255, 231, 235, ${alpha * shine})`;
        ctx.fill();
      }

      ctx.restore();
    }

    function drawClosedBud(cx, cy, radius, alpha, time) {
      if (alpha <= 0) return;

      ctx.save();
      ctx.globalAlpha = alpha;

      const budTop = cy - radius * .83;
      const budBottom = cy + radius * .48;
      const budWidth = radius * .54;

      const gradient = ctx.createLinearGradient(
        cx - budWidth, budTop, cx + budWidth * .75, budBottom
      );

      gradient.addColorStop(0, "#68102e");
      gradient.addColorStop(.2, "#c91d48");
      gradient.addColorStop(.43, "#fa5575");
      gradient.addColorStop(.62, "#d92450");
      gradient.addColorStop(1, "#790e32");

      ctx.beginPath();
      ctx.moveTo(cx, budTop);
      ctx.bezierCurveTo(
        cx - budWidth * .92, budTop + radius * .28,
        cx - budWidth * 1.13, cy + radius * .12,
        cx - budWidth * .58, budBottom
      );
      ctx.quadraticCurveTo(cx, cy + radius * .67, cx + budWidth * .58, budBottom);
      ctx.bezierCurveTo(
        cx + budWidth * 1.13, cy + radius * .12,
        cx + budWidth * .92, budTop + radius * .28,
        cx, budTop
      );
      ctx.closePath();

      ctx.shadowColor = "rgba(8, 0, 6, .46)";
      ctx.shadowBlur = radius * .13;
      ctx.shadowOffsetY = radius * .045;
      ctx.fillStyle = gradient;
      ctx.fill();

      ctx.shadowColor = "transparent";
      ctx.lineWidth = radius * .012;
      ctx.strokeStyle = "rgba(86, 8, 33, .72)";
      ctx.stroke();

      // Мягкая светлая складка на бутоне.
      ctx.beginPath();
      ctx.moveTo(cx - radius * .04, budTop + radius * .17);
      ctx.bezierCurveTo(
        cx - radius * .18, cy - radius * .08,
        cx - radius * .14, cy + radius * .23,
        cx - radius * .02, cy + radius * .44
      );
      ctx.strokeStyle = `rgba(255, 205, 214, ${.2 + .08 * Math.sin(time)})`;
      ctx.lineWidth = radius * .025;
      ctx.lineCap = "round";
      ctx.stroke();

      ctx.restore();
    }

    function drawFlower(progress, time) {
      ctx.clearRect(0, 0, width, height);

      const cx = width / 2;
      const cy = height * .51;
      const radius = Math.min(width, height) * .36;
      const opening = smoothStep(progress);

      // Лёгкая тень под цветком, без стебля.
      const shadow = ctx.createRadialGradient(
        cx, cy + radius * .69, radius * .04,
        cx, cy + radius * .69, radius * .72
      );
      shadow.addColorStop(0, "rgba(22, 2, 12, .32)");
      shadow.addColorStop(1, "rgba(22, 2, 12, 0)");

      ctx.fillStyle = shadow;
      ctx.beginPath();
      ctx.ellipse(cx, cy + radius * .7, radius * .72, radius * .17, 0, 0, Math.PI * 2);
      ctx.fill();

      // Бутон постепенно исчезает по мере раскрытия.
      drawClosedBud(cx, cy, radius, 1 - smoothStep((progress - .05) / .38), time);

      const layers = [
        {
          count: 10,
          delay: .02,
          span: .63,
          start: .10,
          length: .80,
          width: .68,
          hue: 348,
          light: 49,
          bend: .12
        },
        {
          count: 9,
          delay: .16,
          span: .65,
          start: .07,
          length: .65,
          width: .57,
          hue: 350,
          light: 56,
          bend: -.08
        },
        {
          count: 8,
          delay: .31,
          span: .62,
          start: .025,
          length: .48,
          width: .43,
          hue: 352,
          light: 62,
          bend: .06
        }
      ];

      for (let layerIndex = 0; layerIndex < layers.length; layerIndex++) {
        const layer = layers[layerIndex];
        const layerProgress = easeOutCubic(
          (progress - layer.delay) / layer.span
        );

        for (let i = 0; i < layer.count; i++) {
          const fraction = i / layer.count;
          const finalAngle = -Math.PI / 2 + fraction * Math.PI * 2
            + layerIndex * .19;

          const initialAngle = -Math.PI / 2 + (i - (layer.count - 1) / 2) * .045;
          const angle = initialAngle
            + angleDifference(initialAngle, finalAngle) * layerProgress;

          const petalLength = radius * (
            .035 + (layer.length - .035) * layerProgress
          );

          const petalWidth = radius * (
            .09 + (layer.width - .09) * layerProgress
          );

          const startRadius = radius * (
            .035 + (layer.start - .035) * layerProgress
          );

          const variation = Math.sin(i * 17.3 + layerIndex * 8.1) * 4;
          const hue = layer.hue + variation;
          const light = layer.light + Math.cos(i * 4.7) * 3;

          drawPetal({
            cx,
            cy,
            radius,
            angle,
            startRadius,
            length: petalLength,
            petalWidth,
            hue,
            lightness: light,
            alpha: Math.min(1, .18 + layerProgress * .82),
            bend: layer.bend + Math.sin(i * 6.4) * .08,
            time,
            detail: true
          });
        }
      }

      // Небольшая мягкая сердцевина с закрученными внутренними лепестками.
      const heartProgress = easeOutCubic((progress - .42) / .48);
      const heartRadius = radius * (.015 + .15 * heartProgress);

      if (heartProgress > 0) {
        const heartGradient = ctx.createRadialGradient(
          cx - heartRadius * .28,
          cy - heartRadius * .33,
          heartRadius * .04,
          cx,
          cy,
          heartRadius * 1.2
        );

        heartGradient.addColorStop(0, "#ffd8df");
        heartGradient.addColorStop(.22, "#ff9aac");
         heartGradient.addColorStop(.58, "#e93662");
        heartGradient.addColorStop(1, "#811035");

        ctx.save();
        ctx.globalAlpha = heartProgress;
        ctx.shadowColor = "rgba(57, 0, 20, .35)";
        ctx.shadowBlur = radius * .025;
        ctx.fillStyle = heartGradient;
        ctx.beginPath();
        ctx.ellipse(cx, cy, heartRadius * 1.07, heartRadius * .9, -.12, 0, Math.PI * 2);
        ctx.fill();
        ctx.restore();

        ctx.save();
        ctx.globalAlpha = heartProgress * .8;
        ctx.strokeStyle = "rgba(255, 222, 229, .65)";
        ctx.lineWidth = Math.max(1, radius * .012);
        ctx.lineCap = "round";
        ctx.beginPath();
        ctx.arc(
          cx, cy, heartRadius * .52,
          Math.PI * .95, Math.PI * 2.1
        );
        ctx.stroke();
        ctx.restore();
      }

      // Капельки росы проявляются на уже раскрывшихся лепестках.
      if (progress > .55) {
        const dewAlpha = smoothStep((progress - .55) / .25) * .78;
        const drops = [
          [-.55, -.10, 3.5],
          [.55, .28, 3],
          [-.23, -.69, 2.5],
          [.31, -.55, 2.2]
        ];

        for (const [dx, dy, size] of drops) {
          const x = cx + dx * radius;
          const y = cy + dy * radius;

          ctx.save();
          ctx.globalAlpha = dewAlpha;
          ctx.fillStyle = "rgba(255, 246, 249, .92)";
          ctx.shadowColor = "rgba(255, 220, 231, .85)";
          ctx.shadowBlur = size * 2.5;
          ctx.beginPath();
          ctx.ellipse(x, y, size * .75, size, -.3, 0, Math.PI * 2);
          ctx.fill();

          ctx.fillStyle = "rgba(255, 255, 255, .95)";
          ctx.beginPath();
          ctx.arc(x - size * .22, y - size * .28, size * .23, 0, Math.PI * 2);
          ctx.fill();
          ctx.restore();
        }
      }
    }

    function updateCompliment() {
      compliment.classList.remove("visible");

      window.setTimeout(() => {
        compliment.textContent = compliments[complimentIndex];
        compliment.classList.add("visible");
        complimentIndex = (complimentIndex + 1) % compliments.length;
      }, 300);
    }

    function animate(now) {
      if (animationStart === null) {
        animationStart = now + OPEN_DELAY;
      }

      const elapsed = now - animationStart;
      let progress = 0;

      if (elapsed < 0) {
        progress = 0;
      } else if (elapsed < OPEN_DURATION) {
        progress = elapsed / OPEN_DURATION;
      } else if (elapsed < OPEN_DURATION + HOLD_DURATION) {
        progress = 1;
      } else if (elapsed < OPEN_DURATION + HOLD_DURATION + CLOSE_DURATION) {
        const closingElapsed = elapsed - OPEN_DURATION - HOLD_DURATION;
        progress = 1 - closingElapsed / CLOSE_DURATION;
      } else {
        progress = 0;
      }

      const time = now / 1000;
      drawFlower(progress, time);

      const isOpen = elapsed >= 0
        && elapsed < OPEN_DURATION + HOLD_DURATION;

      if (isOpen && !complimentBox.classList.contains("visible")) {
        complimentBox.classList.add("visible");
        updateCompliment();
        complimentTimer = window.setInterval(updateCompliment, 2600);
      }

      if (!isOpen && complimentBox.classList.contains("visible")) {
        complimentBox.classList.remove("visible");
        compliment.classList.remove("visible");

        if (complimentTimer) {
          window.clearInterval(complimentTimer);
          complimentTimer = null;
        }
      }

      requestAnimationFrame(animate);
    }

    requestAnimationFrame(animate);

    function createFallingPetal() {
      const petal = document.createElement("div");
      const duration = 7 + Math.random() * 6;

      petal.className = "falling-petal";
      petal.style.left = `${Math.random() * window.innerWidth}px`;
      petal.style.animationDuration = `${duration}s`;
      petal.style.setProperty("--drift", `${(Math.random() - .5) * 240}px`);
      petal.style.transform = `scale(${.6 + Math.random() * .8})`;

      document.body.appendChild(petal);
       window.setTimeout(() => petal.remove(), duration * 1000);
    }

    window.setInterval(createFallingPetal, 900);
  </script>
</body>
</html>
