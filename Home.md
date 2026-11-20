<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#090d0b">

<title>Electric Home | حلول الطاقة الذكية</title>

<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>

<link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;500;600;700;800;900&display=swap" rel="stylesheet">

<style>
/* CSS طويل جداً موجود هنا */
</style>

</head>

<body>

<header>
    <div class="container navbar">

        <a href="#home" class="logo">
            ELECTRIC <span>HOME.</span>
            <small>SMART ENERGY STORE</small>
        </a>

        <nav>
            <a href="#home">الرئيسية</a>
            <a href="#categories">الأقسام</a>
            <a href="#products">المنتجات</a>
            <a href="#about">من نحن</a>
        </nav>

        <div class="header-actions">
            <button class="icon-btn"
                    onclick="openModal('loginModal')">
                دخول
            </button>

            <button class="icon-btn"
                    onclick="openCart()">
                🛒
                <span class="cart-count"
                      id="cartCount">0</span>
            </button>
        </div>

    </div>
</header>

<!-- HERO -->

<section class="hero" id="home">

    <img
        class="hero-image"
        src="https://images.unsplash.com/photo-1509391366360-2e959784a276?w=1600"
        alt="ألواح الطاقة الشمسية">

    <div class="hero-content">

        <div class="eyebrow">
            ⚡ THE FUTURE IS ELECTRIC
        </div>

        <h1>
            منزلك أذكى<br>
            <span>طاقتك أقوى</span>
        </h1>

        <p>
            اكتشف عالم الطاقة الشمسية
            والمنتجات الذكية.
            حلول عصرية تجمع بين الأمان
            والراحة والتوفير.
        </p>

        <div class="hero-buttons">

            <button class="primary-btn"
                    onclick="scrollProducts()">
                ← اكتشف المنتجات
            </button>

            <button class="secondary-btn"
                    onclick="scrollCategories()">
                استكشف الأقسام
            </button>

        </div>

    </div>

</section>