[gemini-code-1780881123633.html](https://github.com/user-attachments/files/28690689/gemini-code-1780881123633.html)[Upload<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Volt Shock - El Juego</title>
    <style>
        body { background-color: #0a0e17; color: white; font-family: sans-serif; text-align: center; padding: 20px; }
        canvas { background: #000; border: 4px solid #00d4ff; display: block; margin: 20px auto; border-radius: 10px; }
        .instrucciones { color: #fbbf24; font-size: 18px; margin-top: 10px; }
    </style>
</head>
<body>

    <h1>⚡ VOLT SHOCK: PROTOTIPO ⚡</h1>
    <p>Usa los controles para derrotar a los enemigos antes de que te toquen.</p>

    <canvas id="game-canvas"></canvas>

    <div class="instrucciones">
        ⌨️ <strong>PC:</strong> Flechas para moverte | Espacio para saltar | Clic en el cuadro negro para disparar rayos.<br>
        📱 <strong>Móvil:</strong> Toca los lados de la pantalla para moverte y saltar.
    </div>

<script>
    const canvas = document.getElementById('game-canvas');
    const ctx = canvas.getContext('2d');
    canvas.width = 800; canvas.height = 400;

    let player = { x: 50, y: 300, w: 30, h: 40, dy: 0, jumping: false };
    let bullets = [];
    let enemies = [{ x: 700, y: 310, w: 30, h: 30, speed: 3 }];
    let gravity = 0.8;
    let keys = {};

    window.addEventListener('keydown', e => keys[e.code] = true);
    window.addEventListener('keyup', e => keys[e.code] = false);
    
    canvas.addEventListener('mousedown', () => {
        bullets.push({ x: player.x + 30, y: player.y + 15, speed: 8 });
    });

    function update() {
        if (keys['ArrowRight'] && player.x < canvas.width - player.w) player.x += 5;
        if (keys['ArrowLeft'] && player.x > 0) player.x -= 5;
        if ((keys['Space'] || keys['ArrowUp']) && !player.jumping) {
            player.dy = -14;
            player.jumping = true;
        }

        player.dy += gravity;
        player.y += player.dy;

        if (player.y > 300) {
            player.y = 300;
            player.dy = 0;
            player.jumping = false;
        }

        bullets.forEach((b, i) => {
            b.x += b.speed;
            if (b.x > canvas.width) bullets.splice(i, 1);
        });

        enemies.forEach(e => {
            e.x -= e.speed;
            if (e.x < -e.w) e.x = canvas.width;
            
            bullets.forEach((b, bi) => {
                if (b.x > e.x && b.x < e.x + e.w && b.y > e.y && b.y < e.y + e.h) {
                    e.x = canvas.width;
                    bullets.splice(bi, 1);
                }
            });
        });
    }

    function draw() {
        ctx.clearRect(0, 0, canvas.width, canvas.height);

        // Suelo
        ctx.fillStyle = '#1f2937';
        ctx.fillRect(0, 340, canvas.width, 60);

        // Jugador (Azul)
        ctx.fillStyle = '#00d4ff';
        ctx.fillRect(player.x, player.y, player.w, player.h);

        // Rayos (Amarillos)
        ctx.fillStyle = '#fbbf24';
        bullets.forEach(b => ctx.fillRect(b.x, b.y, 15, 4));

        // Enemigos (Rojos)
        ctx.fillStyle = '#ef4444';
        enemies.forEach(e => ctx.fillRect(e.x, e.y, e.w, e.h));
    }

    function gameLoop() {
        update();
        draw();
        requestAnimationFrame(gameLoop);
    }

    gameLoop();
</script>

</body>
</html>ing gemini-code-1780881123633.html…]()
# Volt_shoked
