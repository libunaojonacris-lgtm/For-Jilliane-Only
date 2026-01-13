# For-Jilliane-Only
Only For Jilliane's Eyes
<!DOCTYPE html>
<html lang="fil">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Para sa Iyo</title>
    <style>
        :root {
            --primary-pink: #ff6b6b;
            --soft-rose: #fff5f5;
            --deep-red: #c0392b;
            --gold: #d4af37;
        }

        * { box-sizing: border-box; }

        body {
            font-family: 'Georgia', serif; /* More romantic font */
            background: #fdf2f2;
            margin: 0;
            padding: 20px;
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            overflow-x: hidden;
        }

        /* Floating Animation */
        .floating-element {
            position: fixed;
            pointer-events: none;
            z-index: 0;
            will-change: transform;
            animation: floatUp 6s linear forwards;
        }

        @keyframes floatUp {
            0% { transform: translateY(110vh) scale(0.5); opacity: 0; }
            20% { opacity: 0.8; }
            100% { transform: translateY(-10vh) scale(1.2); opacity: 0; }
        }

        .envelope {
            width: 100%;
            max-width: 400px;
            background: white;
            padding: 40px 25px;
            border-radius: 5px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
            position: relative;
            z-index: 2;
            text-align: center;
            border: 1px solid #eee;
        }

        /* Wax Seal Style Button */
        .wax-seal {
            width: 80px;
            height: 80px;
            background: var(--deep-red);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--gold);
            font-size: 40px;
            margin: 20px auto;
            cursor: pointer;
            box-shadow: 0 4px 10px rgba(0,0,0,0.3);
            border: 4px double var(--gold);
            transition: transform 0.3s;
        }

        .wax-seal:active { transform: scale(0.9); }

        .letter-content {
            display: none;
            animation: fadeIn 2s ease-in;
            text-align: left;
            line-height: 1.8;
            color: #444;
        }

        h2 {
            text-align: center;
            color: var(--deep-red);
            font-size: 1.5rem;
            margin-bottom: 25px;
        }

        .heartfelt-text {
            font-style: italic;
            border-left: 3px solid var(--primary-pink);
            padding-left: 15px;
            margin: 20px 0;
        }

        .closing {
            margin-top: 30px;
            text-align: right;
            font-weight: bold;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }

        /* Animated Sparkles */
        .sparkle {
            position: absolute;
            width: 5px;
            height: 5px;
            background: var(--gold);
            border-radius: 50%;
            animation: twinkle 1s infinite;
        }

        @keyframes twinkle {
            0%, 100% { opacity: 0; transform: scale(0.5); }
            50% { opacity: 1; transform: scale(1.2); }
        }
    </style>
</head>
<body>

    <div class="envelope" id="envelope">
        <div id="closedState">
            <h1 style="font-size: 1.2rem; color: #888;">May kaunting mensahe para sa iyo...</h1>
            <div class="wax-seal" onclick="openLetter()">❤</div>
            <p style="font-size: 0.8rem; color: #aaa;">(Pindutin ang puso para buksan)</p>
        </div>

        <div class="letter-content" id="letterBody">
            <h2>Jilliane,</h2>
            
            <p>Matagal ko nang gustong sabihin ito, ngunit tila laging nauubusan ng salita ang aking puso sa tuwing nandiyan ka. Ayaw ko nang itago pa ang nararamdaman ko.</p>
            
            <p>Salamat dahil naging bahagi ka ng buhay ko. Ang bawat pagkakataon na nakakausap o nakakasama kita ay nagsisilbing liwanag sa kahit anong madilim na araw ko. Hindi lang basta paghanga ang nararamdaman ko—ito ay isang malalim na pasasalamat na nakilala ko ang isang taong katulad mo.</p>
            
            <div class="heartfelt-text">
                "Ikaw yung klase ng tao na hindi kailangang magsikap para maging espesyal, dahil sa mga mata ko, sapat na yung ikaw lang."
            </div>

            <p>Gusto lang kitang pasalamatan sa pagiging ikaw. Kung ano man ang maging tugon ng tadhana, sapat na sa akin na nalaman mo ang katotohanang ito: Mahalaga ka sa akin, higit pa sa inaakala mo.</p>

            <div class="closing">
                Laging nagmamahal,<br>
                <span style="color: var(--deep-red);">h2</span>
            </div>
            
            <div style="text-align:center; margin-top:20px; font-size: 2rem;">🌹</div>
        </div>
    </div>

    <script>
        function openLetter() {
            document.getElementById('closedState').style.display = 'none';
            document.getElementById('letterBody').style.display = 'block';
            document.getElementById('envelope').style.border = 'none';
            document.getElementById('envelope').style.background = 'white';
            
            // Start heavy celebration
            setInterval(createFloatingElement, 300);
        }

        function createFloatingElement() {
            const el = document.createElement('div');
            el.className = 'floating-element';
            
            const types = ['❤', '💖', '✨', '🌸', '🍂'];
            el.innerHTML = types[Math.floor(Math.random() * types.length)];
            
            el.style.left = Math.random() * 100 + 'vw';
            el.style.fontSize = (Math.random() * 20 + 10) + 'px';
            el.style.color = Math.random() > 0.5 ? '#ff6b6b' : '#d4af37';
            
            document.body.appendChild(el);
            
            setTimeout(() => {
                el.remove();
            }, 6000);
        }

        // Add subtle background movement
        document.addEventListener('mousemove', (e) => {
            const moveX = (e.clientX - window.innerWidth/2) / 50;
            const moveY = (e.clientY - window.innerHeight/2) / 50;
            document.getElementById('envelope').style.transform = `translate(${moveX}px, ${moveY}px)`;
        });
    </script>
</body>
</html>
