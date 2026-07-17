<!DOCTYPE html>
<html lang="uk">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>VDIV PISHOV | Магазин Стильного Одягу</title>
    <style>
        /* Базові стилі */
        body {
            margin: 0;
            padding: 0;
            background-color: #0d0f14; /* Темний преміальний фон */
            color: #ffffff;
            font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
            line-height: 1.6;
        }

        /* Шапка сайту */
        header {
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            padding: 60px 20px;
            text-align: center;
            background: radial-gradient(circle at top, #001eff 0%, #0d0f14 70%); /* Синє свічення зверху */
        }

        .logo-circle {
            width: 140px;
            height: 140px;
            background-color: #001eff; /* Синій з обкладинки */
            border-radius: 50%;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            box-shadow: 0 10px 30px rgba(0, 30, 255, 0.4);
            margin-bottom: 25px;
            border: 3px solid #ffffff;
        }

        .logo-text-1 {
            font-size: 32px;
            font-weight: 800;
            color: #ffffff;
            letter-spacing: 2px;
            line-height: 1;
        }

        .logo-text-2 {
            font-size: 18px;
            font-weight: 400;
            color: #ffffff;
            letter-spacing: 1px;
            margin-top: 5px;
        }

        header h1 {
            font-size: 28px;
            margin: 10px 0;
            font-weight: 700;
        }

        header p {
            font-size: 18px;
            color: #a0aec0;
            max-width: 500px;
            margin: 0 auto;
        }

        /* Контейнер для блоків */
        .container {
            max-width: 800px;
            margin: 0 auto;
            padding: 20px;
            box-sizing: border-box;
        }

        /* Секції/Картки */
        .section-card {
            background-color: #171923;
            border: 1px solid #2d3748;
            border-radius: 20px;
            padding: 30px 25px;
            margin-bottom: 30px;
            box-shadow: 0 10px 20px rgba(0,0,0,0.2);
        }

        .section-card h2 {
            color: #001eff; /* Насичений синій для заголовків */
            font-size: 24px;
            margin-top: 0;
            margin-bottom: 15px;
            border-bottom: 2px solid #2d3748;
            padding-bottom: 10px;
        }

        /* Галерея товарів */
        .gallery {
            display: grid;
            grid-template-columns: 1fr;
            gap: 20px;
            margin-top: 20px;
        }

        @media (min-width: 500px) {
            .gallery {
                grid-template-columns: 1fr 1fr;
            }
        }

        .gallery-item {
            background-color: #1a202c;
            border-radius: 15px;
            overflow: hidden;
            border: 1px solid #2d3748;
            text-align: center;
            transition: transform 0.3s ease;
        }

        .gallery-item:hover {
            transform: translateY(-5px);
        }

        .gallery-img-placeholder {
            width: 100%;
            height: 200px;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            font-weight: bold;
            font-size: 18px;
            color: #ffffff;
            padding: 10px;
            box-sizing: border-box;
        }

        .item-info {
            padding: 15px;
            background-color: #171923;
        }

        .item-info h3 {
            margin: 0 0 5px 0;
            font-size: 18px;
            color: #ffffff;
        }

        .item-info p {
            margin: 0;
            color: #a0aec0;
            font-size: 14px;
        }

        /* Окремий блок інклюзивності */
        .inclusive-badge {
            background-color: rgba(0, 30, 255, 0.1);
            border: 1px dashed #001eff;
            padding: 15px;
            border-radius: 12px;
            margin-top: 15px;
            font-weight: 500;
            color: #e2e8f0;
        }

        /* Кнопки зв'язку */
        .social-buttons {
            display: flex;
            flex-direction: column;
            gap: 15px;
            margin-top: 25px;
        }

        .btn-social {
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 18px;
            border-radius: 15px;
            font-size: 20px;
            font-weight: bold;
            text-decoration: none;
            transition: all 0.3s ease;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.3);
        }

        .btn-instagram {
            background: linear-gradient(45deg, #f09433 0%, #e6683c 25%, #dc2743 50%, #cc2366 75%, #bc1888 100%);
            color: white;
        }

        .btn-instagram:hover {
            box-shadow: 0 6px 20px rgba(220, 39, 67, 0.4);
            transform: translateY(-2px);
        }

        .btn-tiktok {
            background-color: #010101;
            color: white;
            border: 2px solid #00f2fe;
        }

        .btn-tiktok:hover {
            box-shadow: 0 6px 20px rgba(0, 242, 254, 0.3);
            transform: translateY(-2px);
        }

        .btn-social:active {
            transform: scale(0.95);
        }

        /* Підвал */
        footer {
            text-align: center;
            padding: 40px 20px;
            color: #718096;
            font-size: 14px;
        }
    </style>
</head>
<body>

    <!-- Шапка з логотипом -->
    <header>
        <div class="logo-circle">
            <div class="logo-text-1">VDIV</div>
            <div class="logo-text-2">PISHOV</div>
        </div>
        <h1>VDIV PISHOV</h1>
        <p>Твій стиль. Твоя впевненість. Твій ідеальний вибір.</p>
    </header>

    <div class="container">

        <!-- Про тканини та якість -->
        <div class="section-card">
            <h2>✨ Якість у кожній нитці</h2>
            <p>Ми не просто продаємо одяг — ми створюємо відчуття комфорту. Наша команда ретельно відбирає найкращі, приємні на дотик тканини, які тримають форму та служать дуже довго.</p>
            <p>Сучасні тренди, стильні фасони та якісна фурнітура — це те, за що нас обирають наші клієнти.</p>
        </div>

        <!-- Про розмірну сітку та Плюс-Сайз -->
        <div class="section-card">
            <h2>🙌 Мода для кожного тіла</h2>
            <p>Ми віримо, що краса не знає обмежень. Саме тому в нашому магазині представлена широка розмірна сітка!</p>
            <div class="inclusive-badge">
                👗 У нас ви знайдете трендові речі для людей <b>Plus-Size</b>. Наш одяг сідає ідеально, підкреслює переваги та дарує впевненість!
            </div>
        </div>

        <!-- Колекції одягу -->
        <div class="section-card">
            <h2>🎨 Наші колекції</h2>
            <p>У нашому асортименті представлений одяг у найрізноманітніших відтінках: від глибокого синього та класичного білого до теплого шоколадного.</p>
            
            <div class="gallery">
                <!-- Картка 1: Тканини та синя серія -->
                <div class="gallery-item">
                    <div class="gallery-img-placeholder" style="background: linear-gradient(135deg, #001eff 0%, #000b5c 100%);">
                        🧵 Преміум Тканини
                    </div>
                    <div class="item-info">
                        <h3>Deep Blue Series</h3>
                        <p>Насичені сині відтінки та ідеальна якість ниток</p>
                    </div>
                </div>
                <!-- Картка 2: Коричнева колекція -->
                <div class="gallery-item">
                    <div class="gallery-img-placeholder" style="background: linear-gradient(135deg, #4a2c11 0%, #211103 100%);">
                        🤎 Chocolate Style
                    </div>
                    <div class="item-info">
                        <h3>Спідниці та Шорти</h3>
                        <p>Спідниця-міді, спідниця-шорти та брючні шорти у теплих тонах</p>
                    </div>
                </div>
            </div>
        </div>

        <!-- Про повернення -->
        <div class="section-card">
            <h2>🛡️ Купуй без ризиків</h2>
            <p>Хвилюєшся, чи підійде розмір? Не турбуйся! Ми дбаємо про ваш спокій, тому гарантуємо просте та швидке повернення або обмін речей.</p>
        </div>

        <!-- Кнопки зв'язку -->
        <div class="section-card" style="text-align: center;">
            <h2>🛍️ Оформити замовлення</h2>
            <p>Обирай улюблений майданчик, дивись повний каталог у соцмережах та пиши нам. Ми з радістю допоможемо підібрати твій ідеальний розмір!</p>
            
            <div class="social-buttons">
                <!-- Реальні працюючі посилання на ваші профілі -->
                <a href="https://www.instagram.com/vdiv_pishov?igsh=OXV3bHgzN3lyZndx" class="btn-social btn-instagram" target="_blank">
                    📸 Перейти в Instagram
                </a>
                <a href="https://www.tiktok.com/@vdiv_pishov?_r=1&_t=ZS-986GcCxSVNs" class="btn-social btn-tiktok" target="_blank">
                    🎵 Перейти в TikTok
                </a>
            </div>
        </div>

    </div>

    <footer>
        <p>© 2026 VDIV PISHOV. Всі права захищені.</p>
    </footer>

</body>
</html>
