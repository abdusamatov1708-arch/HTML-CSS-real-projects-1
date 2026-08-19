# HTML-CSS-real-projects-1
HTML
<!DOCTYPE html>
<html lang="uz">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Modern Landing Page</title>
    <!-- Google Fonts -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
    <!-- CSS Fayl -->
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <!-- HEADER / NAVIGATION -->
    <header class="site-header">
        <div class="container nav-container">
            <a href="#" class="logo">Brand<span>X</span></a>
            <nav class="nav-menu">
                <a href="#hero">Bosh sahifa</a>
                <a href="#services">Xizmatlar</a>
                <a href="#testimonials">Sharhlar</a>
                <a href="#footer" class="btn-nav">Bog'lanish</a>
            </nav>
        </div>
    </header>

    <!-- 1. HERO SECTION -->
    <section id="hero" class="hero-section">
        <div class="container hero-container">
            <div class="hero-content">
                <h1>Biznesingizni keyingi bosqichga olib chiqing</h1>
                <p>Zamonaviy texnologiyalar va professional yondashuv yordamida loyihalaringizni qisqa vaqt ichida muvaffaqiyatli amalga oshiring.</p>
                <div class="hero-buttons">
                    <a href="#services" class="btn btn-primary">Boshlash</a>
                    <a href="#footer" class="btn btn-outline">Batafsil</a>
                </div>
            </div>
            <div class="hero-image">
                <div class="hero-card-mockup">
                    <span>🚀 Tezkor va Ishonchli</span>
                </div>
            </div>
        </div>
    </section>

    <!-- 2. FEATURES / SERVICES SECTION -->
    <section id="services" class="services-section">
        <div class="container">
            <div class="section-title">
                <h2>Bizning Xizmatlar</h2>
                <p>Sizning o'sishingiz uchun eng yaxshi yechimlar</p>
            </div>
            <div class="services-grid">
                <div class="service-card">
                    <div class="service-icon">💻</div>
                    <h3>Web Dasturlash</h3>
                    <p>Zamonaviy, tez ishlaydigan va mobil qurilmalarga moslashgan veb-saytlar va ilovalar yaratish.</p>
                </div>
                <div class="service-card">
                    <div class="service-icon">📈</div>
                    <h3>SEO Optimizatsiya</h3>
                    <p>Saytingizni qidiruv tizimlarida yuqori o'rinlarga olib chiqish va organik trafigini oshirish.</p>
                </div>
                <div class="service-card">
                    <div class="service-icon">🎨</div>
                    <h3>UI/UX Дизайн</h3>
                    <p>Foydalanuvchilar uchun qulay, tushunarli va jozibali interfeys dizaynini ishlab chiqish.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- 3. TESTIMONIALS SECTION -->
    <section id="testimonials" class="testimonials-section">
        <div class="container">
            <div class="section-title">
                <h2>Mijozlarimiz fikri</h2>
                <p>Biz bilan ishlagan mijozlarning samimiy sharhlari</p>
            </div>
            <div class="testimonials-grid">
                <div class="testimonial-card">
                    <p>"BrandX jamoasi bizning e-commerce loyihamizni juda qisqa muddatda va yuqori sifatda bajarib berdi. Sotuvlarimiz 40% ga oshdi!"</p>
                    <div class="client-info">
                        <h4>Aziz Rahimov</h4>
                        <span>CEO, MarketUz</span>
                    </div>
                </div>
                <div class="testimonial-card">
                    <p>"Professional yondashuv va o'z vaqtida bajarilgan ish. Ularning UI/UX dizayn xizmatidan juda mamnun qoldim. Tavsiya qilaman!"</p>
                    <div class="client-info">
                        <h4>Malika Karimova</h4>
                        <span>Art Director, DesignStudio</span>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- 4. FOOTER -->
    <footer id="footer" class="site-footer">
        <div class="container footer-container">
            <div class="footer-col">
                <a href="#" class="logo">Brand<span>X</span></a>
                <p>Kelajak texnologiyalarini bugun yarating. Barcha huquqlar himoyalangan.</p>
            </div>
            <div class="footer-col">
                <h4>Aloqa Ma'lumotlari</h4>
                <p>📍 Toshkent shahri, Chilonzor 9</p>
                <p>📞 +998 (90) 123-45-67</p>
                <p>📧 info@brandx.uz</p>
            </div>
            <div class="footer-col">
                <h4>Ijtimoiy Tarmoqlar</h4>
                <div class="social-links">
                    <a href="#">Telegram</a>
                    <a href="#">Instagram</a>
                    <a href="#">LinkedIn</a>
                    <a href="#">GitHub</a>
                </div>
            </div>
        </div>
    </footer>

</body>
</html>

/* CSS CUSTOM PROPERTIES (VARIABLES) */
:root {
    --primary-color: #4f46e5;
    --primary-hover: #4338ca;
    --bg-color: #f8fafc;
    --card-bg: #ffffff;
    --text-main: #0f172a;
    --text-muted: #64748b;
    --border-color: #e2e8f0;
    --transition: all 0.3s ease;
}

/* GLOBAL STYLES */
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: 'Inter', sans-serif;
    background-color: var(--bg-color);
    color: var(--text-main);
    line-height: 1.6;
}

.container {
    width: 100%;
    max-width: 1200px;
    margin: 0 auto;
    padding: 0 20px;
}

/* HEADER */
.site-header {
    background: var(--card-bg);
    border-bottom: 1px solid var(--border-color);
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    z-index: 1000;
}

.nav-container {
    display: flex;
    justify-content: space-between;
    align-items: center;
    height: 70px;
}

.logo {
    font-size: 1.5rem;
    font-weight: 700;
    color: var(--text-main);
    text-decoration: none;
}

.logo span {
    color: var(--primary-color);
}

.nav-menu {
    display: flex;
    align-items: center;
    gap: 25px;
}

.nav-menu a {
    text-decoration: none;
    color: var(--text-muted);
    font-weight: 500;
    transition: var(--transition);
}

.nav-menu a:hover {
    color: var(--primary-color);
}

.btn-nav {
    background-color: var(--primary-color);
    color: white !important;
    padding: 8px 16px;
    border-radius: 6px;
    transition: var(--transition);
}

.btn-nav:hover {
    background-color: var(--primary-hover);
    transform: translateY(-2px);
}

/* 1. HERO SECTION */
.hero-section {
    padding: 160px 0 100px 0;
    background: linear-gradient(135deg, #eef2ff 0%, #f8fafc 100%);
}

.hero-container {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 40px;
    align-items: center;
}

.hero-content h1 {
    font-size: 3rem;
    line-height: 1.2;
    margin-bottom: 20px;
    color: var(--text-main);
}

.hero-content p {
    font-size: 1.1rem;
    color: var(--text-muted);
    margin-bottom: 30px;
}

.hero-buttons {
    display: flex;
    gap: 15px;
}

.btn {
    display: inline-block;
    padding: 12px 24px;
    border-radius: 8px;
    font-weight: 600;
    text-decoration: none;
    transition: var(--transition);
}

.btn-primary {
    background-color: var(--primary-color);
    color: white;
}

.btn-primary:hover {
    background-color: var(--primary-hover);
    transform: translateY(-3px);
    box-shadow: 0 10px 20px rgba(79, 70, 229, 0.2);
}

.btn-outline {
    border: 2px solid var(--border-color);
    color: var(--text-main);
}

.btn-outline:hover {
    border-color: var(--primary-color);
    color: var(--primary-color);
    transform: translateY(-3px);
}

.hero-image {
    display: flex;
    justify-content: center;
}

.hero-card-mockup {
    width: 100%;
    max-width: 450px;
    height: 300px;
    background: linear-gradient(135deg, var(--primary-color), #818cf8);
    border-radius: 16px;
    display: flex;
    align-items: center;
    justify-content: center;
    color: white;
    font-size: 1.5rem;
    font-weight: 600;
    box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.1);
}

/* SECTION COMMON TITLE */
.section-title {
    text-align: center;
    margin-bottom: 50px;
}

.section-title h2 {
    font-size: 2.2rem;
    margin-bottom: 10px;
}

.section-title p {
    color: var(--text-muted);
}

/* 2. SERVICES SECTION */
.services-section {
    padding: 100px 0;
}

.services-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 30px;
}

.service-card {
    background: var(--card-bg);
    padding: 40px 30px;
    border-radius: 12px;
    border: 1px solid var(--border-color);
    transition: var(--transition);
}

/* HOVER ANIMATSIYASI KARTALARDA */
.service-card:hover {
    transform: translateY(-8px);
    box-shadow: 0 15px 30px rgba(0, 0, 0, 0.05);
    border-color: var(--primary-color);
}

.service-icon {
    font-size: 2.5rem;
    margin-bottom: 20px;
}

.service-card h3 {
    margin-bottom: 15px;
    font-size: 1.3rem;
}

.service-card p {
    color: var(--text-muted);
}

/* 3. TESTIMONIALS SECTION */
.testimonials-section {
    padding: 100px 0;
    background-color: #f1f5f9;
}

.testimonials-grid {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 30px;
}

.testimonial-card {
    background: var(--card-bg);
    padding: 30px;
    border-radius: 12px;
    box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.05);
    transition: var(--transition);
}

.testimonial-card:hover {
    transform: translateY(-5px);
}

.testimonial-card p {
    font-style: italic;
    color: var(--text-main);
    margin-bottom: 20px;
}

.client-info h4 {
    font-size: 1rem;
    color: var(--text-main);
}

.client-info span {
    font-size: 0.85rem;
    color: var(--text-muted);
}

/* 4. FOOTER */
.site-footer {
    background-color: #0f172a;
    color: #f8fafc;
    padding: 60px 0 30px 0;
}

.footer-container {
    display: grid;
    grid-template-columns: 2fr 1fr 1fr;
    gap: 40px;
    margin-bottom: 40px;
}

.footer-col .logo {
    color: white;
    margin-bottom: 15px;
    display: inline-block;
}

.footer-col p {
    color: #94a3b8;
    margin-bottom: 10px;
    font-size: 0.95rem;
}

.footer-col h4 {
    margin-bottom: 20px;
    font-size: 1.1rem;
}

.social-links {
    display: flex;
    flex-direction: column;
    gap: 10px;
}

.social-links a {
    color: #94a3b8;
    text-decoration: none;
    transition: var(--transition);
}

.social-links a:hover {
    color: white;
    padding-left: 5px;
}

/* RESPONSIVE DESIGN (MEDIA QUERIES) */
@media (max-width: 968px) {
    .hero-container {
        grid-template-columns: 1fr;
        text-align: center;
    }

    .hero-buttons {
        justify-content: center;
    }

    .services-grid {
        grid-template-columns: 1fr;
    }

    .testimonials-grid {
        grid-template-columns: 1fr;
    }

    .footer-container {
        grid-template-columns: 1fr;
        gap: 30px;
    }
}

@media (max-width: 576px) {
    .hero-content h1 {
        font-size: 2.2rem;
    }

    .nav-menu {
        display: none; /* Mobil menyu soddalashtirildi */
    }
}
