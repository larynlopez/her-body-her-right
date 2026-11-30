<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Her Body, Her Right: The Fight for Autonomy</title>
  <!-- Load Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Load Google Fonts: Inter & Plus Jakarta Sans -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=Plus+Jakarta+Sans:wght@700;800&display=swap" rel="stylesheet">
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
            display: ['Plus Jakarta Sans', 'sans-serif'],
          },
          colors: {
            brandPink: {
              light: '#FCE4EC',
              soft: '#F48FB1',
              DEFAULT: '#EC407A',
              bright: '#F48FB1',
              dark: '#AD1457',
            },
            brandYellow: {
              light: '#FFFDE7',
              DEFAULT: '#FFD600',
              bright: '#FFE57F',
              dark: '#F57F17',
            },
            brandBlack: {
              DEFAULT: '#111111',
              card: '#1C1C1C',
              muted: '#2A2A2A',
            }
          }
        }
      }
    }
  </script>
  <style>
    /* Smooth transitions for tab switching */
    .page-section {
      display: none;
      animation: fadeSlideIn 0.35s ease-out forwards;
    }
    .page-section.active {
      display: block;
    }
    @keyframes fadeSlideIn {
      from {
        opacity: 0;
        transform: translateY(10px);
      }
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }
    /* Custom highlight underline matching handwritten pink & yellow highlights */
    .highlight-pink {
      background: linear-gradient(120deg, rgba(244, 143, 177, 0.25) 0%, rgba(236, 64, 122, 0.28) 100%);
      padding: 0.1em 0.35em;
      border-radius: 0.35rem;
    }
    .highlight-yellow {
      background: linear-gradient(120deg, rgba(255, 214, 0, 0.35) 0%, rgba(255, 229, 127, 0.55) 100%);
      padding: 0.1em 0.35em;
      border-radius: 0.35rem;
    }
  </style>
</head>
<body class="bg-neutral-50 text-brandBlack font-sans antialiased selection:bg-brandPink selection:text-white flex flex-col min-h-screen">

  <!-- STICKY NAVIGATION BAR -->
  <header class="sticky top-0 z-50 bg-brandBlack text-white shadow-lg border-b-4 border-brandYellow">
    <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex items-center justify-between h-16 sm:h-20">
        <!-- Homepage Logo (image_389386.png) & Website Title -->
        <button onclick="navigateTo('home')" class="flex items-center space-x-3 text-left group focus:outline-none">
          <div class="w-11 h-11 sm:w-12 sm:h-12 rounded-xl overflow-hidden bg-brandPink-soft flex items-center justify-center shadow-md border-2 border-brandYellow group-hover:scale-105 transition-transform flex-shrink-0">
            <img
              src="image_389386.png"
              alt="Abortion is Health Care Logo"
              class="w-full h-full object-cover"
              onerror="this.onerror=null; this.src='https://placehold.co/120x120/F48FB1/111111?text=ABORTION+is+HEALTH+CARE';"
            />
          </div>
          <div>
            <span class="font-display font-extrabold text-base sm:text-xl tracking-tight block leading-none">
              <span class="text-brandPink-bright">Her Body,</span> <span class="text-brandYellow">Her Right</span>
            </span>
            <span class="text-[11px] sm:text-xs text-neutral-300 font-medium tracking-wide block mt-0.5">
              The Fight for Autonomy
            </span>
          </div>
        </button>

        <!-- Desktop Navigation Links -->
        <nav class="hidden md:flex items-center space-x-2" aria-label="Main Navigation">
          <button onclick="navigateTo('home')" id="nav-home" class="nav-btn px-4 py-2.5 rounded-xl text-sm font-bold transition-all bg-brandPink text-white shadow">
            Home
          </button>
          <button onclick="navigateTo('about')" id="nav-about" class="nav-btn px-4 py-2.5 rounded-xl text-sm font-semibold text-neutral-200 hover:text-white hover:bg-brandBlack-muted transition-all">
            About My Advocacy
          </button>
          <button onclick="navigateTo('problem')" id="nav-problem" class="nav-btn px-4 py-2.5 rounded-xl text-sm font-semibold text-neutral-200 hover:text-white hover:bg-brandBlack-muted transition-all">
            The Problem
          </button>
          <button onclick="navigateTo('action')" id="nav-action" class="nav-btn px-4 py-2.5 rounded-xl text-sm font-semibold text-neutral-200 hover:text-white hover:bg-brandBlack-muted transition-all">
            Take Action
          </button>
        </nav>

        <!-- Mobile Menu Button -->
        <div class="md:hidden">
          <button id="mobile-menu-btn" onclick="toggleMobileMenu()" aria-label="Toggle Menu" class="p-2.5 rounded-xl bg-brandBlack-card text-brandYellow hover:bg-brandBlack-muted focus:outline-none">
            <svg id="menu-icon-open" class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16"/>
            </svg>
            <svg id="menu-icon-close" class="w-6 h-6 hidden" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/>
            </svg>
          </button>
        </div>
      </div>

      <!-- Mobile Navigation Drawer -->
      <div id="mobile-menu" class="hidden md:hidden pb-4 pt-2 border-t border-neutral-800 space-y-1.5">
        <button onclick="navigateTo('home')" id="m-nav-home" class="m-nav-btn w-full text-left px-4 py-3 rounded-xl text-sm font-bold bg-brandPink text-white">
          Home
        </button>
        <button onclick="navigateTo('about')" id="m-nav-about" class="m-nav-btn w-full text-left px-4 py-3 rounded-xl text-sm font-semibold text-neutral-200 hover:bg-brandBlack-card">
          About My Advocacy
        </button>
        <button onclick="navigateTo('problem')" id="m-nav-problem" class="m-nav-btn w-full text-left px-4 py-3 rounded-xl text-sm font-semibold text-neutral-200 hover:bg-brandBlack-card">
          The Problem
        </button>
        <button onclick="navigateTo('action')" id="m-nav-action" class="m-nav-btn w-full text-left px-4 py-3 rounded-xl text-sm font-semibold text-neutral-200 hover:bg-brandBlack-card">
          Take Action
        </button>
      </div>
    </div>
  </header>

  <!-- MAIN CONTENT CONTAINER -->
  <main class="flex-grow">

    <!-- =========================================================
         PAGE 1: HOME
         ========================================================= -->
    <section id="page-home" class="page-section active">
      <!-- Hero Section with Protest Background Image (image_38970a.jpg) -->
      <div class="relative bg-brandBlack text-white overflow-hidden">
        <!-- Background Image Layer -->
        <div
          class="absolute inset-0 bg-cover bg-center opacity-35"
          style="background-image: url('image_38970a.jpg');"
          role="img"
          aria-label="Abortion is Healthcare, Bans Off Our Bodies, My Body My Choice protest signs background"
        ></div>
        <!-- Dark-Pink-Black Gradient Overlay for High Text Contrast -->
        <div class="absolute inset-0 bg-gradient-to-r from-brandBlack via-brandBlack/90 to-brandBlack/70"></div>
        <div class="absolute inset-0 bg-gradient-to-t from-brandBlack via-transparent to-brandPink-dark/25"></div>

        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 py-14 sm:py-20 lg:py-24 relative z-10">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 items-center">
            <!-- Left Text Column -->
            <div class="lg:col-span-8 space-y-6">
              <div class="inline-flex items-center space-x-2.5 px-4 py-1.5 rounded-full bg-brandBlack-card/90 border border-brandPink-soft/50 text-xs sm:text-sm font-bold text-brandYellow shadow-md">
                <span class="w-2.5 h-2.5 rounded-full bg-brandPink animate-pulse"></span>
                <span>Social Advocacy • Reproductive Freedom</span>
              </div>

              <h1 class="font-display font-extrabold text-4xl sm:text-5xl lg:text-6xl leading-tight tracking-tight">
                <span class="text-brandPink-bright">Her Body,</span> <span class="text-brandYellow">Her Right</span>
                <span class="block text-xl sm:text-2xl lg:text-3xl font-bold text-white mt-2">
                  The Fight for Autonomy
                </span>
              </h1>

              <!-- Advocacy Slogan Box -->
              <div class="p-4 sm:p-5 rounded-2xl bg-brandBlack-card/90 backdrop-blur-sm border-l-4 border-brandYellow shadow-xl max-w-2xl">
                <p class="text-xs uppercase tracking-widest text-brandYellow font-bold mb-1">Advocacy Slogan</p>
                <p class="text-lg sm:text-xl font-extrabold text-white leading-snug">
                  “Stop Meddling, <span class="text-brandYellow">She has right to decide on her own body.</span>”
                </p>
              </div>

              <!-- Welcome Message -->
              <p class="text-neutral-100 text-base sm:text-lg leading-relaxed max-w-2xl">
                Hello and welcome. Together, we're defending reproductive freedom for all. Voice up and say that abortion is not illegal, its a healthcare.
              </p>

              <!-- Primary CTA Buttons -->
              <div class="flex flex-wrap gap-4 pt-2">
                <button onclick="navigateTo('about')" class="px-6 py-3.5 rounded-xl bg-brandYellow hover:bg-brandYellow-dark text-brandBlack font-extrabold text-sm sm:text-base shadow-lg transition-all flex items-center space-x-2">
                  <span>Learn more about pro-choice...</span>
                  <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M13 7l5 5m0 0l-5 5m5-5H6"/>
                  </svg>
                </button>
                <button onclick="navigateTo('action')" class="px-6 py-3.5 rounded-xl bg-brandPink hover:bg-brandPink-dark text-white font-bold text-sm sm:text-base shadow-lg shadow-brandPink/30 transition-all">
                  Take Action
                </button>
              </div>
            </div>

            <!-- Right Homepage Logo Card (image_389386.png) -->
            <div class="lg:col-span-4 flex justify-center">
              <div class="w-64 sm:w-72 rounded-3xl overflow-hidden border-4 border-brandYellow shadow-2xl bg-brandPink-soft p-2 transform hover:scale-105 transition-transform">
                <img
                  src="image_389386.png"
                  alt="Abortion is Health Care Official Advocacy Logo"
                  class="w-full h-auto rounded-2xl object-cover"
                  onerror="this.onerror=null; this.src='https://placehold.co/400x400/F48FB1/111111?text=ABORTION+is+HEALTH+CARE';"
                />
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- Introduction Section -->
      <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 py-12 sm:py-16 space-y-12">
        <!-- 5-Sentence Introduction Card -->
        <div class="bg-white rounded-3xl p-6 sm:p-10 shadow-md border border-neutral-200 relative overflow-hidden">
          <div class="absolute top-0 left-0 w-2 h-full bg-gradient-to-b from-brandPink via-brandYellow to-brandBlack"></div>
          <div class="max-w-4xl">
            <span class="inline-block px-3 py-1 rounded-lg bg-brandPink-light text-brandPink-dark font-bold text-xs uppercase tracking-wider mb-3">
              Introduction
            </span>
            <h2 class="font-display font-extrabold text-2xl sm:text-3xl text-brandBlack mb-5">
              Why Bodily Autonomy Belongs to Every Woman
            </h2>
            <p class="text-neutral-700 text-base sm:text-lg leading-relaxed">
              Many women are confused to their body decision because many people are meddling to their decision. However, women's body are important to them, if they want abortion then they want <span class="highlight-pink font-semibold text-brandBlack">healthcare</span>. Women do it for their own, not for everyone. Abortion should be legal, if we still used belief that you will take the child's life, then its not going to work. When women decides on her own body, <span class="highlight-yellow font-bold text-brandBlack">is not a sin, its her choice.</span>
            </p>
          </div>
        </div>

        <!-- Visual Background Banner Strip using image_3896ec.jpg -->
        <div class="relative rounded-3xl overflow-hidden bg-brandBlack text-white shadow-xl border-2 border-brandBlack">
          <div
            class="absolute inset-0 bg-cover bg-center opacity-30"
            style="background-image: url('image_3896ec.jpg');"
            role="img"
            aria-label="My Mind My Body My Freedom background"
          ></div>
          <div class="absolute inset-0 bg-gradient-to-r from-brandBlack via-brandBlack/85 to-brandPink-dark/40"></div>
          <div class="relative z-10 p-8 sm:p-12 flex flex-col md:flex-row items-center justify-between gap-6">
            <div class="space-y-2 max-w-2xl">
              <span class="text-xs font-extrabold uppercase tracking-widest text-brandYellow">My Mind • My Body • My Freedom</span>
              <h3 class="font-display font-extrabold text-2xl sm:text-3xl text-white">
                Explore the Full Context of Our Advocacy
              </h3>
              <p class="text-neutral-200 text-sm sm:text-base">
                Understand the core definition, the real-world problem, and how you can take action in your school and community.
              </p>
            </div>
            <div class="flex flex-wrap gap-3">
              <button onclick="navigateTo('problem')" class="px-5 py-3 rounded-xl bg-brandPink hover:bg-brandPink-dark text-white font-bold text-sm shadow transition-all">
                Read The Problem →
              </button>
              <button onclick="navigateTo('action')" class="px-5 py-3 rounded-xl bg-brandYellow hover:bg-brandYellow-dark text-brandBlack font-extrabold text-sm shadow transition-all">
                Take Action →
              </button>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- =========================================================
         PAGE 2: ABOUT MY ADVOCACY
         ========================================================= -->
    <section id="page-about" class="page-section">
      <!-- Subpage Header Banner with Background Image (image_3896ec.jpg) -->
      <div class="relative bg-brandBlack text-white py-14 sm:py-20 border-b-4 border-brandPink overflow-hidden">
        <div
          class="absolute inset-0 bg-cover bg-center opacity-30"
          style="background-image: url('image_3896ec.jpg');"
          role="img"
          aria-label="My Mind My Body My Freedom protest sign background"
        ></div>
        <div class="absolute inset-0 bg-gradient-to-r from-brandBlack via-brandBlack/90 to-brandBlack/70"></div>

        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <span class="inline-block px-3 py-1 rounded-lg bg-brandPink text-white font-bold text-xs uppercase tracking-wider mb-3">
            Page 2 • About My Advocacy
          </span>
          <h1 class="font-display font-extrabold text-3xl sm:text-5xl">
            <span class="text-brandPink-bright">Her Body,</span> <span class="text-brandYellow">Her Right</span>
          </h1>
          <p class="text-neutral-200 text-lg sm:text-xl font-medium mt-2">
            The Fight for Autonomy — Definition, Background & Purpose
          </p>
        </div>
      </div>

      <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 py-12 sm:py-16 space-y-10">
        <!-- Definition of Advocacy Card -->
        <div class="bg-white rounded-3xl p-6 sm:p-9 shadow-md border-t-4 border-brandPink">
          <div class="flex items-center space-x-3 mb-4">
            <span class="w-9 h-9 rounded-xl bg-brandPink-light text-brandPink-dark font-extrabold flex items-center justify-center text-sm">01</span>
            <h2 class="font-display font-extrabold text-2xl text-brandBlack">Definition of My Advocacy</h2>
          </div>
          <p class="text-neutral-700 text-base sm:text-lg leading-relaxed">
            The definition of my advocacy is to speak up to the women who have no rights to decide on her body and to have a reproductive freedom, to fight for autonomy. <span class="highlight-pink font-semibold text-brandBlack">That's why abortion is not a big deal if it's safe, a healthcare for all women.</span>
          </p>
        </div>

        <!-- Two Cards: Background & Why It Matters -->
        <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
          <!-- Card 2: Background of the Social Issue -->
          <div class="bg-white rounded-3xl p-6 sm:p-9 shadow-md border-t-4 border-brandYellow flex flex-col justify-between">
            <div>
              <div class="flex items-center space-x-3 mb-4">
                <span class="w-9 h-9 rounded-xl bg-brandYellow-light text-brandYellow-dark font-extrabold flex items-center justify-center text-sm">02</span>
                <h2 class="font-display font-extrabold text-2xl text-brandBlack">Background of the Social Issue</h2>
              </div>
              <p class="text-neutral-700 text-base leading-relaxed">
                Safe, legal abortion is essential healthcare that protects <span class="highlight-yellow font-semibold text-brandBlack">bodily autonomy</span>, saves lives, and empowers individuals to control their own futures. This leads to a better and healthy life, as well as their well-being.
              </p>
            </div>
            <div class="mt-6 pt-4 border-t border-neutral-100 flex items-center text-xs font-bold text-brandYellow-dark uppercase tracking-wider">
              <span>Personal Liberty • Equality • Health Care</span>
            </div>
          </div>

          <!-- Card 3: Why It Matters -->
          <div class="bg-brandBlack text-white rounded-3xl p-6 sm:p-9 shadow-md border-t-4 border-brandPink flex flex-col justify-between relative overflow-hidden">
            <div
              class="absolute inset-0 bg-cover bg-center opacity-15"
              style="background-image: url('image_38970a.jpg');"
            ></div>
            <div class="relative z-10">
              <div class="flex items-center space-x-3 mb-4">
                <span class="w-9 h-9 rounded-xl bg-brandPink text-white font-extrabold flex items-center justify-center text-sm">03</span>
                <h2 class="font-display font-extrabold text-2xl text-white">Why It Matters</h2>
              </div>
              <p class="text-neutral-200 text-base leading-relaxed">
                Pro-choice or pro-abortion matters because some of the women doesn't want their pregnancies, due to the fetus have a health issue and they don't want to grow their child like that, cause of raped and not ready for the responsibilities. Abortion is one of the reason why women's life will be better, since it is healthcare and life changing.
              </p>
            </div>
            <div class="relative z-10 mt-6 pt-4 border-t border-neutral-800 flex items-center justify-between">
              <span class="text-xs font-bold text-brandYellow uppercase tracking-wider">Healthcare & Life-Changing</span>
              <button onclick="navigateTo('problem')" class="text-xs font-bold text-brandPink-bright hover:underline">
                Explore The Problem →
              </button>
            </div>
          </div>
        </div>

        <!-- Advocacy Color Symbolism Section (Pink, Yellow, Black) -->
        <div class="space-y-4 pt-2">
          <div>
            <h3 class="font-display font-extrabold text-xl sm:text-2xl text-brandBlack">Our Color Symbolism</h3>
            <p class="text-sm text-neutral-600 mt-1">Pink, Yellow, and Black represent strength and make our advocacy clear and easy to understand.</p>
          </div>
          <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
            <div class="rounded-2xl bg-white p-6 border-2 border-brandPink shadow-sm">
              <span class="inline-block px-3 py-1 rounded-lg bg-brandPink text-white font-bold text-xs mb-2">PINK</span>
              <h4 class="font-display font-bold text-lg text-brandPink-dark">Symbol of Women's Gender</h4>
              <p class="text-sm text-neutral-600 mt-1">Stands for women's identity, dignity, and solidarity in deciding over their own bodies.</p>
            </div>
            <div class="rounded-2xl bg-white p-6 border-2 border-brandYellow shadow-sm">
              <span class="inline-block px-3 py-1 rounded-lg bg-brandYellow text-brandBlack font-extrabold text-xs mb-2">YELLOW</span>
              <h4 class="font-display font-bold text-lg text-brandYellow-dark">Fighting & Braveness</h4>
              <p class="text-sm text-neutral-600 mt-1">Stands for fighting spirit and braveness so women have the courage to choose a better life.</p>
            </div>
            <div class="rounded-2xl bg-brandBlack p-6 border-2 border-brandBlack text-white shadow-sm">
              <span class="inline-block px-3 py-1 rounded-lg bg-brandBlack-muted text-brandYellow font-bold text-xs mb-2">BLACK</span>
              <h4 class="font-display font-bold text-lg text-white">Strength</h4>
              <p class="text-sm text-neutral-300 mt-1">Stands for unwavering strength in defending human rights and reproductive autonomy.</p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- =========================================================
         PAGE 3: THE PROBLEM
         ========================================================= -->
    <section id="page-problem" class="page-section">
      <!-- Subpage Header Banner with Background Image (image_389705.png) -->
      <div class="relative bg-brandBlack text-white py-14 sm:py-20 border-b-4 border-brandYellow overflow-hidden">
        <div
          class="absolute inset-0 bg-cover bg-center opacity-30"
          style="background-image: url('image_389705.png');"
          role="img"
          aria-label="Choice Comes Before You Create Life sign background"
        ></div>
        <div class="absolute inset-0 bg-gradient-to-r from-brandBlack via-brandBlack/90 to-brandBlack/70"></div>

        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <span class="inline-block px-3 py-1 rounded-lg bg-brandYellow text-brandBlack font-extrabold text-xs uppercase tracking-wider mb-3">
            Page 3 • THE PROBLEM
          </span>
          <h1 class="font-display font-extrabold text-3xl sm:text-5xl">
            <span class="text-brandPink-bright">Her Body,</span> <span class="text-brandYellow">Her Right</span>
          </h1>
          <p class="text-neutral-200 text-lg sm:text-xl font-medium mt-2">
            The Fight for Autonomy — Problem Description, Causes & Effects
          </p>
        </div>
      </div>

      <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 py-12 sm:py-16 space-y-10">
        <!-- Problem Description Card -->
        <div class="bg-white rounded-3xl p-6 sm:p-10 shadow-md border-l-8 border-brandPink">
          <span class="inline-block px-3 py-1 rounded-lg bg-brandPink-light text-brandPink-dark font-bold text-xs uppercase tracking-wider mb-3">
            Problem Description
          </span>
          <h2 class="font-display font-extrabold text-2xl sm:text-3xl text-brandBlack mb-4">
            Understanding the Struggle Women Face
          </h2>
          <p class="text-neutral-700 text-base sm:text-lg leading-relaxed mb-6">
            Many women are suffering from this situation, some of them are deciding because that's what other people say, some women have unintended pregnancy due to the many factors. Philippines does not approve it since they have a belief that every lives should be value and it is illegal beach it's a sin. <span class="highlight-pink font-semibold text-brandBlack">For me, it is not, women should have a healthcare.</span>
          </p>

          <!-- Realistic Situation Callout Box -->
          <div class="rounded-2xl bg-brandYellow-light border border-brandYellow p-5 sm:p-6">
            <div class="flex items-start space-x-3">
              <div class="w-8 h-8 rounded-lg bg-brandYellow text-brandBlack flex-shrink-0 flex items-center justify-center font-extrabold text-sm mt-0.5">
                !
              </div>
              <div>
                <h3 class="font-display font-bold text-base sm:text-lg text-brandBlack">
                  Realistic Situation
                </h3>
                <p class="text-neutral-800 text-sm sm:text-base mt-1 leading-relaxed">
                  A parent choosing to end a pregnancy after a 20-week scan because the scans reveal fatal fetal heart defects.
                </p>
              </div>
            </div>
          </div>
        </div>

        <!-- CAUSES SECTION (with background visual panel using image_389705.png) -->
        <div class="relative rounded-3xl overflow-hidden bg-white shadow-md border border-neutral-200">
          <div class="grid grid-cols-1 lg:grid-cols-12">
            <div class="lg:col-span-8 p-6 sm:p-10 space-y-4">
              <span class="inline-block px-3 py-1 rounded-lg bg-brandPink-light text-brandPink-dark font-bold text-xs uppercase tracking-wider">
                Core Drivers & Perspectives
              </span>
              <h2 class="font-display font-extrabold text-2xl sm:text-3xl text-brandBlack">
                Causes
              </h2>
              <p class="text-neutral-700 text-base sm:text-lg leading-relaxed">
                Support for abortion access is primarily driven by the principle of <span class="highlight-yellow font-semibold text-brandBlack">bodily autonomy</span>, which holds that individuals have a fundamental right to make decisions about their own health and futures. Public health advocates also emphasize that legal access prevents unsafe procedures, reducing maternal injury and mortality while ensuring timely care for pregnancy complications. Additionally, socioeconomic considerations—such as financial stability, existing caregiving responsibilities, and educational or career goals—lead proponents to view reproductive choice as essential for gender equality and family well-being.
              </p>
              <div class="p-4 rounded-2xl bg-neutral-100 border border-neutral-200 text-neutral-700 text-sm sm:text-base leading-relaxed">
                (Meanwhile, opposing anti-abortion perspectives emphasize moral and legal arguments regarding fetal personhood from conception, alongside support for adoption and family resources.)
              </div>
            </div>

            <!-- Decorative Background Image Side Panel -->
            <div class="lg:col-span-4 relative min-h-[240px] bg-brandBlack">
              <div
                class="absolute inset-0 bg-cover bg-center opacity-70"
                style="background-image: url('image_389705.png');"
                role="img"
                aria-label="Choice Comes Before You Create Life protest sign"
              ></div>
              <div class="absolute inset-0 bg-gradient-to-t from-brandBlack via-brandBlack/30 to-transparent"></div>
              <div class="relative z-10 h-full flex flex-col justify-end p-6 text-white">
                <span class="text-xs font-extrabold uppercase tracking-wider text-brandYellow">Bodily Autonomy</span>
                <p class="text-sm font-semibold mt-1">
                  Reproductive choice is essential for health, gender equality, and family well-being.
                </p>
              </div>
            </div>
          </div>
        </div>

        <!-- EFFECTS SECTION (with background visual using image_3896ec.jpg) -->
        <div class="relative rounded-3xl overflow-hidden bg-brandBlack text-white shadow-xl border-b-8 border-brandPink">
          <div
            class="absolute inset-0 bg-cover bg-center opacity-20"
            style="background-image: url('image_3896ec.jpg');"
            role="img"
            aria-label="My Mind My Body My Freedom background"
          ></div>
          <div class="absolute inset-0 bg-gradient-to-r from-brandBlack via-brandBlack/90 to-brandBlack/75"></div>

          <div class="relative z-10 p-6 sm:p-10 space-y-4 max-w-4xl">
            <span class="inline-block px-3 py-1 rounded-lg bg-brandYellow text-brandBlack font-extrabold text-xs uppercase tracking-wider">
              Public Health, Economics & Society
            </span>
            <h2 class="font-display font-extrabold text-2xl sm:text-3xl text-white">
              Effects
            </h2>
            <p class="text-neutral-200 text-base sm:text-lg leading-relaxed">
              The effects of legal abortion are documented across public health, economics, and society, though they remain the subject of ongoing ethical and policy debate. Additionally, critics of legal abortion argue that widespread access increases the termination of developing fetal life and can place emotional or moral strain on individuals and communities.
            </p>
            <div class="pt-3">
              <button onclick="navigateTo('action')" class="px-6 py-3 rounded-xl bg-brandPink hover:bg-brandPink-dark text-white font-bold text-sm shadow transition-all">
                See How You Can Help →
              </button>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- =========================================================
         PAGE 4: TAKE ACTION
         ========================================================= -->
    <section id="page-action" class="page-section">
      <!-- Subpage Header Banner with Background Image (image_38970a.jpg) -->
      <div class="relative bg-brandBlack text-white py-14 sm:py-20 border-b-4 border-brandPink overflow-hidden">
        <div
          class="absolute inset-0 bg-cover bg-center opacity-30"
          style="background-image: url('image_38970a.jpg');"
          role="img"
          aria-label="Abortion is Healthcare protest signs background"
        ></div>
        <div class="absolute inset-0 bg-gradient-to-r from-brandBlack via-brandBlack/90 to-brandBlack/70"></div>

        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <span class="inline-block px-3 py-1 rounded-lg bg-brandPink text-white font-bold text-xs uppercase tracking-wider mb-3">
            Page 4 • TAKE ACTION
          </span>
          <h1 class="font-display font-extrabold text-3xl sm:text-5xl">
            <span class="text-brandPink-bright">Her Body,</span> <span class="text-brandYellow">Her Right</span>
          </h1>
          <p class="text-neutral-200 text-lg sm:text-xl font-medium mt-2">
            Take Action — Stand With Women & Spread Awareness
          </p>
        </div>
      </div>

      <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 py-12 sm:py-16 space-y-12">
        <!-- Powerful Message Banner -->
        <div class="relative rounded-3xl overflow-hidden bg-gradient-to-br from-brandPink via-brandPink-dark to-brandBlack text-white p-7 sm:p-10 shadow-xl">
          <div
            class="absolute inset-0 bg-cover bg-center opacity-15 mix-blend-luminosity"
            style="background-image: url('image_3896ec.jpg');"
          ></div>
          <div class="relative z-10 space-y-4">
            <span class="inline-block px-3 py-1 rounded-full bg-brandYellow text-brandBlack font-extrabold text-xs uppercase tracking-wider">
              A Message for Our Generation
            </span>
            <p class="text-lg sm:text-2xl font-bold leading-relaxed">
              “In our generation, support was value, women should have freedom to her body, we don't have right to stop them unless it's harmful, protect and care is need for women's body, they should be strong, brave, and have no fear to face it all. Safe abortion should be is a need for every women, no people should stop them or decide for what they want, they have human rights too, women should support women. Healthcare is a must, not a judgement from other people about abortion.”
            </p>
          </div>
        </div>

        <!-- How to Help? (Interactive 5-Point Checklist) -->
        <div class="bg-white rounded-3xl p-6 sm:p-10 shadow-md border border-neutral-200">
          <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4 mb-6">
            <div>
              <h2 class="font-display font-extrabold text-2xl sm:text-3xl text-brandBlack">
                How to help? You should:
              </h2>
              <p class="text-sm text-neutral-600 mt-1">Click each action item below to check off how you will support this advocacy.</p>
            </div>
            <span id="pledge-counter" class="inline-flex items-center px-4 py-2 rounded-xl bg-brandYellow-light text-brandBlack font-extrabold text-sm border border-brandYellow">
              0 / 5 Actions Checked
            </span>
          </div>

          <div class="space-y-3" id="action-checklist">
            <label onclick="updateChecklistCount()" class="flex items-start space-x-4 p-4 rounded-2xl border-2 border-neutral-200 hover:border-brandPink cursor-pointer transition-all bg-neutral-50/70">
              <input type="checkbox" class="action-checkbox mt-1 w-5 h-5 accent-brandPink rounded cursor-pointer" />
              <div>
                <span class="font-bold text-brandBlack text-base block">Read and understand the context</span>
                <span class="text-sm text-neutral-600">Take time to read all pages of this website and understand why bodily autonomy and healthcare matter.</span>
              </div>
            </label>

            <label onclick="updateChecklistCount()" class="flex items-start space-x-4 p-4 rounded-2xl border-2 border-neutral-200 hover:border-brandPink cursor-pointer transition-all bg-neutral-50/70">
              <input type="checkbox" class="action-checkbox mt-1 w-5 h-5 accent-brandPink rounded cursor-pointer" />
              <div>
                <span class="font-bold text-brandBlack text-base block">Share to family, relatives friends, and classmates or in organization</span>
                <span class="text-sm text-neutral-600">Pass this information along to your loved ones, peers, and organizations to build understanding.</span>
              </div>
            </label>

            <label onclick="updateChecklistCount()" class="flex items-start space-x-4 p-4 rounded-2xl border-2 border-neutral-200 hover:border-brandPink cursor-pointer transition-all bg-neutral-50/70">
              <input type="checkbox" class="action-checkbox mt-1 w-5 h-5 accent-brandPink rounded cursor-pointer" />
              <div>
                <span class="font-bold text-brandBlack text-base block">Advocates women to have their courage</span>
                <span class="text-sm text-neutral-600">Stand beside women so they feel strong, brave, and fearless in making their own decisions.</span>
              </div>
            </label>

            <label onclick="updateChecklistCount()" class="flex items-start space-x-4 p-4 rounded-2xl border-2 border-neutral-200 hover:border-brandPink cursor-pointer transition-all bg-neutral-50/70">
              <input type="checkbox" class="action-checkbox mt-1 w-5 h-5 accent-brandPink rounded cursor-pointer" />
              <div>
                <span class="font-bold text-brandBlack text-base block">Encourage women to have their voice about abortion</span>
                <span class="text-sm text-neutral-600">Support safe spaces where women can speak openly without judgment or fear.</span>
              </div>
            </label>

            <label onclick="updateChecklistCount()" class="flex items-start space-x-4 p-4 rounded-2xl border-2 border-neutral-200 hover:border-brandPink cursor-pointer transition-all bg-neutral-50/70">
              <input type="checkbox" class="action-checkbox mt-1 w-5 h-5 accent-brandPink rounded cursor-pointer" />
              <div>
                <span class="font-bold text-brandBlack text-base block">Speak up to leaders and spread awareness</span>
                <span class="text-sm text-neutral-600">Raise awareness in your community and urge leaders to protect women's health and human rights.</span>
              </div>
            </label>
          </div>
        </div>

        <!-- Student Actions & School Campaign Section -->
        <div class="bg-white rounded-3xl p-6 sm:p-9 shadow-md border-2 border-brandYellow space-y-4">
          <span class="inline-block px-3 py-1 rounded-lg bg-brandBlack text-brandYellow font-bold text-xs uppercase tracking-wider">
            School Campaign & Peer Discussion
          </span>
          <h2 class="font-display font-extrabold text-2xl sm:text-3xl text-brandBlack">
            Take Action in Your School & Community
          </h2>
          <p class="text-neutral-700 text-base sm:text-lg leading-relaxed">
            Making an poster about this advocacy and plan a campaign for this, share information to others in school. Have a peer discussion and reasoning, and spread awareness to everyone and share resources.
          </p>
        </div>

        <!-- Final Call-to-Action Banner with Background Image (image_389705.png) -->
        <div class="relative rounded-3xl overflow-hidden bg-brandBlack text-white p-8 sm:p-12 text-center shadow-xl border-b-8 border-brandYellow">
          <div
            class="absolute inset-0 bg-cover bg-center opacity-20"
            style="background-image: url('image_389705.png');"
          ></div>
          <div class="absolute inset-0 bg-brandBlack/80"></div>

          <div class="relative z-10 space-y-6">
            <p class="text-xs uppercase tracking-widest text-brandPink-bright font-bold">Call to Action</p>
            <h2 class="font-display font-extrabold text-2xl sm:text-4xl text-brandYellow max-w-3xl mx-auto leading-snug">
              “Spread awareness to everyone to have a freedom for autonomy.”
            </h2>
            <div class="flex flex-wrap justify-center gap-4 pt-2">
              <button onclick="pledgeSupport()" class="px-7 py-4 rounded-xl bg-brandPink hover:bg-brandPink-dark text-white font-extrabold text-base shadow-lg shadow-brandPink/30 transition-transform active:scale-95">
                Pledge My Support
              </button>
              <button onclick="copyAdvocacyMessage()" class="px-7 py-4 rounded-xl bg-brandYellow hover:bg-brandYellow-dark text-brandBlack font-extrabold text-base shadow-lg transition-transform active:scale-95">
                Copy Advocacy Slogan to Share
              </button>
            </div>
          </div>
        </div>
      </div>
    </section>

  </main>

  <!-- TOAST NOTIFICATION (Replaces alert() cleanly) -->
  <div id="toast-box" class="fixed bottom-5 right-5 z-50 hidden max-w-sm bg-brandBlack text-white border-l-4 border-brandYellow px-5 py-4 rounded-2xl shadow-2xl flex items-center space-x-3">
    <span class="w-3 h-3 rounded-full bg-brandPink flex-shrink-0"></span>
    <p id="toast-message" class="text-sm font-semibold"></p>
  </div>

  <!-- FOOTER -->
  <footer class="bg-brandBlack text-neutral-400 border-t border-neutral-800 py-8 mt-auto">
    <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col sm:flex-row items-center justify-between gap-4 text-center sm:text-left">
      <div class="flex items-center space-x-3">
        <img
          src="image_389386.png"
          alt="Abortion is Health Care Logo"
          class="w-10 h-10 rounded-xl object-cover border border-brandPink-soft flex-shrink-0"
          onerror="this.style.display='none'"
        />
        <div>
          <p class="font-display font-bold text-white text-base">
            <span class="text-brandPink-bright">Her Body,</span> <span class="text-brandYellow">Her Right</span>: The Fight for Autonomy
          </p>
          <p class="text-xs text-neutral-400 mt-1">
            Empowerment Technology • Independent Learning Activity by <span class="text-white font-semibold">Laryn Christine D. Lopez</span> (12 - Hobbes)
          </p>
        </div>
      </div>
      <div class="flex flex-wrap justify-center gap-4 text-xs font-semibold">
        <button onclick="navigateTo('home')" class="hover:text-brandYellow transition-colors">Home</button>
        <button onclick="navigateTo('about')" class="hover:text-brandYellow transition-colors">About My Advocacy</button>
        <button onclick="navigateTo('problem')" class="hover:text-brandYellow transition-colors">The Problem</button>
        <button onclick="navigateTo('action')" class="hover:text-brandYellow transition-colors">Take Action</button>
      </div>
    </div>
  </footer>

  <!-- JAVASCRIPT FOR NAVIGATION & INTERACTIVITY -->
  <script>
    // Navigate between the 4 advocacy pages
    function navigateTo(pageId) {
      const sections = document.querySelectorAll('.page-section');
      sections.forEach(sec => sec.classList.remove('active'));

      const target = document.getElementById('page-' + pageId);
      if (target) {
        target.classList.add('active');
      }

      // Update Desktop Nav active states
      const desktopButtons = document.querySelectorAll('.nav-btn');
      desktopButtons.forEach(btn => {
        btn.classList.remove('bg-brandPink', 'text-white', 'shadow', 'font-bold');
        btn.classList.add('text-neutral-200', 'font-semibold');
      });
      const activeDesktopBtn = document.getElementById('nav-' + pageId);
      if (activeDesktopBtn) {
        activeDesktopBtn.classList.remove('text-neutral-200', 'font-semibold');
        activeDesktopBtn.classList.add('bg-brandPink', 'text-white', 'shadow', 'font-bold');
      }

      // Update Mobile Nav active states
      const mobileButtons = document.querySelectorAll('.m-nav-btn');
      mobileButtons.forEach(btn => {
        btn.classList.remove('bg-brandPink', 'text-white', 'font-bold');
        btn.classList.add('text-neutral-200', 'font-semibold');
      });
      const activeMobileBtn = document.getElementById('m-nav-' + pageId);
      if (activeMobileBtn) {
        activeMobileBtn.classList.remove('text-neutral-200', 'font-semibold');
        activeMobileBtn.classList.add('bg-brandPink', 'text-white', 'font-bold');
      }

      // Close mobile drawer if open
      const mobileMenu = document.getElementById('mobile-menu');
      if (!mobileMenu.classList.contains('hidden')) {
        toggleMobileMenu();
      }

      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    // Toggle mobile navigation drawer
    function toggleMobileMenu() {
      const menu = document.getElementById('mobile-menu');
      const openIcon = document.getElementById('menu-icon-open');
      const closeIcon = document.getElementById('menu-icon-close');

      menu.classList.toggle('hidden');
      openIcon.classList.toggle('hidden');
      closeIcon.classList.toggle('hidden');
    }

    // Update interactive checklist counter on Page 4
    function updateChecklistCount() {
      const checkboxes = document.querySelectorAll('.action-checkbox');
      let checked = 0;
      checkboxes.forEach(cb => {
        if (cb.checked) checked++;
      });
      const counter = document.getElementById('pledge-counter');
      if (counter) {
        counter.textContent = `${checked} / ${checkboxes.length} Actions Checked`;
      }
    }

    // Toast notification helper
    let toastTimeout;
    function showToast(msg) {
      const box = document.getElementById('toast-box');
      const text = document.getElementById('toast-message');
      text.textContent = msg;
      box.classList.remove('hidden');

      clearTimeout(toastTimeout);
      toastTimeout = setTimeout(() => {
        box.classList.add('hidden');
      }, 3500);
    }

    // Pledge Support action
    function pledgeSupport() {
      showToast('Thank you for standing up for bodily autonomy and reproductive freedom!');
    }

    // Copy slogan using fallback-safe execCommand
    function copyAdvocacyMessage() {
      const shareText = 'Her Body, Her Right: The Fight for Autonomy — "Stop Meddling, She has right to decide on her own body." Spread awareness to everyone to have a freedom for autonomy.';
      const tempInput = document.createElement('textarea');
      tempInput.value = shareText;
      document.body.appendChild(tempInput);
      tempInput.select();
      try {
        document.execCommand('copy');
        showToast('Advocacy message copied! Ready to share with friends and classmates.');
      } catch (err) {
        showToast('Spread awareness: "Her Body, Her Right: The Fight for Autonomy"');
      }
      document.body.removeChild(tempInput);
    }
  </script>
</body>
</html>
