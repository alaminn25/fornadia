<!DOCTYPE html>
<html>
<head>
    <title>For Nadia ❤️</title>
    <style>
        body {
            margin: 0;
            padding: 0;
            background: linear-gradient(to right, #ff9a9e, #fecfef);
            overflow: hidden;
            font-family: Arial, sans-serif;
            text-align: center;
            color: white;
        }

        h1 {
            margin-top: 100px;
            font-size: 45px;
            animation: glow 2s infinite alternate;
        }

        p {
            font-size: 20px;
        }

        @keyframes glow {
            from { text-shadow: 0 0 10px white; }
            to { text-shadow: 0 0 30px red; }
        }

        .btn {
            padding: 15px 30px;
            font-size: 20px;
            border: none;
            border-radius: 30px;
            background-color: red;
            color: white;
            cursor: pointer;
            transition: 0.3s;
        }

        .btn:hover {
            background-color: darkred;
            transform: scale(1.1);
        }

        .hidden {
            display: none;
            font-size: 28px;
            margin-top: 20px;
            animation: fadeIn 2s;
        }

        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }

        .heart {
            position: absolute;
            color: red;
            font-size: 20px;
            animation: float 6s linear infinite;
        }

        @keyframes float {
            0% {
                transform: translateY(100vh);
                opacity: 1;
            }
            100% {
                transform: translateY(-10vh);
                opacity: 0;
            }
        }
    </style>
</head>
<body>

    <h1>Happy Valentine's Day Nadia ❤️</h1>
    <p>You are the most beautiful part of my life 💕</p>

    <button class="btn" onclick="showLove()">Click for Surprise 🎁</button>

    <div id="loveMessage" class="hidden">
        I LOVE YOU SO MUCH MY BIBIJAAN NADIA 💖<br>
        You are my heart,mother of my kids, my happiness, my everything 💞
    </div>

    <script>
        function showLove() {
            document.getElementById("loveMessage").style.display = "block";
        }

        function createHeart() {
            const heart = document.createElement("div");
            heart.classList.add("heart");
            heart.innerHTML = "💖";
            heart.style.left = Math.random() * 100 + "vw";
            heart.style.animationDuration = (Math.random() * 3 + 3) + "s";
            document.body.appendChild(heart);

            setTimeout(() => {
                heart.remove();
            }, 6000);
        }

        setInterval(createHeart, 300);
    </script>

</body>
</html>