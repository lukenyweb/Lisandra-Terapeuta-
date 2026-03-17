<html lang="pt">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Lisandra Sebastião — Terapeuta Holística</title>
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,300;0,400;0,600;1,300;1,400&family=Jost:wght@300;400;500&display=swap" rel="stylesheet">
  <style>
    :root {
      --cream: #FAF7F2;
      --white: #FFFFFF;
      --sage: #8BAF8D;
      --sage-light: #B8D4BA;
      --sage-dim: #D6E8D7;
      --sand: #C4A882;
      --sand-light: #E8D5BC;
      --text: #2C2C2C;
      --text-mid: #6B6B6B;
      --text-light: #9E9E9E;
      --border: rgba(139,175,141,0.2);
    }

    * { margin: 0; padding: 0; box-sizing: border-box; }
    html { scroll-behavior: smooth; }
    body {
      font-family: 'Jost', sans-serif;
      background: var(--cream);
      color: var(--text);
      overflow-x: hidden;
    }

    /* ─── NAV ─── */
    nav {
      position: fixed; top: 0; left: 0; right: 0; z-index: 100;
      padding: 20px 60px;
      display: flex; justify-content: space-between; align-items: center;
      background: rgba(250,247,242,0.92);
      backdrop-filter: blur(12px);
      border-bottom: 1px solid var(--border);
    }
    .nav-logo {
      font-family: 'Playfair Display', serif;
      font-size: 18px; font-weight: 400;
      color: var(--text); letter-spacing: 0.5px;
    }
    .nav-logo span { color: var(--sage); }
    .nav-links { display: flex; gap: 36px; }
    .nav-links a {
      font-size: 12px; letter-spacing: 2px; text-transform: uppercase;
      color: var(--text-mid); text-decoration: none; transition: color .3s;
      font-weight: 400;
    }
    .nav-links a:hover { color: var(--sage); }
    .nav-cta {
      padding: 10px 28px;
      background: var(--sage);
      color: white; border: none;
      font-family: 'Jost'; font-size: 11px; font-weight: 500;
      letter-spacing: 2px; text-transform: uppercase;
      text-decoration: none; border-radius: 50px;
      transition: all .3s; cursor: pointer;
    }
    .nav-cta:hover { background: #6E9870; transform: translateY(-1px); }
    .nav-burger { display: none; flex-direction: column; gap: 5px; cursor: pointer; background: none; border: none; padding: 4px; }
    .nav-burger span { display: block; width: 22px; height: 1.5px; background: var(--text); transition: all .3s; }

    /* Mobile Menu */
    .mobile-menu {
      display: none;
      position: fixed; top: 0; left: 0; right: 0; bottom: 0;
      background: var(--cream); z-index: 99;
      flex-direction: column; align-items: center; justify-content: center;
      gap: 40px;
    }
    .mobile-menu.open { display: flex; }
    .mobile-menu a {
      font-family: 'Playfair Display', serif;
      font-size: 28px; font-weight: 300;
      color: var(--text); text-decoration: none;
      transition: color .3s;
    }
    .mobile-menu a:hover { color: var(--sage); }
    .mobile-close {
      position: absolute; top: 24px; right: 24px;
      background: none; border: none; font-size: 28px;
      color: var(--text-mid); cursor: pointer;
    }

    /* ─── HERO ─── */
    #hero {
      min-height: 100vh;
      display: flex; align-items: center;
      padding: 120px 60px 80px;
      position: relative; overflow: hidden;
    }
    .hero-bg-circle {
      position: absolute; top: -100px; right: -150px;
      width: 600px; height: 600px; border-radius: 50%;
      background: radial-gradient(circle, rgba(139,175,141,0.15) 0%, transparent 70%);
      pointer-events: none;
    }
    .hero-bg-circle2 {
      position: absolute; bottom: -80px; left: -100px;
      width: 400px; height: 400px; border-radius: 50%;
      background: radial-gradient(circle, rgba(196,168,130,0.12) 0%, transparent 70%);
      pointer-events: none;
    }
    .hero-inner {
      max-width: 1200px; margin: 0 auto; width: 100%;
      display: grid; grid-template-columns: 1fr 1fr; gap: 80px; align-items: center;
    }
    .hero-label {
      font-size: 11px; letter-spacing: 4px; text-transform: uppercase;
      color: var(--sage); margin-bottom: 20px;
      opacity: 0; animation: fadeUp .7s .2s forwards;
    }
    .hero-title {
      font-family: 'Playfair Display', serif;
      font-size: clamp(42px, 5.5vw, 72px);
      font-weight: 300; line-height: 1.1;
      color: var(--text); margin-bottom: 24px;
      opacity: 0; animation: fadeUp .8s .35s forwards;
    }
    .hero-title em { font-style: italic; color: var(--sage); }
    .hero-sub {
      font-size: 16px; font-weight: 300;
      color: var(--text-mid); line-height: 1.9;
      max-width: 420px; margin-bottom: 40px;
      opacity: 0; animation: fadeUp .8s .5s forwards;
    }
    .hero-btns {
      display: flex; gap: 16px; flex-wrap: wrap;
      opacity: 0; animation: fadeUp .8s .65s forwards;
    }
    .btn-primary {
      padding: 15px 38px; background: var(--sage); color: white;
      border: none; font-family: 'Jost'; font-size: 12px; font-weight: 500;
      letter-spacing: 2px; text-transform: uppercase;
      border-radius: 50px; cursor: pointer; transition: all .3s;
      text-decoration: none; display: inline-block;
    }
    .btn-primary:hover { background: #6E9870; transform: translateY(-2px); box-shadow: 0 12px 32px rgba(139,175,141,0.35); }
    .btn-outline {
      padding: 14px 38px; background: transparent; color: var(--text);
      border: 1.5px solid rgba(44,44,44,0.25); font-family: 'Jost'; font-size: 12px; font-weight: 500;
      letter-spacing: 2px; text-transform: uppercase;
      border-radius: 50px; cursor: pointer; transition: all .3s;
      text-decoration: none; display: inline-block;
    }
    .btn-outline:hover { border-color: var(--sage); color: var(--sage); }

    /* Hero image side */
    .hero-visual {
      position: relative;
      opacity: 0; animation: fadeIn .9s .4s forwards;
    }
    .hero-img-wrap {
      border-radius: 60% 40% 55% 45% / 50% 55% 45% 50%;
      overflow: hidden; aspect-ratio: 4/5;
      background: var(--sage-dim);
    }
    .hero-img-wrap img {
      width: 100%; height: 100%; object-fit: cover;
      filter: saturate(0.85);
    }
    .hero-badge {
      position: absolute; bottom: 40px; left: -30px;
      background: white; border-radius: 16px;
      padding: 18px 24px; box-shadow: 0 8px 32px rgba(0,0,0,0.08);
      display: flex; align-items: center; gap: 12px;
    }
    .hero-badge-icon { font-size: 28px; }
    .hero-badge-text { font-size: 13px; color: var(--text-mid); line-height: 1.4; }
    .hero-badge-text strong { display: block; color: var(--text); font-weight: 500; }
    .hero-dots {
      position: absolute; top: 30px; right: -20px;
      display: grid; grid-template-columns: repeat(4, 1fr); gap: 8px;
    }
    .hero-dots span {
      width: 6px; height: 6px; border-radius: 50%;
      background: var(--sage-light); display: block;
    }

    /* ─── SOBRE ─── */
    #sobre {
      padding: 120px 60px;
      background: white;
    }
    .sobre-inner {
      max-width: 1200px; margin: 0 auto;
      display: grid; grid-template-columns: 1fr 1.2fr; gap: 96px; align-items: center;
    }
    .sobre-img {
      border-radius: 12px; overflow: hidden;
      aspect-ratio: 3/4; background: var(--sage-dim);
      position: relative;
    }
    .sobre-img img { width: 100%; height: 100%; object-fit: cover; filter: saturate(0.8); }
    .sobre-img::after {
      content: ''; position: absolute;
      bottom: 0; left: 0; right: 0; height: 40%;
      background: linear-gradient(to top, rgba(139,175,141,0.2), transparent);
    }
    .sec-label { font-size: 11px; letter-spacing: 4px; text-transform: uppercase; color: var(--sage); margin-bottom: 14px; }
    .sec-title {
      font-family: 'Playfair Display', serif;
      font-size: clamp(30px, 3.5vw, 46px); font-weight: 300;
      line-height: 1.15; color: var(--text); margin-bottom: 22px;
    }
    .sec-title em { font-style: italic; color: var(--sand); }
    .sec-text { font-size: 15px; color: var(--text-mid); line-height: 1.95; margin-bottom: 18px; font-weight: 300; }
    .sobre-valores {
      display: grid; grid-template-columns: 1fr 1fr; gap: 16px; margin-top: 32px;
    }
    .valor-item {
      display: flex; align-items: flex-start; gap: 10px;
      padding: 16px; border-radius: 10px;
      background: var(--cream); border: 1px solid var(--border);
    }
    .valor-icon { font-size: 20px; flex-shrink: 0; margin-top: 2px; }
    .valor-text { font-size: 13px; color: var(--text-mid); line-height: 1.6; }
    .valor-text strong { display: block; color: var(--text); font-weight: 500; margin-bottom: 2px; font-size: 13px; }

    /* ─── SERVIÇOS ─── */
    #servicos { padding: 120px 60px; background: var(--cream); }
    .servicos-inner { max-width: 1200px; margin: 0 auto; }
    .servicos-head { text-align: center; max-width: 520px; margin: 0 auto 64px; }
    .servicos-grid {
      display: grid; grid-template-columns: repeat(3, 1fr); gap: 24px;
    }
    .svc-card {
      background: white; border-radius: 16px;
      padding: 40px 32px; border: 1px solid var(--border);
      transition: all .4s; position: relative; overflow: hidden;
    }
    .svc-card::before {
      content: ''; position: absolute; top: 0; left: 0; right: 0; height: 3px;
      background: linear-gradient(90deg, var(--sage), var(--sage-light));
      transform: scaleX(0); transition: transform .4s; transform-origin: left;
    }
    .svc-card:hover { transform: translateY(-6px); box-shadow: 0 20px 48px rgba(0,0,0,0.07); border-color: var(--sage-light); }
    .svc-card:hover::before { transform: scaleX(1); }
    .svc-icon { font-size: 36px; margin-bottom: 18px; display: block; }
    .svc-title {
      font-family: 'Playfair Display', serif;
      font-size: 22px; font-weight: 400; color: var(--text); margin-bottom: 12px;
    }
    .svc-desc { font-size: 14px; color: var(--text-mid); line-height: 1.85; font-weight: 300; }
    .svc-divider {
      width: 32px; height: 1px; background: var(--sage-light);
      margin: 18px 0;
    }
    .svc-beneficio { font-size: 12px; color: var(--sage); letter-spacing: 0.5px; }

    /* ─── TESTEMUNHOS ─── */
    #testemunhos { padding: 100px 60px; background: white; }
    .test-inner { max-width: 1200px; margin: 0 auto; }
    .test-head { text-align: center; margin-bottom: 56px; }
    .test-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 24px; }
    .test-card {
      background: var(--cream); border-radius: 16px;
      padding: 36px 28px; border: 1px solid var(--border);
      transition: border-color .3s;
    }
    .test-card:hover { border-color: var(--sage-light); }
    .test-stars { color: var(--sand); font-size: 14px; letter-spacing: 2px; margin-bottom: 16px; }
    .test-text {
      font-family: 'Playfair Display', serif;
      font-size: 17px; font-style: italic; font-weight: 300;
      color: var(--text); line-height: 1.7; margin-bottom: 20px;
    }
    .test-author { font-size: 11px; letter-spacing: 2px; text-transform: uppercase; color: var(--text-light); }

    /* ─── CONTACTO ─── */
    #contacto {
      padding: 120px 60px;
      background: linear-gradient(135deg, var(--sage) 0%, #6E9870 100%);
      text-align: center; position: relative; overflow: hidden;
    }
    #contacto::before {
      content: ''; position: absolute; top: -100px; right: -100px;
      width: 400px; height: 400px; border-radius: 50%;
      background: rgba(255,255,255,0.06); pointer-events: none;
    }
    #contacto::after {
      content: ''; position: absolute; bottom: -80px; left: -80px;
      width: 300px; height: 300px; border-radius: 50%;
      background: rgba(255,255,255,0.04); pointer-events: none;
    }
    .contact-inner { max-width: 680px; margin: 0 auto; position: relative; z-index: 1; }
    .contact-label { font-size: 11px; letter-spacing: 4px; text-transform: uppercase; color: rgba(255,255,255,0.65); margin-bottom: 16px; }
    .contact-title {
      font-family: 'Playfair Display', serif;
      font-size: clamp(36px, 5vw, 60px); font-weight: 300;
      color: white; line-height: 1.15; margin-bottom: 20px;
    }
    .contact-title em { font-style: italic; opacity: 0.85; }
    .contact-sub { font-size: 16px; color: rgba(255,255,255,0.72); line-height: 1.8; margin-bottom: 44px; font-weight: 300; }
    .contact-btns { display: flex; gap: 16px; justify-content: center; flex-wrap: wrap; }
    .btn-white {
      padding: 16px 40px; background: white; color: var(--sage);
      border: none; font-family: 'Jost'; font-size: 12px; font-weight: 600;
      letter-spacing: 2px; text-transform: uppercase;
      border-radius: 50px; cursor: pointer; transition: all .3s;
      text-decoration: none; display: inline-flex; align-items: center; gap: 10px;
    }
    .btn-white:hover { transform: translateY(-2px); box-shadow: 0 16px 40px rgba(0,0,0,0.15); }
    .btn-white-outline {
      padding: 15px 40px; background: transparent; color: white;
      border: 1.5px solid rgba(255,255,255,0.5); font-family: 'Jost'; font-size: 12px; font-weight: 500;
      letter-spacing: 2px; text-transform: uppercase;
      border-radius: 50px; cursor: pointer; transition: all .3s;
      text-decoration: none; display: inline-block;
    }
    .btn-white-outline:hover { background: rgba(255,255,255,0.12); border-color: white; }

    /* ─── FOOTER ─── */
    footer {
      padding: 32px 60px;
      background: var(--text);
      display: flex; justify-content: space-between; align-items: center;
    }
    .footer-logo {
      font-family: 'Playfair Display', serif;
      font-size: 16px; font-weight: 300; color: rgba(255,255,255,0.7);
    }
    .footer-copy { font-size: 11px; color: rgba(255,255,255,0.3); letter-spacing: 1px; }

    /* ─── ANIMATIONS ─── */
    @keyframes fadeUp {
      from { opacity: 0; transform: translateY(24px); }
      to   { opacity: 1; transform: translateY(0); }
    }
    @keyframes fadeIn {
      from { opacity: 0; }
      to   { opacity: 1; }
    }
    .reveal { opacity: 0; transform: translateY(24px); transition: opacity .6s ease, transform .6s ease; }
    .reveal.visible { opacity: 1; transform: translateY(0); }

    /* ─── MOBILE ─── */
    @media (max-width: 900px) {
      nav { padding: 18px 24px; }
      .nav-links, .nav-cta { display: none; }
      .nav-burger { display: flex; }
      #hero { padding: 100px 24px 60px; }
      .hero-inner { grid-template-columns: 1fr; gap: 48px; }
      .hero-visual { order: -1; }
      .hero-badge { left: 10px; bottom: 20px; }
      .hero-dots { display: none; }
      #sobre { padding: 80px 24px; }
      .sobre-inner { grid-template-columns: 1fr; gap: 40px; }
      .sobre-img { aspect-ratio: 4/3; }
      #servicos { padding: 80px 24px; }
      .servicos-grid { grid-template-columns: 1fr; }
      #testemunhos { padding: 80px 24px; }
      .test-grid { grid-template-columns: 1fr; }
      #contacto { padding: 80px 24px; }
      footer { flex-direction: column; gap: 12px; padding: 24px; text-align: center; }
      .sobre-valores { grid-template-columns: 1fr; }
    }
  </style>
</head>
<body>

  <!-- NAV -->
  <nav>
    <div class="nav-logo">Lisandra <span>Sebastião</span></div>
    <div class="nav-links">
      <a href="#sobre">Sobre</a>
      <a href="#servicos">Serviços</a>
      <a href="#testemunhos">Testemunhos</a>
      <a href="#contacto">Contacto</a>
    </div>
    <a href="https://wa.me/351XXXXXXXXX?text=Olá!%20Gostaria%20de%20marcar%20uma%20sessão." target="_blank" class="nav-cta">Marcar Sessão</a>
    <button class="nav-burger" onclick="document.getElementById('mobileMenu').classList.toggle('open')">
      <span></span><span></span><span></span>
    </button>
  </nav>

  <!-- MOBILE MENU -->
  <div class="mobile-menu" id="mobileMenu">
    <button class="mobile-close" onclick="document.getElementById('mobileMenu').classList.remove('open')">✕</button>
    <a href="#sobre" onclick="document.getElementById('mobileMenu').classList.remove('open')">Sobre</a>
    <a href="#servicos" onclick="document.getElementById('mobileMenu').classList.remove('open')">Serviços</a>
    <a href="#testemunhos" onclick="document.getElementById('mobileMenu').classList.remove('open')">Testemunhos</a>
    <a href="#contacto" onclick="document.getElementById('mobileMenu').classList.remove('open')">Contacto</a>
  </div>

  <!-- HERO -->
  <section id="hero">
    <div class="hero-bg-circle"></div>
    <div class="hero-bg-circle2"></div>
    <div class="hero-inner">
      <div class="hero-text">
        <p class="hero-label">Terapeuta Holística · Entroncamento</p>
        <h1 class="hero-title">
          Equilíbrio para<br>o seu <em>corpo</em><br>e alma
        </h1>
        <p class="hero-sub">Através da terapia holística, ajudo-a a encontrar harmonia interior, aliviar o stress e despertar o seu potencial de cura natural.</p>
        <div class="hero-btns">
          <a href="https://wa.me/351XXXXXXXXX?text=Olá!%20Gostaria%20de%20marcar%20uma%20sessão." target="_blank" class="btn-primary">
            Marcar Sessão
          </a>
          <a href="#servicos" class="btn-outline">Ver Serviços</a>
        </div>
      </div>
      <div class="hero-visual">
        <div class="hero-img-wrap">
          <img src="https://images.unsplash.com/photo-1506126613408-eca07ce68773?auto=format&fit=crop&w=800&q=80" alt="Terapia Holística">
        </div>
        <div class="hero-badge">
          <div class="hero-badge-icon">🌿</div>
          <div class="hero-badge-text">
            <strong>Bem-estar Total</strong>
            Corpo · Mente · Espírito
          </div>
        </div>
        <div class="hero-dots">
          <span></span><span></span><span></span><span></span>
          <span></span><span></span><span></span><span></span>
          <span></span><span></span><span></span><span></span>
        </div>
      </div>
    </div>
  </section>

  <!-- SOBRE -->
  <section id="sobre">
    <div class="sobre-inner">
      <div class="sobre-img reveal">
        <img src="https://images.unsplash.com/photo-1544367567-0f2fcb009e0b?auto=format&fit=crop&w=700&q=80" alt="Lisandra Sebastião">
      </div>
      <div>
        <div class="sec-label reveal">Sobre Mim</div>
        <h2 class="sec-title reveal">Lisandra <em>Sebastião</em><br>Terapeuta Holística</h2>
        <p class="sec-text reveal">Sou terapeuta holística dedicada a apoiar cada pessoa na sua jornada de equilíbrio e bem-estar. Acredito que a cura verdadeira acontece quando tratamos o ser humano na sua totalidade — corpo, mente e espírito.</p>
        <p class="sec-text reveal">Com uma abordagem cuidadosa e personalizada, cada sessão é um espaço seguro para si encontrar clareza, alívio e renovação interior.</p>
        <div class="sobre-valores reveal">
          <div class="valor-item">
            <div class="valor-icon">🌱</div>
            <div class="valor-text"><strong>Abordagem Natural</strong>Técnicas suaves e respeitosas com o seu ritmo</div>
          </div>
          <div class="valor-item">
            <div class="valor-icon">💛</div>
            <div class="valor-text"><strong>Espaço Seguro</strong>Confidencialidade e acolhimento total</div>
          </div>
          <div class="valor-item">
            <div class="valor-icon">✨</div>
            <div class="valor-text"><strong>Personalizado</strong>Cada sessão adaptada às suas necessidades</div>
          </div>
          <div class="valor-item">
            <div class="valor-icon">🤝</div>
            <div class="valor-text"><strong>Acompanhamento</strong>Suporte contínuo na sua jornada</div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- SERVIÇOS -->
  <section id="servicos">
    <div class="servicos-inner">
      <div class="servicos-head">
        <div class="sec-label reveal">O Que Ofereço</div>
        <h2 class="sec-title reveal">Os Meus <em>Serviços</em></h2>
        <p class="sec-text reveal" style="text-align:center">Cada terapia é cuidadosamente escolhida para promover o seu bem-estar e equilíbrio interior.</p>
      </div>
      <div class="servicos-grid">
        <div class="svc-card reveal">
          <span class="svc-icon">🌸</span>
          <div class="svc-title">Terapia Holística</div>
          <p class="svc-desc">Abordagem integrativa que une técnicas de cura para equilibrar todas as dimensões do seu ser.</p>
          <div class="svc-divider"></div>
          <div class="svc-beneficio">✦ Equilíbrio · Harmonia · Bem-estar</div>
        </div>
        <div class="svc-card reveal">
          <span class="svc-icon">🧘</span>
          <div class="svc-title">Meditação Guiada</div>
          <p class="svc-desc">Sessões de meditação personalizadas para reduzir o stress, ansiedade e promover paz interior.</p>
          <div class="svc-divider"></div>
          <div class="svc-beneficio">✦ Calma · Foco · Clareza Mental</div>
        </div>
        <div class="svc-card reveal">
          <span class="svc-icon">✨</span>
          <div class="svc-title">Reiki</div>
          <p class="svc-desc">Técnica de canalização de energia vital para desbloqueio emocional e reequilíbrio do corpo.</p>
          <div class="svc-divider"></div>
          <div class="svc-beneficio">✦ Energia · Cura · Renovação</div>
        </div>
        <div class="svc-card reveal">
          <span class="svc-icon">🌿</span>
          <div class="svc-title">Aromaterapia</div>
          <p class="svc-desc">Uso terapêutico de óleos essenciais naturais para promover relaxamento profundo e vitalidade.</p>
          <div class="svc-divider"></div>
          <div class="svc-beneficio">✦ Relaxamento · Vitalidade · Equilíbrio</div>
        </div>
        <div class="svc-card reveal">
          <span class="svc-icon">💆</span>
          <div class="svc-title">Massagem Terapêutica</div>
          <p class="svc-desc">Técnicas manuais suaves para alívio de tensões, dores musculares e profundo relaxamento.</p>
          <div class="svc-divider"></div>
          <div class="svc-beneficio">✦ Alívio · Relaxamento · Leveza</div>
        </div>
        <div class="svc-card reveal">
          <span class="svc-icon">🌙</span>
          <div class="svc-title">Coaching de Bem-estar</div>
          <p class="svc-desc">Acompanhamento personalizado para criar novos hábitos de saúde e uma vida mais equilibrada.</p>
          <div class="svc-divider"></div>
          <div class="svc-beneficio">✦ Transformação · Hábitos · Propósito</div>
        </div>
      </div>
    </div>
  </section>

  <!-- TESTEMUNHOS -->
  <section id="testemunhos">
    <div class="test-inner">
      <div class="test-head">
        <div class="sec-label reveal">Testemunhos</div>
        <h2 class="sec-title reveal">O Que Dizem <em>as Minhas</em> Clientes</h2>
      </div>
      <div class="test-grid">
        <div class="test-card reveal">
          <div class="test-stars">★★★★★</div>
          <div class="test-text">"As sessões com a Lisandra transformaram completamente a minha vida. Sinto-me mais leve, equilibrada e em paz comigo mesma."</div>
          <div class="test-author">— Maria F., Entroncamento</div>
        </div>
        <div class="test-card reveal">
          <div class="test-stars">★★★★★</div>
          <div class="test-text">"Cheguei com ansiedade severa e saí com ferramentas reais para gerir o meu dia a dia. Recomendo de olhos fechados!"</div>
          <div class="test-author">— Ana S., Tomar</div>
        </div>
        <div class="test-card reveal">
          <div class="test-stars">★★★★★</div>
          <div class="test-text">"A Lisandra tem um dom especial para nos fazer sentir ouvidas e acolhidas. Cada sessão é uma experiência única e transformadora."</div>
          <div class="test-author">— Carla M., Abrantes</div>
        </div>
      </div>
    </div>
  </section>

  <!-- CONTACTO -->
  <section id="contacto">
    <div class="contact-inner">
      <div class="contact-label">Vamos Conversar</div>
      <h2 class="contact-title">Pronta para começar<br>a sua <em>jornada?</em></h2>
      <p class="contact-sub">Dê o primeiro passo para o seu equilíbrio. Entre em contacto e juntas encontramos a terapia ideal para si.</p>
      <div class="contact-btns">
        <a href="https://wa.me/351XXXXXXXXX?text=Olá%20Lisandra!%20Gostaria%20de%20saber%20mais%20sobre%20as%20suas%20terapias." target="_blank" class="btn-white">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="currentColor">
            <path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413z"/>
          </svg>
          Falar no WhatsApp
        </a>
        <a href="#sobre" class="btn-white-outline">Conhecer Melhor</a>
      </div>
    </div>
  </section>

  <!-- FOOTER -->
  <footer>
    <div class="footer-logo">Lisandra Sebastião · Terapeuta Holística</div>
    <div class="footer-copy">© 2026 · Todos os direitos reservados</div>
  </footer>

  <script>
    // Scroll reveal
    const obs = new IntersectionObserver(entries => {
      entries.forEach(e => { if (e.isIntersecting) e.target.classList.add('visible'); });
    }, { threshold: 0.1 });
    document.querySelectorAll('.reveal').forEach(el => obs.observe(el));

    // Stagger grid children
    document.querySelectorAll('.servicos-grid, .test-grid, .sobre-valores').forEach(grid => {
      [...grid.children].forEach((child, i) => { child.style.transitionDelay = (i * 0.1) + 's'; });
    });
  </script>
</body>
</html>
