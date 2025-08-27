<!DOCTYPE html><html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>S A I G ACADEMY — Crypto Trading & Education</title>
  <meta name="description" content="S A I G ACADEMY by Shamsi Alhassan Idris — professional cryptocurrency trading, education, and consulting." />
  <meta name="keywords" content="S A I G Academy, cryptocurrency, crypto trading, bitcoin, education, training, consulting, Nigeria" />
  <meta property="og:title" content="S A I G ACADEMY" />
  <meta property="og:description" content="Professional crypto trading education & consulting." />
  <meta property="og:type" content="website" />
  <meta property="og:image" content="assets/og-image.jpg" />
  <meta name="theme-color" content="#0f172a" />
  <link rel="icon" href="assets/favicon.png" />
  <style>
    :root{
      --bg: #0b1220;         /* deep navy */
      --bg-soft: #111a2e;    /* card */
      --bg-softer:#0f172a;   /* sections */
      --text: #e5e7eb;       /* light */
      --muted:#9aa3b2;       /* muted */
      --brand:#22d3ee;       /* cyan */
      --brand-2:#60a5fa;     /* blue */
      --accent:#34d399;      /* green */
      --danger:#ef4444;      /* red */
      --ring: 0 0 0 4px rgba(34,211,238,.25);
      --radius: 16px;
      --shadow: 0 10px 30px rgba(0,0,0,.35);
    }
    *{box-sizing:border-box}
    html,body{margin:0;padding:0;background:var(--bg);color:var(--text);font-family:system-ui,-apple-system,Segoe UI,Roboto,Inter,Ubuntu,Arial,sans-serif;scroll-behavior:smooth}
    a{color:var(--brand);text-decoration:none}
    a:hover{opacity:.9}
    .container{max-width:1100px;margin:0 auto;padding:0 20px}
    header{position:sticky;top:0;backdrop-filter:saturate(160%) blur(8px);background:rgba(11,18,32,.6);border-bottom:1px solid rgba(255,255,255,.06);z-index:50}
    .nav{display:flex;align-items:center;justify-content:space-between;padding:14px 0}
    .logo{display:flex;gap:10px;align-items:center;font-weight:800;letter-spacing:.06em}
    .logo-badge{width:36px;height:36px;border-radius:10px;background:linear-gradient(135deg,var(--brand),var(--brand-2));display:grid;place-items:center;color:#00111a;font-weight:900}
    nav ul{display:flex;gap:22px;list-style:none;margin:0;padding:0}
    nav a{color:var(--text);opacity:.9}
    .cta{padding:10px 16px;border-radius:999px;background:linear-gradient(135deg,var(--brand),var(--accent));color:#00111a;font-weight:700;box-shadow:var(--shadow)}
    .menu-btn{display:none}/* Hero */
.hero{background:radial-gradient(1000px 400px at 50% -100px,rgba(34,211,238,.25),transparent),
       radial-gradient(700px 300px at 90% 20%,rgba(96,165,250,.18),transparent),
       var(--bg-softer);}
.hero .wrap{display:grid;grid-template-columns:1.2fr .8fr;gap:32px;align-items:center;padding:72px 0}
h1{font-size:clamp(32px,5vw,56px);line-height:1.05;margin:0 0 12px}
.lead{font-size:clamp(16px,2.2vw,20px);color:var(--muted);margin:0 0 22px}
.hero-card{background:linear-gradient(180deg,rgba(255,255,255,.06),rgba(255,255,255,0));border:1px solid rgba(255,255,255,.08);padding:22px;border-radius:var(--radius)}
.badges{display:flex;gap:10px;flex-wrap:wrap;margin:18px 0}
.badge{border:1px solid rgba(255,255,255,.14);padding:8px 12px;border-radius:999px;font-size:13px;color:var(--muted)}

/* Sections */
section{padding:64px 0;border-top:1px dashed rgba(255,255,255,.08)}
h2{font-size:clamp(24px,3.5vw,36px);margin:0 0 10px}
p{line-height:1.7}
.grid{display:grid;gap:18px}
.cards{grid-template-columns:repeat(3,minmax(0,1fr))}
.card{background:var(--bg-soft);border:1px solid rgba(255,255,255,.08);border-radius:var(--radius);padding:20px;box-shadow:var(--shadow);min-height:100%}
.card h3{margin:0 0 6px}
.muted{color:var(--muted)}

/* Pricing */
.pricing{grid-template-columns:repeat(3,minmax(0,1fr))}
.price{font-size:36px;font-weight:900}

/* Contact */
form{display:grid;gap:12px}
input,textarea{background:#0b1426;border:1px solid rgba(255,255,255,.10);color:var(--text);padding:12px 14px;border-radius:12px}
input:focus,textarea:focus{outline:none;box-shadow:var(--ring);border-color:var(--brand)}
textarea{min-height:120px;resize:vertical}
.btn{background:linear-gradient(135deg,var(--brand),var(--brand-2));border:none;color:#00111a;font-weight:800;padding:12px 18px;border-radius:12px;cursor:pointer}
.btn:hover{filter:brightness(1.05)}

/* Footer */
footer{padding:26px 0;color:var(--muted);border-top:1px solid rgba(255,255,255,.06)}

/* Responsive */
@media (max-width:900px){
  .hero .wrap{grid-template-columns:1fr}
  .cards,.pricing{grid-template-columns:1fr}
  nav ul{display:none}
  .menu-btn{display:inline-flex;gap:8px;align-items:center;border:1px solid rgba(255,255,255,.12);padding:8px 12px;border-radius:10px;background:#0f172a;color:var(--text)}
  .mobile{display:none;flex-direction:column;gap:14px;padding:14px 0}
  .mobile a{padding:10px 0;border-bottom:1px dashed rgba(255,255,255,.08)}
}

  </style>
</head>
<body>
  <header>
    <div class="container nav">
      <div class="logo" aria-label="S A I G ACADEMY">
        <div class="logo-badge">SA</div>
        <span>S A I G ACADEMY</span>
      </div>
      <nav>
        <button class="menu-btn" id="menuBtn" aria-controls="mobileNav" aria-expanded="false">☰ Menu</button>
        <ul aria-label="Primary Navigation">
          <li><a href="#home">Home</a></li>
          <li><a href="#about">About</a></li>
          <li><a href="#services">Services</a></li>
          <li><a href="#contact">Contact</a></li>
          <li><a class="cta" href="https://www.facebook.com/share/15tHE5eGZ8/" target="_blank" rel="noopener">Facebook</a></li>
        </ul>
        <div id="mobileNav" class="mobile">
          <a href="#home" onclick="toggleMenu(false)">Home</a>
          <a href="#about" onclick="toggleMenu(false)">About</a>
          <a href="#services" onclick="toggleMenu(false)">Services</a>
          <a href="#contact" onclick="toggleMenu(false)">Contact</a>
          <a href="https://www.facebook.com/share/15tHE5eGZ8/" target="_blank" rel="noopener" onclick="toggleMenu(false)">Facebook</a>
        </div>
      </nav>
    </div>
  </header>  <main id="home" class="hero">
    <div class="container wrap">
      <div>
        <h1>Professional Crypto Trading & Education</h1>
        <p class="lead">Welcome to <strong>S A I G ACADEMY</strong> — founded by <strong>Shamsi Alhassan Idris</strong>, a dedicated cryptocurrency trader helping you learn, trade, and grow with confidence.</p>
        <div class="badges">
          <span class="badge">Spot • Futures • Risk Management</span>
          <span class="badge">Signals & Market Structure</span>
          <span class="badge">Workshops & 1:1 Mentorship</span>
        </div>
        <p><a class="cta" href="#services">Explore Programs</a></p>
        <p class="muted">Follow us on <a href="https://www.facebook.com/share/15tHE5eGZ8/" target="_blank" rel="noopener">Facebook</a> for market updates.</p>
      </div>
      <div>
        <div class="hero-card">
          <h3 style="margin:0 0 6px">Quick Highlights</h3>
          <ul class="muted" style="margin:8px 0 0 18px;line-height:1.8">
            <li>Beginner to Pro crypto curriculum.</li>
            <li>Actionable trading strategies (S/R, SMC, trend).</li>
            <li>Risk-first approach with clear journaling.</li>
            <li>Community support & coaching.</li>
          </ul>
        </div>
      </div>
    </div>
  </main>  <section id="about">
    <div class="container">
      <h2>About S A I G ACADEMY</h2>
      <p>My name is <strong>Shamsi Alhassan Idris</strong>. I am a <strong>Cryptocurrency trader</strong> and the founder of S A I G ACADEMY. Our mission is simple: teach practical trading skills, build discipline, and guide you to make informed decisions in the crypto markets.</p>
      <div class="grid cards" style="margin-top:18px">
        <article class="card">
          <h3>Our Approach</h3>
          <p class="muted">Structured learning paths, live sessions, and real market examples. We prioritize risk management and consistency over hype.</p>
        </article>
        <article class="card">
          <h3>What You’ll Learn</h3>
          <p class="muted">Market structure, setups, entries/exits, journaling, psychology, and portfolio management across spot and derivatives.</p>
        </article>
        <article class="card">
          <h3>Community</h3>
          <p class="muted">Access a supportive group, get feedback on trades, and stay accountable with weekly check-ins.</p>
        </article>
      </div>
    </div>
  </section>  <section id="services">
    <div class="container">
      <h2>Programs & Services</h2>
      <div class="grid pricing" style="margin-top:18px">
        <article class="card">
          <h3>Starter Course</h3>
          <p class="muted">Foundations of crypto, wallets, exchanges, security, and simple trading frameworks.</p>
          <p class="price">Free</p>
          <p><a class="btn" href="#contact">Get Started</a></p>
        </article>
        <article class="card" style="border:2px solid rgba(34,211,238,.45)">
          <h3>Mentorship (1:1)</h3>
          <p class="muted">Personalized roadmap, strategy building, and weekly reviews. Designed for faster growth.</p>
          <p class="price">Custom</p>
          <p><a class="btn" href="#contact">Apply Now</a></p>
        </article>
        <article class="card">
          <h3>Signals & Community</h3>
          <p class="muted">Curated high‑conviction setups, market commentary, and accountability with peers.</p>
          <p class="price">Monthly</p>
          <p><a class="btn" href="#contact">Join Waitlist</a></p>
        </article>
      </div>
    </div>
  </section>  <section id="contact">
    <div class="container">
      <h2>Contact</h2>
      <p class="muted">Have a question or want to enroll? Send a message below or reach out on Facebook.</p>
      <div class="grid" style="grid-template-columns:1.2fr .8fr;gap:20px">
        <form id="contactForm" action="https://formspree.io/f/your-id" method="POST">
          <!-- Replace the action URL above with your Formspree endpoint (free) -->
          <label>
            Full Name
            <input name="name" type="text" placeholder="Your name" required />
          </label>
          <label>
            Email
            <input name="email" type="email" placeholder="you@example.com" required />
          </label>
          <label>
            Message
            <textarea name="message" placeholder="Tell us what you need…" required></textarea>
          </label>
          <button class="btn" type="submit">Send Message</button>
          <p id="formNote" class="muted"></p>
        </form>
        <aside class="card">
          <h3>Other Channels</h3>
          <p><strong>Facebook:</strong> <a href="https://www.facebook.com/share/15tHE5eGZ8/" target="_blank" rel="noopener">S A I G ACADEMY</a></p>
          <p class="muted">Want WhatsApp or email on the site? Add them here later — it’s easy.</p>
        </aside>
      </div>
    </div>
  </section>  <footer>
    <div class="container" style="display:flex;justify-content:space-between;align-items:center;gap:12px;flex-wrap:wrap">
      <small>© <span id="year"></span> S A I G ACADEMY • All rights reserved.</small>
      <small class="muted">Built with ❤️ for learners and traders.</small>
    </div>
  </footer>  <script>
    // Mobile menu toggle
    const btn = document.getElementById('menuBtn');
    const mobile = document.getElementById('mobileNav');
    function toggleMenu(force){
      const open = typeof force === 'boolean' ? force : mobile.style.display !== 'flex';
      mobile.style.display = open ? 'flex' : 'none';
      btn.setAttribute('aria-expanded', String(open));
    }
    btn?.addEventListener('click', ()=> toggleMenu());

    // Year
    document.getElementById('year').textContent = new Date().getFullYear();

    // Lightweight client-side validation UX
    const form = document.getElementById('contactForm');
    const note = document.getElementById('formNote');
    form?.addEventListener('submit', function(evt){
      // If Formspree endpoint not set, prevent submission and show help
      if(form.action.includes('your-id')){
        evt.preventDefault();
        note.textContent = 'Tip: Connect the form in 1 minute — replace the form action with your Formspree link.';
        note.style.color = '#22d3ee';
      }
    });
  </script></body>
</html>
