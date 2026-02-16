<!DOCTYPE html>  
<html lang="ar">  
<head>  
    <meta charset="UTF-8">  
    <meta name="viewport" content="width=device-width, initial-scale=1.0">  
    <title>Our Special Song ❤️</title>  
    <style>  
        body {  
            margin: 0;  
            padding: 0;  
            display: flex;  
            justify-content: center;  
            align-items: center;  
            height: 100vh;  
            background: linear-gradient(135deg, #ffafbd, #ffc3a0);  
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;  
            overflow: hidden;  
            text-align: center;  
        }  
  
        .container {  
            background: rgba(255, 255, 255, 0.2);  
            backdrop-filter: blur(10px);  
            padding: 40px;  
            border-radius: 20px;  
            box-shadow: 0 8px 32px rgba(0, 0, 0, 0.1);  
            border: 1px solid rgba(255, 255, 255, 0.3);  
            z-index: 10;  
        }  
  
        h1 { color: white; margin-bottom: 20px; text-shadow: 2px 2px 4px rgba(0,0,0,0.2); }  
  
        .play-btn {  
            background: white;  
            color: #ff6b6b;  
            border: none;  
            padding: 15px 30px;  
            font-size: 18px;  
            border-radius: 50px;  
            cursor: pointer;  
            transition: transform 0.3s ease;  
            font-weight: bold;  
        }  
  
        .play-btn:hover { transform: scale(1.1); }  
  
        /* انيميشن القلوب اللي في الخلفية */  
        .heart {  
            position: absolute;  
            color: rgba(255, 255, 255, 0.5);  
            font-size: 20px;  
            animation: move 6s linear infinite;  
            top: -10%;  
        }  
  
        @keyframes move {  
            to { transform: translateY(110vh) rotate(360deg); }  
        }  
    </style>  
</head>  
<body>  
  
    <div class="container">  
        <h1>For You... ❤️</h1>  
        <p style="color: white;">اضغط عشان تسمع الأغنية</p>  
        <button class="play-btn" onclick="playMusic()">▶ Play Song</button>  
        <audio id="myAudio">  
            <source src="song.mp3" type="audio/mpeg">  
        </audio>  
    </div>  
  
    <script>  
        function playMusic() {  
            var audio = document.getElementById("myAudio");  
            audio.play();  
            document.querySelector('.play-btn').innerText = "Playing... 🎵";  
        }  
  
        // صنع قلوب بتنزل من فوق بشكل عشوائي  
        function createHeart() {  
            const heart = document.createElement('div');  
            heart.classList.add('heart');  
            heart.innerHTML = '❤️';  
            heart.style.left = Math.random() * 100 + 'vw';  
            heart.style.animationDuration = Math.random() * 3 + 3 + 's';  
            document.body.appendChild(heart);  
            setTimeout(() => { heart.remove(); }, 6000);  
        }  
        setInterval(createHeart, 300);  
    </script>  
</body>  
</html>  
