<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <title>Для тебя</title>
    <style>
        body { margin: 0; background: #0a0002; overflow: hidden; color: #ff3366; font-family: sans-serif; }
        canvas { display: block; }
        #message {
            position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%);
            font-size: 2rem; opacity: 0; transition: opacity 2s; text-align: center;
        }
    </style>
</head>
<body>
    <canvas id="roseCanvas"></canvas>
    <div id="message">Ты прекрасна, как эта Роза</div>

    <script>
        const canvas = document.getElementById('roseCanvas');
        const ctx = canvas.getContext('2d');
        const words = ["Любимая", "Прекрасная", "Нежная", "Очаровательная", "Лучшая", "Сияющая"];
        let particles = [];
        let animationProgress = 0;

        function resize() {
            canvas.width = window.innerWidth;
            canvas.height = window.innerHeight;
        }
        window.addEventListener('resize', resize);
        resize();

        function createRose() {
            particles = [];
            for (let i = 0; i < 400; i++) {
                const angle = Math.random() * Math.PI * 2;
                const dist = Math.random() * 150;
                particles.push({
                    x: canvas.width/2 + Math.cos(angle) * dist,
                    y: canvas.height/2 + Math.sin(angle) * dist,
                    baseX: canvas.width/2 + Math.cos(angle) * dist,
                    baseY: canvas.height/2 + Math.sin(angle) * dist,
                    text: words[Math.floor(Math.random() * words.length)],
                    size: Math.random() * 12 + 8
                });
            }
        }

        function animate() {
            ctx.fillStyle = 'rgba(10, 0, 2, 0.15)';
            ctx.fillRect(0, 0, canvas.width, canvas.height);
            
            animationProgress += 0.005;
            const expansion = Math.sin(animationProgress) * 50 + 50;

            particles.forEach(p => {
                const dx = p.x - canvas.width/2;
                const dy = p.y - canvas.height/2;
                const dist = Math.sqrt(dx*dx + dy*dy);
                
                // Эффект "дыхания" и раскрытия
                p.x += (p.baseX + (dx/dist) * expansion - p.x) * 0.05;
                p.y += (p.baseY + (dy/dist) * expansion - p.y) * 0.05;

                ctx.font = `${p.size}px Arial`;
                ctx.fillText(p.text, p.x, p.y);
            });

            if (animationProgress > Math.PI * 2) {
                document.getElementById('message').style.opacity = '1';
            }
            requestAnimationFrame(animate);
        }

        createRose();
        animate();
    </script>
</body>
</html>
