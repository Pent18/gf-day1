<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Happy GF Day!</title>
    <style>
        body {
            background: radial-gradient(ellipse at top left, #ffd6e0 50%, #ffe5ec 100%);
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            font-family: 'Comic Sans MS', 'Cursive', sans-serif;
            margin: 0;
            overflow-x: hidden;
        }
        .main-border {
            background: #fff8fc;
            border-radius: 48px;
            box-shadow: 0 10px 40px rgba(255, 182, 193, 0.22);
            padding: 54px 42px 36px 42px;
            text-align: center;
            border: 4px double #ffb3c6;
            max-width: 560px;
            position: relative;
            z-index: 2;
            animation: floatUp 1.8s cubic-bezier(.22,.68,.38,1.1);
        }
        @keyframes floatUp {
            from { transform: translateY(50px) scale(0.98); opacity: 0; }
            to { transform: translateY(0) scale(1); opacity: 1; }
        }
        h1 {
            color: #ff5e9c;
            font-size: 3em;
            margin-bottom: 8px;
            margin-top: 0;
            letter-spacing: 2px;
            text-shadow: 0 4px 14px #ffe1f2;
            animation: popIn 1s 0.5s cubic-bezier(.2,1.3,.3,1) both;
        }
        @keyframes popIn {
            0% { transform: scale(0.85); opacity: 0; }
            60% { transform: scale(1.12); opacity: 1;}
            95% { transform: scale(0.97);}
            100% { transform: scale(1);}
        }
        p {
            font-size: 1.35em;
            color: #e75480;
            margin-top: 0;
            margin-bottom: 20px;
            opacity: 0;
            animation: fadeInMsg 1.2s 1.1s both;
        }
        @keyframes fadeInMsg {
            from { opacity: 0; transform: translateY(15px);}
            to   { opacity: 1; transform: translateY(0);}
        }
        .flower-garden {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 18px;
            margin-top: 30px;
            margin-bottom: 10px;
        }
        /* Animate each flower in with a delay */
        .flower {
            width: 58px;
            height: 58px;
            opacity: 0;
            transform: scale(0.85) translateY(40px);
            animation: flowerPop 0.8s cubic-bezier(.22,1.6,.46,1) forwards;
            will-change: transform, opacity;
        }
        /* Staggered animation delays for flowers */
        .flower:nth-child(1) { animation-delay: 1.2s;}
        .flower:nth-child(2) { animation-delay: 1.32s;}
        .flower:nth-child(3) { animation-delay: 1.44s;}
        .flower:nth-child(4) { animation-delay: 1.56s;}
        .flower:nth-child(5) { animation-delay: 1.68s;}
        .flower:nth-child(6) { animation-delay: 1.8s;}
        .flower:nth-child(7) { animation-delay: 1.92s;}
        .flower:nth-child(8) { animation-delay: 2.04s;}
        .flower:nth-child(9) { animation-delay: 2.16s;}
        .flower:nth-child(10) { animation-delay: 2.28s;}

        @keyframes flowerPop {
            0% { opacity: 0; transform: scale(0.85) translateY(40px);}
            70% { opacity: 1; transform: scale(1.13) translateY(-8px);}
            100% { opacity: 1; transform: scale(1) translateY(0);}
        }
        .flower:hover {
            transform: scale(1.13) rotate(-8deg) !important;
            filter: brightness(1.15);
            z-index: 1;
        }
        .flowers-bg {
            position: absolute;
            left: 0; right: 0; top: 0; bottom: 0;
            z-index: 1;
            pointer-events: none;
        }
        /* Animated floating flowers for background */
        .float-flower {
            position: absolute;
            opacity: 0.21;
            pointer-events: none;
            z-index: 0;
            animation: floatFlower 12s linear infinite alternate;
        }
        .float1 { top: 28px; left: 12vw; width: 44px; transform: rotate(8deg); animation-delay: 0s;}
        .float2 { top: 90px; right: 10vw; width: 64px; transform: rotate(-17deg); animation-delay: 2s;}
        .float3 { bottom: 32px; left: 7vw; width: 52px; transform: rotate(24deg); animation-delay: 5s;}
        .float4 { bottom: 48px; right: 10vw; width: 38px; transform: rotate(-12deg); animation-delay: 4s;}
        .float5 { top: 60vh; left: 0; width: 50px; animation-delay: 1.5s;}
        .float6 { bottom: 0; right: 0; width: 80px; transform: rotate(15deg); animation-delay: 7s;}
        .float7 { top: 38vh; right: 3vw; width: 55px; transform: rotate(-36deg); animation-delay: 3.5s;}
        @keyframes floatFlower {
            0% { transform: translateY(0) scale(1) rotate(0deg);}
            10% { transform: translateY(-8px) scale(1.04) rotate(5deg);}
            25% { transform: translateY(-10px) scale(1.09) rotate(10deg);}
            50% { transform: translateY(7px) scale(1.03) rotate(-3deg);}
            75% { transform: translateY(-5px) scale(1.09) rotate(-8deg);}
            100% { transform: translateY(0) scale(1) rotate(0deg);}
        }
        /* Vining border animation */
        .vine {
            position: absolute;
            left: -60px;
            bottom: -60px;
            width: 260px;
            z-index: 0;
            opacity: 0.6;
            animation: vineGrow 2.2s cubic-bezier(.3,1.3,.4,1) both;
        }
        .vine2 {
            left: unset;
            right: -60px;
            transform: scaleX(-1);
            animation-delay: 0.5s;
        }
        @keyframes vineGrow {
            from { opacity: 0; stroke-dasharray: 800; stroke-dashoffset: 800;}
            to { opacity: 0.6; stroke-dasharray: 800; stroke-dashoffset: 0;}
        }
    </style>
</head>
<body>
    <div class="flowers-bg">
        <!-- Decorative animated floating flowers (background) -->
        <span class="float-flower float1">
            <!-- Pink daisy -->
            <svg viewBox="0 0 48 48" class="flower"><ellipse cx="24" cy="13" rx="7" ry="17" fill="#ffb3c6"/><ellipse cx="24" cy="35" rx="7" ry="17" fill="#ffb3c6" /><ellipse cx="35" cy="24" rx="17" ry="7" fill="#ffb3c6"/><ellipse cx="13" cy="24" rx="17" ry="7" fill="#ffb3c6"/><circle cx="24" cy="24" r="6" fill="#fff0f6" /></svg>
        </span>
        <span class="float-flower float2">
            <!-- Blue petal flower -->
            <svg viewBox="0 0 48 48" class="flower"><ellipse cx="24" cy="7" rx="5" ry="10" fill="#bee3ff"/><ellipse cx="7" cy="24" rx="10" ry="5" fill="#bee3ff"/><ellipse cx="41" cy="24" rx="10" ry="5" fill="#bee3ff"/><ellipse cx="24" cy="41" rx="5" ry="10" fill="#bee3ff"/><circle cx="24" cy="24" r="7" fill="#dbeafe" /><circle cx="24" cy="24" r="3.5" fill="#fff" /></svg>
        </span>
        <span class="float-flower float3">
            <!-- Yellow daffodil -->
            <svg viewBox="0 0 48 48" class="flower"><ellipse cx="24" cy="7" rx="6" ry="11" fill="#ffe066"/><ellipse cx="7" cy="24" rx="11" ry="6" fill="#ffe066"/><ellipse cx="41" cy="24" rx="11" ry="6" fill="#ffe066"/><ellipse cx="24" cy="41" rx="6" ry="11" fill="#ffe066"/><circle cx="24" cy="24" r="8" fill="#ffd43b" /><circle cx="24" cy="24" r="4" fill="#fffbe0" /></svg>
        </span>
        <span class="float-flower float4">
            <!-- Purple flower -->
            <svg viewBox="0 0 48 48" class="flower"><ellipse cx="24" cy="10" rx="6" ry="13" fill="#dab6f6"/><ellipse cx="10" cy="24" rx="13" ry="6" fill="#dab6f6"/><ellipse cx="38" cy="24" rx="13" ry="6" fill="#dab6f6"/><ellipse cx="24" cy="38" rx="6" ry="13" fill="#dab6f6"/><circle cx="24" cy="24" r="6" fill="#fff0f6" /><circle cx="24" cy="24" r="3" fill="#e0c3fc" /></svg>
        </span>
        <span class="float-flower float5">
            <!-- Red flower -->
            <svg viewBox="0 0 48 48" class="flower"><ellipse cx="24" cy="11" rx="7" ry="15" fill="#ff7171"/><ellipse cx="12" cy="24" rx="15" ry="7" fill="#ff7171"/><ellipse cx="36" cy="24" rx="15" ry="7" fill="#ff7171"/><ellipse cx="24" cy="37" rx="7" ry="15" fill="#ff7171"/><circle cx="24" cy="24" r="8" fill="#fff0f6" /><circle cx="24" cy="24" r="4" fill="#ffe5ec" /></svg>
        </span>
        <span class="float-flower float6">
            <!-- White flower -->
            <svg viewBox="0 0 48 48" class="flower"><ellipse cx="24" cy="8" rx="8" ry="14" fill="#fff"/><ellipse cx="8" cy="24" rx="14" ry="8" fill="#fff"/><ellipse cx="40" cy="24" rx="14" ry="8" fill="#fff"/><ellipse cx="24" cy="40" rx="8" ry="14" fill="#fff"/><circle cx="24" cy="24" r="8" fill="#fff0f6" /><circle cx="24" cy="24" r="3.5" fill="#ffb3c6" /></svg>
        </span>
        <span class="float-flower float7">
            <!-- Orange flower -->
            <svg viewBox="0 0 48 48" class="flower"><ellipse cx="24" cy="9" rx="7" ry="12" fill="#ffb86b"/><ellipse cx="11" cy="24" rx="12" ry="7" fill="#ffb86b"/><ellipse cx="37" cy="24" rx="12" ry="7" fill="#ffb86b"/><ellipse cx="24" cy="39" rx="7" ry="12" fill="#ffb86b"/><circle cx="24" cy="24" r="7" fill="#fff0f6" /><circle cx="24" cy="24" r="4" fill="#ffe5ec" /></svg>
        </span>
        <!-- Decorative vines -->
        <svg class="vine" viewBox="0 0 200 160">
            <path d="M10 150 Q60 120 80 120 Q150 110 180 20" stroke="#78c850" stroke-width="7" fill="none"
                style="stroke-dasharray:800;stroke-dashoffset:800;animation: vineGrow 2.2s cubic-bezier(.3,1.3,.4,1) both;"/>
            <ellipse cx="30" cy="130" rx="12" ry="5" fill="#88d47a"/>
            <ellipse cx="63" cy="119" rx="7" ry="12" fill="#7ed957"/>
            <ellipse cx="110" cy="113" rx="9" ry="6" fill="#b7e2a7"/>
            <ellipse cx="170" cy="30" rx="13" ry="6" fill="#78c850"/>
        </svg>
        <svg class="vine vine2" viewBox="0 0 200 160">
            <path d="M10 150 Q60 120 80 120 Q150 110 180 20" stroke="#78c850" stroke-width="7" fill="none"
                style="stroke-dasharray:800;stroke-dashoffset:800;animation: vineGrow 2.2s 0.5s cubic-bezier(.3,1.3,.4,1) both;"/>
            <ellipse cx="30" cy="130" rx="12" ry="5" fill="#88d47a"/>
            <ellipse cx="63" cy="119" rx="7" ry="12" fill="#7ed957"/>
            <ellipse cx="110" cy="113" rx="9" ry="6" fill="#b7e2a7"/>
            <ellipse cx="170" cy="30" rx="13" ry="6" fill="#78c850"/>
        </svg>
    </div>
    <div class="main-border">
        <h1>Happy GF Day</h1>
        <p>
            Mwa Mwa Mwa Mwa Mwa Mwa<br>
            Mwa Mwa Mwa!
        </p>
        <div class="flower-garden">
            <!-- Row of various SVG flowers, animated in -->
            <svg class="flower" viewBox="0 0 48 48">
              <ellipse cx="24" cy="11" rx="7" ry="15" fill="#ffb3c6"/>
              <ellipse cx="12" cy="24" rx="15" ry="7" fill="#ffb3c6"/>
              <ellipse cx="36" cy="24" rx="15" ry="7" fill="#ffb3c6"/>
              <ellipse cx="24" cy="37" rx="7" ry="15" fill="#ffb3c6"/>
              <circle cx="24" cy="24" r="8" fill="#fff0f6" />
              <circle cx="24" cy="24" r="4" fill="#ffd6e0" />
            </svg>
            <svg class="flower" viewBox="0 0 48 48">
              <ellipse cx="24" cy="7" rx="5" ry="10" fill="#bee3ff"/>
              <ellipse cx="7" cy="24" rx="10" ry="5" fill="#bee3ff"/>
              <ellipse cx="41" cy="24" rx="10" ry="5" fill="#bee3ff"/>
              <ellipse cx="24" cy="41" rx="5" ry="10" fill="#bee3ff"/>
              <circle cx="24" cy="24" r="7" fill="#dbeafe" />
              <circle cx="24" cy="24" r="3.5" fill="#fff" />
            </svg>
            <svg class="flower" viewBox="0 0 48 48">
              <ellipse cx="24" cy="8" rx="8" ry="14" fill="#fff"/>
              <ellipse cx="8" cy="24" rx="14" ry="8" fill="#fff"/>
              <ellipse cx="40" cy="24" rx="14" ry="8" fill="#fff"/>
              <ellipse cx="24" cy="40" rx="8" ry="14" fill="#fff"/>
              <circle cx="24" cy="24" r="8" fill="#fff0f6" />
              <circle cx="24" cy="24" r="3.5" fill="#ffb3c6" />
            </svg>
            <svg class="flower" viewBox="0 0 48 48">
              <ellipse cx="24" cy="9" rx="7" ry="12" fill="#ffb86b"/>
              <ellipse cx="11" cy="24" rx="12" ry="7" fill="#ffb86b"/>
              <ellipse cx="37" cy="24" rx="12" ry="7" fill="#ffb86b"/>
              <ellipse cx="24" cy="39" rx="7" ry="12" fill="#ffb86b"/>
              <circle cx="24" cy="24" r="7" fill="#fff0f6" />
              <circle cx="24" cy="24" r="4" fill="#ffe5ec" />
            </svg>
            <svg class="flower" viewBox="0 0 48 48">
              <ellipse cx="24" cy="7" rx="6" ry="11" fill="#ffe066"/>
              <ellipse cx="7" cy="24" rx="11" ry="6" fill="#ffe066"/>
              <ellipse cx="41" cy="24" rx="11" ry="6" fill="#ffe066"/>
              <ellipse cx="24" cy="41" rx="6" ry="11" fill="#ffe066"/>
              <circle cx="24" cy="24" r="8" fill="#ffd43b" />
              <circle cx="24" cy="24" r="4" fill="#fffbe0" />
            </svg>
            <svg class="flower" viewBox="0 0 48 48">
              <ellipse cx="24" cy="10" rx="6" ry="13" fill="#dab6f6"/>
              <ellipse cx="10" cy="24" rx="13" ry="6" fill="#dab6f6"/>
              <ellipse cx="38" cy="24" rx="13" ry="6" fill="#dab6f6"/>
              <ellipse cx="24" cy="38" rx="6" ry="13" fill="#dab6f6"/>
              <circle cx="24" cy="24" r="6" fill="#fff0f6" />
              <circle cx="24" cy="24" r="3" fill="#e0c3fc" />
            </svg>
            <svg class="flower" viewBox="0 0 48 48">
              <ellipse cx="24" cy="13" rx="7" ry="17" fill="#ffb3c6"/>
              <ellipse cx="24" cy="35" rx="7" ry="17" fill="#ffb3c6" />
              <ellipse cx="35" cy="24" rx="17" ry="7" fill="#ffb3c6"/>
              <ellipse cx="13" cy="24" rx="17" ry="7" fill="#ffb3c6"/>
              <circle cx="24" cy="24" r="6" fill="#fff0f6" />
            </svg>
            <svg class="flower" viewBox="0 0 48 48">
              <ellipse cx="24" cy="11" rx="11" ry="7" fill="#f1c40f"/>
              <ellipse cx="24" cy="37" rx="11" ry="7" fill="#f1c40f"/>
              <ellipse cx="11" cy="24" rx="7" ry="11" fill="#f1c40f"/>
              <ellipse cx="37" cy="24" rx="7" ry="11" fill="#f1c40f"/>
              <circle cx="24" cy="24" r="7" fill="#fae588" />
              <circle cx="24" cy="24" r="2.5" fill="#fffbe0" />
            </svg>
            <svg class="flower" viewBox="0 0 48 48">
              <ellipse cx="24" cy="13" rx="6" ry="15" fill="#fda4af"/>
              <ellipse cx="24" cy="35" rx="6" ry="15" fill="#fda4af"/>
              <ellipse cx="36" cy="24" rx="15" ry="6" fill="#fda4af"/>
              <ellipse cx="12" cy="24" rx="15" ry="6" fill="#fda4af"/>
              <circle cx="24" cy="24" r="6" fill="#fee2e2" />
              <circle cx="24" cy="24" r="2.5" fill="#ffb3c6" />
            </svg>
            <svg class="flower" viewBox="0 0 48 48">
              <ellipse cx="24" cy="12" rx="8" ry="14" fill="#b2f7ef"/>
              <ellipse cx="24" cy="36" rx="8" ry="14" fill="#b2f7ef"/>
              <ellipse cx="12" cy="24" rx="14" ry="8" fill="#b2f7ef"/>
              <ellipse cx="36" cy="24" rx="14" ry="8" fill="#b2f7ef"/>
              <circle cx="24" cy="24" r="7" fill="#fff" />
              <circle cx="24" cy="24" r="3.5" fill="#dbeafe" />
            </svg>
            <svg class="flower" viewBox="0 0 48 48">
              <ellipse cx="24" cy="12" rx="7" ry="13" fill="#fbc2eb"/>
              <ellipse cx="24" cy="36" rx="7" ry="13" fill="#fbc2eb"/>
              <ellipse cx="36" cy="24" rx="13" ry="7" fill="#fbc2eb"/>
              <ellipse cx="12" cy="24" rx="13" ry="7" fill="#fbc2eb"/>
              <circle cx="24" cy="24" r="5.5" fill="#ffeeff" />
              <circle cx="24" cy="24" r="2.5" fill="#ffb3c6" />
            </svg>
        </div>
    </div>
</body>
</html>
