<!DOCTYPE html>
<html lang="my">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kai Live Luxury Glass</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.2/css/all.min.css">
    <link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@900&family=Montserrat:wght@400;700&display=swap" rel="stylesheet">   
    <style>
        :root {
            --gold: #ffd700;
            --gold-light: #fff3a0;
            --blue: #3897f0;
            --glass: rgba(255, 255, 255, 0.03); /* Box အကြည်အတွက် */
            --border: rgba(255, 255, 255, 0.1);
        }
        /* ၁။ Live Background အမဲရောင် (Moving Gradient) */
        body {
            height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            margin: 0;
            overflow: hidden;
            background: linear-gradient(45deg, #000000, #1a1a1a, #0a0a0a, #000000);
            background-size: 400% 400%;
            animation: liveBg 10s ease infinite;
        }
        @keyframes liveBg {
            0% { background-position: 0% 50%; }
            50% { background-position: 100% 50%; }
            100% { background-position: 0% 50%; }
        }
        .flip-card {
            position: relative;
            width: 350px;
            height: 170px;
            perspective: 1200px;
        }
        .flip-card-inner {
            position: relative;
            width: 100%;
            height: 100%;
            transition: transform 0.8s cubic-bezier(0.4, 0, 0.2, 1);
            transform-style: preserve-3d;
            cursor: pointer;
        }
        .flip-card:hover .flip-card-inner {
            transform: rotateX(180deg);
        }
        /* ၂။ Box အကြည် (Glassmorphism) နဲ့ 3D Shadow */
        .front, .back {
            position: absolute;
            width: 100%;
            height: 100%;
            backface-visibility: hidden;
            display: flex;
            align-items: center;
            justify-content: center;
            border-radius: 30px;
            /* မှန်ကြည် Effect */
            background: var(--glass);
            backdrop-filter: blur(20px);
            -webkit-backdrop-filter: blur(20px);
            border: 1px solid var(--border);
            box-shadow: 0 25px 45px rgba(0,0,0,0.5);
        }
        /* ရှေ့ဘက်: KAI */
        .front {
            gap: 15px;
        }
      .name-txt {
            font-family: 'Orbitron', sans-serif;
            font-size: 55px;
            background: linear-gradient(to bottom, var(--gold-light), var(--gold));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            letter-spacing: 8px;
            filter: drop-shadow(0 0 10px rgba(255, 215, 0, 0.3));
        }
        .blue-mark {
            font-size: 32px;
            color: var(--blue);
            filter: drop-shadow(0 0 15px var(--blue));
        }
        /* နောက်ဘက်: Telegram */
        .back {
            transform: rotateX(180deg);
            flex-direction: column;
            text-decoration: none;
            background: rgba(0, 0, 0, 0.2); /* ပိုကြည်အောင် */
        }
        .tg-icon {
            font-size: 48px;
            color: #fff;
            margin-bottom: 8px;
            filter: drop-shadow(0 0 15px #0088cc);
        }
        .tg-user-title {
            font-family: 'Montserrat', sans-serif;
            font-weight: 700;
            color: #fff;
            font-size: 20px;
            letter-spacing: 1px;
        }
        .tg-id {
            font-family: 'Montserrat', sans-serif;
            font-size: 14px;
            color: var(--gold);
            margin-top: 8px;
            background: rgba(255, 215, 0, 0.1);
            padding: 6px 18px;
            border-radius: 20px;
            border: 1px solid rgba(255, 215, 0, 0.3);
        }
        /* ၃။ Animated Border Glow ဖျော့ဖျော့လေး */
        .flip-card::after {
            content: '';
            position: absolute;
            inset: -1px;
            background: linear-gradient(45deg, transparent, rgba(255,215,0,0.2), transparent);
            border-radius: 30px;
            z-index: -1;
            filter: blur(5px);
        }
        /* Luxury Vibration */
        .flip-card:hover .tg-icon {
            animation: lux-shake 0.6s infinite ease-in-out;
        }
        @keyframes lux-shake {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-5px); }
        }
    </style>
</head>
<body>
    <div class="flip-card">
        <div class="flip-card-inner">         
            <div class="front">
                <h1 class="name-txt">KIM</h1>
                <i class="fa-solid fa-circle-check blue-mark"></i>
            </div>
            <a href="https://t.me/KCAKE7" target="_blank" class="back">
                <i class="fa-brands fa-telegram tg-icon"></i>
                <div class="tg-user-title">KIM OFFICIAL</div>
                <div class="tg-id">@KCAKE7</div>
                <div style="font-size: 8px; color: #fff; opacity: 0.4; margin-top: 10px; letter-spacing: 3px;">VERIFIED</div>
            </a>
        </div>
    </div>

</body>
</html>

