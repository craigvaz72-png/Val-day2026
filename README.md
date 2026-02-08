<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Be My Valentine?</title>
    <script src="https://cdn.jsdelivr.net/npm/canvas-confetti@1.6.0/dist/confetti.browser.min.js"></script>
    <style>
        body {
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            height: 100vh;
            margin: 0;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: #fff0f3;
            text-align: center;
            overflow: hidden;
            position: relative;
        }

        #quiz, #message {
            background: rgba(255, 255, 255, 0.95);
            padding: 30px;
            border-radius: 20px;
            box-shadow: 0 15px 35px rgba(255, 77, 109, 0.3);
            border: 2px solid #ffb3c1;
            max-width: 420px;
            z-index: 10;
            position: relative;
        }

        h1 { color: #ff4d6d; font-size: 1.8rem; margin: 15px 0 5px 0; }
        
        #countdown {
            color: #d00000;
            font-weight: bold;
            font-size: 1rem;
            margin-bottom: 15px;
            background: #ffe5ec;
            padding: 5px 15px;
            border-radius: 20px;
            display: inline-block;
        }

        .buttons { 
            margin-top: 20px; 
            display: flex; 
            gap: 15px; 
            align-items: center; 
            justify-content: center; 
        }

        button {
            padding: 12px 28px;
            font-size: 1.1rem;
            border: none;
            border-radius: 50px;
            cursor: pointer;
            transition: transform 0.2s, background-color 0.3s;
            font-weight: bold;
        }

        #yesBtn { background-color: #ff4d6d; color: white; }
        #noBtn { background-color: #cbd5e0; color: #4a5568; }
        
        #calBtn { 
            background-color: #4CAF50; 
            color: white; 
            margin-top: 20px;
            font-size: 0.9rem;
            display: inline-block;
            text-decoration: none;
            padding: 10px 20px;
            border-radius: 50px;
        }

        #message { display: none; }
        
        .page-img { 
            width: 100%; 
            max-height: 250px; 
            object-fit: cover; 
            border-radius: 15px; 
            border: 3px solid #ffb3c1;
        }
        
        .us-img { 
            width: 100%; 
            border-radius: 15px; 
            margin-top: 15px; 
            border: 4px solid #ff4d6d; 
        }

        .love-text { 
            font-size: 1.6rem; 
            font-weight: bold; 
            color: #d00000; 
            margin: 10px 0; 
        }

        .floating-heart {
            position: absolute;
            bottom: -50px;
            color: #ff4d6d;
            font-size: 20px;
            user-select: none;
            pointer-events: none;
            animation: moveHearts 5s linear infinite;
            opacity: 0.6;
        }

        @keyframes moveHearts {
            0% { transform: translateY(0) rotate(0deg); opacity: 1; }
            100% { transform: translateY(-110vh) rotate(360deg); opacity: 0; }
        }
    </style>
</head>
<body>

    <div id="quiz">
        <img class="page-img" src="https://cdn.discordapp.com/attachments/1469973091068149888/1469980263852277812/20260119_170806.jpg?ex=6989a14d&is=69884fcd&hm=2f7acdcf16a6af966fe9824720ccf3455aaffd6dd4a8bc1a8e12bb9fd7e1deef&" alt="Roses">
        <h1>Will you be my Valentine? 🌹</h1>
        <div id="countdown">Loading countdown...</div>
        <div class="buttons">
            <button id="yesBtn">Yes</button>
            <button id="noBtn">No</button>
        </div>
    </div>

    <div id="message">
        <h1>I knew you'd say yes! 🥰</h1>
        <p class="love-text">me love youuuu</p>
        <img class="us-img" src="https://cdn.discordapp.com/attachments/1469973091068149888/1469973280193646634/20260207_194812.jpg?ex=69899acc&is=6988494c&hm=fa1c3cd5e2267d6971d1f52ff9c43171a56aea85e373668849e4902ea86ce7a9&" alt="Us">
        <br>
        <a id="calBtn" href="#">🗓️ Add to Calendar</a>
    </div>

    <script>
        const yesBtn = document.getElementById('yesBtn');
        const noBtn = document.getElementById('noBtn');
        const quiz = document.getElementById('quiz');
        const message = document.getElementById('message');
        const countdownElement = document.getElementById('countdown');
        const calBtn = document.getElementById('calBtn');
        
        let yesSize = 1;

        function updateCountdown() {
            const now = new Date();
            const year = 2026; 
            let valentineDate = new Date(year, 1, 14); 

            const diff = valentineDate - now;
            const days = Math.floor(diff / (1000 * 60 * 60 * 24));
            const hours = Math.floor((diff / (1000 * 60 * 60)) % 24);

            if (days < 0) {
                countdownElement.innerHTML = "It's Valentine's Day! ❤️";
            } else {
                countdownElement.innerHTML = `${days} Days and ${hours} Hours to go! ⏳`;
            }
        }
        
        setInterval(updateCountdown, 1000);
        updateCountdown();

        noBtn.addEventListener('click', () => {
            yesSize += 0.5;
            yesBtn.style.transform = `scale(${yesSize})`;
            const phrases = ["Are you sure?", "Think again!", "Pwease?", "Wrong button!", "Don't say no!"];
            noBtn.innerText = phrases[Math.floor(Math.random() * phrases.length)];
        });

        yesBtn.addEventListener('click', () => {
            quiz.style.display = 'none';
            message.style.display = 'block';
            confetti({
                particleCount: 150,
                spread: 70,
                origin: { y: 0.6 },
                colors: ['#ff4d6d', '#ffffff', '#ffb3c1']
            });
        });

        // Calendar Event Creation
        calBtn.addEventListener('click', (e) => {
            e.preventDefault();
            const event = {
                title: "Valentine's Date! ❤️",
                start: "20260214T190000", // Feb 14, 2026 at 7 PM
                end: "20260214T220000"
            };
            const gCalUrl = `https://www.google.com/calendar/render?action=TEMPLATE&text=${encodeURIComponent(event.title)}&dates=${event.start}/${event.end}`;
            window.open(gCalUrl, '_blank');
        });

        function createHeart() {
            const heart = document.createElement('div');
            heart.classList.add('floating-heart');
            heart.innerHTML = '🌹'; 
            heart.style.left = Math.random() * 100 + 'vw';
            heart.style.animationDuration = (Math.random() * 3 + 2) + 's';
            document.body.appendChild(heart);
            setTimeout(() => heart.remove(), 5000);
        }
        setInterval(createHeart, 300);
    </script>
</body>
</html>
