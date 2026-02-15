<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Космический Раннер</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            background: linear-gradient(to bottom, #0a0a2a, #1a1a3a);
            font-family: 'Arial', sans-serif;
            color: white;
            overflow: hidden;
        }
        
        #game-container {
            position: relative;
            width: 400px;
            height: 600px;
            box-shadow: 0 0 20px rgba(0, 200, 255, 0.5);
            border-radius: 10px;
            overflow: hidden;
        }
        
        #game-canvas {
            background: #000;
            display: block;
        }
        
        #ui-overlay {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            padding: 20px;
            display: flex;
            justify-content: space-between;
            pointer-events: none;
        }
        
        #score, #lives {
            font-size: 24px;
            text-shadow: 0 0 5px #00aaff;
        }
        
        #start-screen, #game-over {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            background: rgba(0, 10, 30, 0.8);
            z-index: 10;
        }
        
        #game-over {
            display: none;
        }
        
        h1 {
            font-size: 36px;
            margin-bottom: 20px;
            color: #00ccff;
            text-shadow: 0 0 10px #0088ff;
        }
        
        button {
            padding: 12px 30px;
            font-size: 18px;
            background: linear-gradient(to bottom, #00aaff, #0066cc);
            color: white;
            border: none;
            border-radius: 30px;
            cursor: pointer;
            margin-top: 20px;
            transition: all 0.3s;
            box-shadow: 0 0 15px rgba(0, 150, 255, 0.7);
        }
        
        button:hover {
            transform: scale(1.05);
            box-shadow: 0 0 20px rgba(0, 200, 255, 1);
        }
        
        .instructions {
            text-align: center;
            margin-top: 20px;
            max-width: 80%;
            line-height: 1.5;
        }
        
        .key {
            display: inline-block;
            padding: 2px 8px;
            background: rgba(0, 100, 200, 0.5);
            border-radius: 4px;
            margin: 0 5px;
        }
        
        .pulse {
            animation: pulse 1.5s infinite;
        }
        
        @keyframes pulse {
            0% { transform: scale(1); }
            50% { transform: scale(1.05); }
            100% { transform: scale(1); }
        }
    </style>
</head>
<body>
    <div id="game-container">
        <canvas id="game-canvas" width="400" height="600"></canvas>
        
        <div id="ui-overlay">
            <div id="score">Очки: 0</div>
            <div id="lives">Жизни: 3</div>
        </div>
        
        <div id="start-screen">
            <h1>КОСМИЧЕСКИЙ РАННЕР</h1>
            <div class="instructions">
                <p class="pulse">Нажмите <span class="key">SHIFT</span> для старта</p>
                <p>Управляйте кораблем с помощью клавиш <span class="key">←</span> и <span class="key">→</span></p>
                <p>Уворачивайтесь от астероидов и собирайте звезды!</p>
            </div>
        </div>
        
        <div id="game-over">
            <h1>ИГРА ОКОНЧЕНА</h1>
            <div id="final-score">Очки: 0</div>
            <button id="restart-button">ИГРАТЬ СНОВ


А</button>
            <div class="instructions">
                <p>Или нажмите <span class="key">SHIFT</span> для перезапуска</p>
            </div>
        </div>
    </div>

    <script>
        // Получаем элементы DOM
        const canvas = document.getElementById('game-canvas');
        const ctx = canvas.getContext('2d');
        const startScreen = document.getElementById('start-screen');
        const gameOverScreen = document.getElementById('game-over');
        const restartButton = document.getElementById('restart-button');
        const scoreElement = document.getElementById('score');
        const finalScoreElement = document.getElementById('final-score');
        const livesElement = document.getElementById('lives');

        // Игровые переменные
        let gameActive = false;
        let score = 0;
        let lives = 3;
        let speed = 3;
        let starsCollected = 0;

        // Игрок
        const player = {
            x: canvas.width / 2 - 25,
            y: canvas.height - 100,
            width: 50,
            height: 70,
            speed: 7,
            color: '#00ccff'
        };

        // Массивы для объектов
        let asteroids = [];
        let stars = [];
        let backgrounds = [];

        // Класс для фоновых звезд
        class BackgroundStar {
            constructor() {
                this.x = Math.random() * canvas.width;
                this.y = Math.random() * canvas.height;
                this.size = Math.random() * 2 + 1;
                this.speed = Math.random() * 2 + 1;
                this.brightness = Math.random() * 100 + 50;
            }
            
            update() {
                this.y += this.speed;
                if (this.y > canvas.height) {
                    this.y = 0;
                    this.x = Math.random() * canvas.width;
                }
            }
            
            draw() {
                ctx.fillStyle = `rgba(255, 255, 255, ${this.brightness/255})`;
                ctx.beginPath();
                ctx.arc(this.x, this.y, this.size, 0, Math.PI * 2);
                ctx.fill();
            }
        }

        // Класс для астероидов
        class Asteroid {
            constructor() {
                this.width = Math.random() * 40 + 20;
                this.height = Math.random() * 40 + 20;
                this.x = Math.random() * (canvas.width - this.width);
                this.y = -this.height;
                this.speed = Math.random() * 2 + speed;
                this.color = `hsl(${Math.random() * 30 + 10}, 70%, 40%)`;
                this.rotation = 0;
                this.rotationSpeed = (Math.random() - 0.5) * 0.05;
            }
            
            update() {
                this.y += this.speed;
                this.rotation += this.rotationSpeed;
            }
            
            draw() {
                ctx.save();
                ctx.translate(this.x + this.width/2, this.y + this.height/2);
                ctx.rotate(this.rotation);
                
                ctx.fillStyle = this.color;
                ctx.beginPath();
                ctx.moveTo(0, -this.height/2);
                for (let i = 1; i < 8; i++) {
                    const angle = (i / 8) * Math.PI * 2;
                    const radius = this.width/2 * (0.8 + Math.random() * 0.4);
                    ctx.lineTo(
                        Math.cos(angle) * radius,
                        Math.sin(angle) * radius
                    );
                }
                ctx.closePath();
                ctx.fill();
                
                // Добавляем детали на астероид
                ctx.fillStyle = 'rgba(0, 0, 0, 0.2)';
                ctx.beginPath();
                ctx.arc(-this.width/4, -this.height/4, this.width/6, 0, Math.PI * 2);
                ctx.fill();
                
                ctx.restore();
            }
            
            isOffScreen() {
                return this.y > canvas.height;
            }


collidesWith(player) {
                return (
                    player.x < this.x + this.width &&
                    player.x + player.width > this.x &&
                    player.y < this.y + this.height &&
                    player.y + player.height > this.y
                );
            }
        }

        // Класс для звезд
        class Star {
            constructor() {
                this.width = 20;
                this.height = 20;
                this.x = Math.random() * (canvas.width - this.width);
                this.y = -this.height;
                this.speed = Math.random() * 2 + speed;
                this.rotation = 0;
                this.rotationSpeed = 0.05;
                this.pulse = 0;
                this.pulseDirection = 1;
            }
            
            update() {
                this.y += this.speed;
                this.rotation += this.rotationSpeed;
                this.pulse += 0.05 * this.pulseDirection;
                if (this.pulse > 1 || this.pulse < 0) {
                    this.pulseDirection *= -1;
                }
            }
            
            draw() {
                ctx.save();
                ctx.translate(this.x + this.width/2, this.y + this.height/2);
                ctx.rotate(this.rotation);
                
                const pulseSize = 1 + this.pulse * 0.3;
                
                // Рисуем звезду
                ctx.fillStyle = `rgba(255, 255, 100, ${0.7 + this.pulse * 0.3})`;
                ctx.beginPath();
                for (let i = 0; i < 5; i++) {
                    const angle = (i / 5) * Math.PI * 2;
                    const outerRadius = this.width/2 * pulseSize;
                    const innerRadius = this.width/4 * pulseSize;
                    
                    // Внешняя точка
                    ctx.lineTo(
                        Math.cos(angle) * outerRadius,
                        Math.sin(angle) * outerRadius
                    );
                    
                    // Внутренняя точка
                    const nextAngle = angle + Math.PI / 5;
                    ctx.lineTo(
                        Math.cos(nextAngle) * innerRadius,
                        Math.sin(nextAngle) * innerRadius
                    );
                }
                ctx.closePath();
                ctx.fill();
                
                // Добавляем свечение
                ctx.fillStyle = `rgba(255, 255, 200, ${0.2 + this.pulse * 0.1})`;
                ctx.beginPath();
                ctx.arc(0, 0, this.width/2 * (pulseSize + 0.5), 0, Math.PI * 2);
                ctx.fill();
                
                ctx.restore();
            }
            
            isOffScreen() {
                return this.y > canvas.height;
            }
            
            collidesWith(player) {
                return (
                    player.x < this.x + this.width &&
                    player.x + player.width > this.x &&
                    player.y < this.y + this.height &&
                    player.y + player.height > this.y
                );
            }
        }

        // Создаем фоновые звезды
        for (let i = 0; i < 100; i++) {
            backgrounds.push(new BackgroundStar());
        }

        // Обработчики событий
        restartButton.addEventListener('click', restartGame);

        // Управление
        const keys = {
            ArrowLeft: false,
            ArrowRight: false,
            Shift: false
        };

        window.addEventListener('keydown', (e) => {
            if (e.key in keys) {
                keys[e.key] = true;
            }
            
            // Запуск игры по Shift
            if (e.key === 'Shift' && !gameActive) {
                if (startScreen.style.display !== 'none') {
                    startGame();
                } else if (gameOverScreen.style.display === 'flex') {
                    restartGame();
                }
            }


});

        window.addEventListener('keyup', (e) => {
            if (e.key in keys) {
                keys[e.key] = false;
            }
        });

        // Функции игры
        function startGame() {
            gameActive = true;
            startScreen.style.display = 'none';
            score = 0;
            lives = 3;
            speed = 3;
            starsCollected = 0;
            asteroids = [];
            stars = [];
            updateScore();
            updateLives();
            gameLoop();
        }

        function restartGame() {
            gameOverScreen.style.display = 'none';
            startGame();
        }

        function endGame() {
            gameActive = false;
            gameOverScreen.style.display = 'flex';
            finalScoreElement.textContent = `Очки: ${score}`;
        }

        function updateScore() {
            scoreElement.textContent = `Очки: ${score}`;
        }

        function updateLives() {
            livesElement.textContent = `Жизни: ${lives}`;
        }

        function spawnAsteroid() {
            if (Math.random() < 0.03) {
                asteroids.push(new Asteroid());
            }
        }

        function spawnStar() {
            if (Math.random() < 0.01) {
                stars.push(new Star());
            }
        }

        function updatePlayer() {
            if (keys.ArrowLeft && player.x > 0) {
                player.x -= player.speed;
            }
            if (keys.ArrowRight && player.x < canvas.width - player.width) {
                player.x += player.speed;
            }
        }

        function drawPlayer() {
            // Корпус корабля
            ctx.fillStyle = player.color;
            ctx.beginPath();
            ctx.moveTo(player.x + player.width/2, player.y);
            ctx.lineTo(player.x + player.width, player.y + player.height/2);
            ctx.lineTo(player.x + player.width/2, player.y + player.height);
            ctx.lineTo(player.x, player.y + player.height/2);
            ctx.closePath();
            ctx.fill();
            
            // Кабина
            ctx.fillStyle = '#aaffff';
            ctx.beginPath();
            ctx.arc(player.x + player.width/2, player.y + player.height/3, player.width/4, 0, Math.PI * 2);
            ctx.fill();
            
            // Двигатели
            ctx.fillStyle = '#ff6600';
            ctx.beginPath();
            ctx.moveTo(player.x + player.width/3, player.y + player.height);
            ctx.lineTo(player.x + player.width/2, player.y + player.height + 10);
            ctx.lineTo(player.x + player.width*2/3, player.y + player.height);
            ctx.closePath();
            ctx.fill();
            
            // Свечение двигателей
            const glowSize = 5 + Math.random() * 5;
            ctx.fillStyle = `rgba(255, 200, 0, ${0.5 + Math.random() * 0.3})`;
            ctx.beginPath();
            ctx.moveTo(player.x + player.width/3, player.y + player.height);
            ctx.lineTo(player.x + player.width/2, player.y + player.height + glowSize);
            ctx.lineTo(player.x + player.width*2/3, player.y + player.height);
            ctx.closePath();
            ctx.fill();
        }

        function checkCollisions() {
            // Проверка столкновений с астероидами
            for (let i = asteroids.length - 1; i >= 0; i--) {
                if (asteroids[i].collidesWith(player)) {
                    asteroids.splice(i, 1);
                    lives--;
                    updateLives();
                    
                    if (lives <= 0) {
                        endGame();
                    }
                }
            }
            
            // Проверка сбора звезд
            for (let i = stars.length - 1; i >= 0; i--) {
                if (stars[i].collidesWith(player)) {
                    stars.splice(i, 1);
                    score += 100;
                    starsCollected++;
                    updateScore();


// Увеличиваем сложность каждые 5 звезд
                    if (starsCollected % 5 === 0) {
                        speed += 0.5;
                    }
                }
            }
        }

        function gameLoop() {
            if (!gameActive) return;
            
            // Очистка canvas
            ctx.fillStyle = 'rgba(0, 5, 20, 0.2)';
            ctx.fillRect(0, 0, canvas.width, canvas.height);
            
            // Отрисовка фона
            backgrounds.forEach(star => {
                star.update();
                star.draw();
            });
            
            // Обновление и отрисовка игрока
            updatePlayer();
            drawPlayer();
            
            // Создание новых объектов
            spawnAsteroid();
            spawnStar();
            
            // Обновление и отрисовка астероидов
            asteroids.forEach((asteroid, index) => {
                asteroid.update();
                asteroid.draw();
                
                // Удаление астероидов за пределами экрана
                if (asteroid.isOffScreen()) {
                    asteroids.splice(index, 1);
                    score += 10;
                    updateScore();
                }
            });
            
            // Обновление и отрисовка звезд
            stars.forEach((star, index) => {
                star.update();
                star.draw();
                
                // Удаление звезд за пределами экрана
                if (star.isOffScreen()) {
                    stars.splice(index, 1);
                }
            });
            
            // Проверка столкновений
            checkCollisions();
            
            // Продолжение игрового цикла
            requestAnimationFrame(gameLoop);
        }
    </script>
</body>
</html>
