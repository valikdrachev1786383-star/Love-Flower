<!doctype html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
  <meta name="theme-color" content="#fff8f3">
  <title>Ты прекрасна</title>

  <script src="https://telegram.org/js/telegram-web-app.js"></script>

  <style>
    * {
      box-sizing: border-box;
    }

    :root {
      --petal-light: #ffe6ee;
      --petal-mid: #f47da5;
      --petal-dark: #b92c64;
      --center-light: #fff0a8;
      --center-dark: #e69b31;
      --stem: #557d55;
    }

    body {
      margin: 0;
      min-height: 100vh;
      min-height: 100dvh;
      overflow: hidden;
      display: grid;
      place-items: center;
      background:
        radial-gradient(ellipse at 50% 37%, #fff 0%, transparent 43%),
        linear-gradient(160deg, #fffaf7, #fff2ed);
      color: #783c52;
      font-family: Georgia, "Times New Roman", serif;
      -webkit-tap-highlight-color: transparent;
    }

    .card {
      width: 100%;
      min-height: 100vh;
      min-height: 100dvh;
      padding: max(12px, env(safe-area-inset-top)) 16px
               max(18px, env(safe-area-inset-bottom));
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
    }

    .scene {
      position: relative;
      width: min(100vw, 390px);
      height: min(68vh, 490px);
      min-height: 390px;
      flex: 0 0 auto;
      overflow: hidden;
    }

    .stem {
      position: absolute;
      z-index: 1;
      left: 50%;
      top: 43%;
      width: 9px;
      height: 49%;
      border-radius: 999px;
      transform: translateX(-50%) rotate(3deg);
      background: linear-gradient(90deg, #315e42, #83a96a 48%, #3c7048);
      box-shadow: 3px 2px 7px #365d3c35;
    }

    .leaf {
      position: absolute;
      z-index: 2;
      top: 66%;
      width: 82px;
      height: 37px;
      background: linear-gradient(145deg, #a5c77e, #527c4d 75%);
      box-shadow: inset 3px 3px 7px #e1efb360, 2px 4px 7px #365d3c22;
    }

    .leaf::after {
      content: "";
      position: absolute;
      top: 50%;
      left: 10%;
      width: 78%;
      height: 1px;
      background: #dce9afaa;
      transform: rotate(-13deg);
    }

    .leaf.left {
      left: calc(50% - 76px);
      border-radius: 100% 0 100% 0;
      transform: rotate(13deg);
      transform-origin: right center;
    }

    .leaf.right {
      left: calc(50% - 4px);
      top: 76%;
      border-radius: 0 100% 0 100%;
      transform: rotate(-12deg);
      transform-origin: left center;
    }

    .flower {
      position: absolute;
      z-index: 3;
      left: 50%;
      top: 4%;
      width: min(82vw, 320px);
      height: min(82vw, 320px);
      transform: translateX(-50%);
      filter: drop-shadow(0 15px 13px #9e52702a);
    }

    .petal {
      position: absolute;
      left: 50%;
      top: 50%;
      border-radius: 52% 52% 44% 44% / 66% 66% 34% 34%;
      transform-origin: 50% 100%;
      transform: rotate(var(--angle)) translateY(var(--push));
      background:
        radial-gradient(ellipse at 32% 25%, #ffffffa8 0%, transparent 30%),
        linear-gradient(100deg,
          var(--petal-dark) 0%,
          var(--petal-mid) 29%,
          var(--petal-light) 54%,
          var(--petal-mid) 76%,
          var(--petal-dark) 100%);
      box-shadow:
        inset 5px 4px 9px #ffffff65,
        inset -7px -8px 12px #77234430,
        0 3px 7px #87365320;
    }

    .flower-center {
      position: absolute;
      z-index: 5;
      left: 50%;
      top: 50%;
      width: 68px;
      height: 68px;
      border-radius: 50%;
      transform: translate(-50%, -50%);
      border: 4px solid #f8d46b;
      background:
        radial-gradient(circle at 32% 27%, #fffbd0, transparent 34%),
        radial-gradient(circle at 50% 58%, var(--center-light), var(--center-dark));
      box-shadow:
        inset 0 0 0 3px #fff3b0,
        inset -5px -6px 10px #b96c183d,
        0 4px 9px #8b4d3835;
    }
     height: 5px;
      border-radius: 50%;
      background: #a96324;
      box-shadow: 1px 1px 1px #fff5b5;
    }

    .message {
      margin: 1px 0 18px;
      font-size: clamp(30px, 8vw, 40px);
      line-height: 1;
      font-style: italic;
      letter-spacing: 0.02em;
      text-align: center;
      text-shadow: 0 2px 12px #d88ca544;
      user-select: none;
    }

    .colors {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 13px;
    }

    .color-button {
      width: 25px;
      height: 25px;
      padding: 0;
      border: 2px solid #ffffff;
      border-radius: 50%;
      background: var(--swatch);
      box-shadow: 0 2px 8px #65404b30;
      cursor: pointer;
      transition: transform 160ms ease, box-shadow 160ms ease;
    }

    .color-button:active {
      transform: scale(0.88);
    }

    .color-button.selected {
      box-shadow: 0 0 0 2px #9b6173, 0 2px 8px #65404b30;
    }

    @media (max-height: 700px) {
      .scene {
        height: 56vh;
        min-height: 350px;
      }

      .flower {
        width: min(76vw, 285px);
        height: min(76vw, 285px);
      }

      .message {
        margin-bottom: 13px;
      }
    }
  </style>
</head>

<body>
  <main class="card">
    <div class="scene" aria-label="Объёмный цветок">
      <div class="stem"></div>
      <div class="leaf left"></div>
      <div class="leaf right"></div>
      <div class="flower" id="flower">
        <div class="flower-center" id="flowerCenter"></div>
      </div>
    </div>

    <div class="message">Ты прекрасна</div>

    <div class="colors" aria-label="Цвет цветка">
      <button class="color-button selected" aria-label="Розовый"
        style="--swatch:#ed79a0" data-color="pink"></button>
      <button class="color-button" aria-label="Красный"
        style="--swatch:#e65d62" data-color="red"></button>
      <button class="color-button" aria-label="Жёлтый"
        style="--swatch:#f2c34e" data-color="yellow"></button>
      <button class="color-button" aria-label="Фиолетовый"
        style="--swatch:#a47add" data-color="purple"></button>
      <button class="color-button" aria-label="Голубой"
        style="--swatch:#69add7" data-color="blue"></button>
    </div>
  </main>

  <script>
    const flower = document.getElementById("flower");
    const center = document.getElementById("flowerCenter");

    function addPetals(count, width, height, push, offset, layer) {
      for (let i = 0; i < count; i++) {
        const petal = document.createElement("div");
        petal.className = "petal";
        petal.style.width = width + "px";
        petal.style.height = height + "px";
        petal.style.marginLeft = (-width / 2) + "px";
        petal.style.marginTop = (-height) + "px";
        petal.style.setProperty("--angle", (offset + i * 360 / count) + "deg");
        petal.style.setProperty("--push", push + "px");
        petal.style.zIndex = layer;
        flower.insertBefore(petal, center);
      }
    }

    addPetals(16, 76, 137, -11, 0, 1);
    addPetals(13, 67, 119, -13, 14, 2);
    addPetals(10, 56, 99, -15, 0, 3);

    for (let i = 0; i < 16; i++) {
      const angle = (i * Math.PI * 2) / 16;
      const seed = document.createElement("span");
      seed.className = "seed";
      seed.style.left = (50 + Math.cos(angle) * 25) + "%";
      seed.style.top = (50 + Math.sin(angle) * 25) + "%";
      seed.style.transform = "translate(-50%, -50%)";
      center.appendChild(seed);
    }

    const palettes = {
      pink: {
        light: "#ffe6ee", mid: "#f47da5", dark: "#b92c64",
        centerLight: "#fff0a8", centerDark: "#e69b31"
      },
      red: {
        light: "#ffd9d5", mid: "#ed6868", dark: "#a92943",
        centerLight: "#fff0a8", centerDark: "#e69b31"
      },
      yellow: {
        light: "#fff3bd", mid: "#f3c54e", dark: "#c17b25",
        centerLight: "#fff4b3", centerDark: "#db8026"
      },
      purple: {
        light: "#eee0ff", mid: "#ad83e6", dark: "#6541a0",
        centerLight: "#fff0a8", centerDark: "#e69b31"
      },
      blue: {
        light: "#d8f2ff", mid: "#70bce0", dark: "#3578a5",
        centerLight: "#fff0a8", centerDark: "#e69b31"
      }
    };

    document.querySelectorAll(".color-button").forEach((button) => {
      button.addEventListener("click", () => {
        const palette = palettes[button.dataset.color];
        const root = document.documentElement;

        root.style.setProperty("--petal-light", palette.light);
        root.style.setProperty("--petal-mid", palette.mid);
        root.style.setProperty("--petal-dark", palette.dark);
        root.style.setProperty("--center-light", palette.centerLight);
        root.style.setProperty("--center-dark", palette.centerDark);

        document.querySelectorAll(".color-button").forEach((item) => {
          item.classList.remove("selected");
        });
        button.classList.add("selected");
      });
    });

    if (window.Telegram && window.Telegram.WebApp) {
      window.Telegram.WebApp.ready();
      window.Telegram.WebApp.expand();
    }
  </script>
</body>
</html>

    .seed {
      position: absolute;
      z-index: 6;
      width: 5px;
