
<!DOCTYPE html>
<html lang="fa" dir="rtl">

<head>
    <meta charset="UTF-8">
    <meta name="viewport"
          content="width=device-width, initial-scale=1.0">

    <title>روز پدر مبارک ❤️</title>

    <style>

        * {
            box-sizing: border-box;
        }

        body {
            margin: 0;
            min-height: 100vh;

            display: flex;
            justify-content: center;
            align-items: center;

            padding: 20px;

            font-family: Tahoma, sans-serif;
            color: white;

            background:
                radial-gradient(
                    circle at 15% 20%,
                    rgba(255, 190, 30, 0.35),
                    transparent 35%
                ),
                radial-gradient(
                    circle at 85% 80%,
                    rgba(255, 150, 0, 0.2),
                    transparent 35%
                ),
                linear-gradient(
                    120deg,
                    #bd8500,
                    #4a3500,
                    #111111
                );

            background-size: 200% 200%;

            animation: backgroundMove 12s ease-in-out infinite alternate;

            overflow-x: hidden;
        }


        /* نورهای شناور پس زمینه */

        body::before,
        body::after {
            content: "";

            position: fixed;

            width: 250px;
            height: 250px;

            border-radius: 50%;

            background: rgba(255, 190, 40, 0.18);

            filter: blur(80px);

            pointer-events: none;

            animation: lightFloat 8s ease-in-out infinite alternate;
        }

        body::before {
            top: 5%;
            left: 5%;
        }

        body::after {
            bottom: 5%;
            right: 5%;

            animation-delay: 2s;
        }


        /* کارت اصلی */

        .card {

            position: relative;

            width: 380px;
            max-width: 100%;

            padding: 45px 30px;

            text-align: center;

            border-radius: 28px;

            background:
                linear-gradient(
                    135deg,
                    rgba(255,255,255,0.22),
                    rgba(255,255,255,0.06),
                    rgba(255,255,255,0.12)
                );

            backdrop-filter: blur(24px) saturate(160%);
            -webkit-backdrop-filter: blur(24px) saturate(160%);

            border: 1px solid rgba(255,255,255,0.25);

            box-shadow:
                0 20px 60px rgba(0,0,0,0.35),
                inset 0 1px 1px rgba(255,255,255,0.4),
                inset 0 -1px 1px rgba(255,255,255,0.08);

            overflow: hidden;

            animation:
                cardAppear 1.3s cubic-bezier(.16,1,.3,1) both,
                cardFloat 5s ease-in-out 1.3s infinite;

            transition:
                background 0.5s ease,
                border 0.5s ease,
                box-shadow 0.5s ease;
        }


        /* انعکاس نور روی شیشه */

        .card::before {

            content: "";

            position: absolute;

            top: -100%;
            left: -150%;

            width: 70%;
            height: 300%;

            background: linear-gradient(
                90deg,
                transparent,
                rgba(255,255,255,0.15),
                rgba(255,255,255,0.35),
                transparent
            );

            transform: rotate(25deg);

            animation: glassShine 6s ease-in-out infinite;

            pointer-events: none;
        }


        /* نور حاشیه کارت */

        .card::after {

            content: "";

            position: absolute;

            inset: 0;

            border-radius: inherit;

            border: 1px solid transparent;

            background: linear-gradient(
                135deg,
                rgba(255,255,255,0.4),
                transparent 40%,
                rgba(255,195,70,0.25)
            ) border-box;

            -webkit-mask:
                linear-gradient(#fff 0 0) padding-box,
                linear-gradient(#fff 0 0);

            -webkit-mask-composite: xor;
            mask-composite: exclude;

            pointer-events: none;
        }


        /* عنوان */

        .card h1 {

            position: relative;
            z-index: 1;

            font-size: 26px;

            color: #fff5d5;

            text-shadow:
                0 0 15px rgba(255,200,80,0.4),
                0 3px 15px rgba(0,0,0,0.2);

            margin-bottom: 30px;

            animation: textAppear 1s ease 0.7s both;
        }


        /* متن تبریک */

        .card p {

            position: relative;
            z-index: 1;

            font-size: 16px;

            line-height: 2.2;

            color: rgba(255,255,255,0.92);

            animation: textAppear 1s ease 1.1s both;
        }


        /* افکت موس */

        .card:hover {

            background: rgba(255,255,255,0.18);

            border-color: rgba(255,255,255,0.45);

            box-shadow:
                0 25px 70px rgba(0,0,0,0.4),
                0 0 35px rgba(255,190,50,0.12),
                inset 0 1px 2px rgba(255,255,255,0.4);
        }


        /* انیمیشن ورود کارت */

        @keyframes cardAppear {

            from {
                opacity: 0;

                transform:
                    translateY(70px)
                    scale(0.85)
                    rotateX(12deg);
            }

            to {
                opacity: 1;

                transform:
                    translateY(0)
                    scale(1)
                    rotateX(0);
            }
        }


        /* شناور شدن کارت */

        @keyframes cardFloat {

            0%, 100% {
                translate: 0 0;
            }

            50% {
                translate: 0 -10px;
            }
        }


        /* حرکت نور پس زمینه */

        @keyframes backgroundMove {

            from {
                background-position: 0% 50%;
            }

            to {
                background-position: 100% 50%;
            }
        }


        /* حرکت نورهای محو */

        @keyframes lightFloat {

            from {
                transform: translate(0, 0) scale(1);
            }

            to {
                transform: translate(60px, -40px) scale(1.3);
            }
        }


        /* انعکاس نور شیشه */

        @keyframes glassShine {

            0%, 65% {
                left: -150%;
            }

            100% {
                left: 180%;
            }
        }


        /* ظاهر شدن نوشته ها */

        @keyframes textAppear {

            from {
                opacity: 0;
                transform: translateY(20px);
            }

            to {
                opacity: 1;
                transform: translateY(0);
            }
        }


        /* =================================
           دکمه موسیقی - کدهای اضافه شده
        ================================= */

        .music-btn {

            position: fixed;

            bottom: 30px;
            left: 50%;

            transform: translateX(-50%);

            display: flex;
            align-items: center;
            justify-content: center;

            gap: 12px;

            padding: 16px 30px;

            font-family: Tahoma, sans-serif;
            font-size: 15px;
            font-weight: bold;

            color: #fff5d5;

            background: linear-gradient(
                135deg,
                rgba(255,215,120,0.22),
                rgba(255,255,255,0.07),
                rgba(180,120,20,0.18)
            );

            backdrop-filter: blur(25px) saturate(160%);
            -webkit-backdrop-filter: blur(25px) saturate(160%);

            border: 1px solid rgba(255,220,150,0.4);

            border-radius: 50px;

            box-shadow:
                0 10px 35px rgba(0,0,0,0.3),
                0 0 20px rgba(255,190,50,0.12),
                inset 0 1px 2px rgba(255,255,255,0.3);

            cursor: pointer;

            overflow: hidden;

            z-index: 10;

            animation:
                musicAppear 1s ease 1.5s both,
                musicFloat 4s ease-in-out 2.5s infinite;

            transition:
                background 0.4s ease,
                box-shadow 0.4s ease,
                border-color 0.4s ease;

        }


        /* انعکاس نور دکمه */

        .music-btn::before {

            content: "";

            position: absolute;

            top: -100%;
            left: -120%;

            width: 60%;
            height: 300%;

            background: linear-gradient(
                90deg,
                transparent,
                rgba(255,255,255,0.3),
                transparent
            );

            transform: rotate(25deg);

            animation: musicShine 4s ease-in-out infinite;

            pointer-events: none;

        }


        /* آیکون موسیقی */

        .music-icon {

            font-size: 20px;

            animation: musicIcon 2s ease-in-out infinite;

        }


        /* افکت هاور */

        .music-btn:hover {

            background: rgba(255,210,120,0.2);

            border-color: rgba(255,230,180,0.7);

            box-shadow:
                0 15px 40px rgba(0,0,0,0.35),
                0 0 30px rgba(255,190,50,0.25);

        }


        /* افکت کلیک */

        .music-btn:active {

            scale: 0.94;

        }


        /* انیمیشن ورود دکمه */

        @keyframes musicAppear {

            from {
                opacity: 0;
                margin-bottom: -20px;
            }

            to {
                opacity: 1;
                margin-bottom: 0;
            }

        }


        /* شناور شدن دکمه */

        @keyframes musicFloat {

            0%, 100% {
                translate: 0 0;
            }

            50% {
                translate: 0 -8px;
            }

        }


        /* حرکت نور دکمه */

        @keyframes musicShine {

            0%, 65% {
                left: -120%;
            }

            100% {
                left: 160%;
            }

        }


        /* انیمیشن آیکون */

        @keyframes musicIcon {

            0%, 100% {
                transform: rotate(-10deg) scale(1);
            }

            50% {
                transform: rotate(10deg) scale(1.15);
            }

        }


        /* محو شدن دکمه بعد از کلیک */

        .music-btn.hide {

            opacity: 0;
            pointer-events: none;

            transition: opacity 0.7s ease;

        }


        /* تنظیمات موبایل */

        @media (max-width: 480px) {

            .card {
                padding: 35px 22px;
                border-radius: 24px;
            }

            .card h1 {
                font-size: 22px;
            }

            .card p {
                font-size: 14px;
            }

            .music-btn {
                font-size: 13px;
                padding: 14px 24px;
            }

        }


        /* احترام به تنظیم کاهش حرکت دستگاه */

        @media (prefers-reduced-motion: reduce) {

            *,
            *::before,
            *::after {
                animation: none !important;
                transition: none !important;
            }

        }

    </style>

</head>

<body>

    <div class="card">

        <h1>پدر عزیزم روزت مبارک! ❤️</h1>

        <p>
            بابای عزیز و مهربونم روزت مبارک باشه.
            امیدوارم همیشه سایه‌ات بالای سر من و مامان
            و خانواده‌مون باشه.
            خیلی خیلی دوستت دارم.
            تقدیم به بهترین پدر دنیا ❤️
        </p>

    </div>


    <!-- ==================================
         بخش موسیقی
    ================================== -->

    <audio id="myMusic" loop>

        <!--
        🎵 محل قرار دادن آهنگ:

        فایل MP3 خودت را در کنار index.html قرار بده.
        سپس اسم فایل را در خط پایین بنویس.

        مثال:
        اگر اسم آهنگ piano.mp3 است،
        بنویس src="piano.mp3"
        -->

        <source src="C:\Users\Digi-House.ir\Desktop\programming\پروژه ها\اولین سایت ام\اهنگ\_- Piano 3 (320).mp3" type="audio/mpeg">

    </audio>


    <!-- دکمه شیشه ای پخش موسیقی -->

    <button class="music-btn" id="musicButton" onclick="startMusic()">

        <span class="music-icon">🎵</span>

        شروع لحظه‌های زیبا

    </button>


    <!-- کد اجرای موسیقی -->

    <script>

        function startMusic() {

            const music = document.getElementById("myMusic");

            const button = document.getElementById("musicButton");

            music.volume = 0.3;

            music.play().then(() => {

                button.classList.add("hide");

                setTimeout(() => {

                    button.style.display = "none";

                }, 700);

            }).catch(error => {

                alert("پخش موسیقی انجام نشد. فایل آهنگ را بررسی کن.");

            });

        }

    </script>

</body>

</html>

