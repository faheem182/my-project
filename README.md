x<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Mirchi &amp; Mint — Modern Indian Kitchen</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,300;9..144,500;9..144,600;9..144,700&family=Work+Sans:wght@300;400;500;600&family=JetBrains+Mono:wght@400;500&display=swap" rel="stylesheet">
<style>
  :root{
    --bg: #1c1410;
    --panel: #241a14;
    --panel-2: #2b1f17;
    --ivory: #fbf4e6;
    --muted: #c9b8a4;
    --muted-dim: #8f7c68;
    --gold: #e8a93a;
    --chili: #b23a2e;
    --veg: #4c7a3d;
    --veg-dim: #6a9a5a;
    --nonveg: #8b3a2b;
    --nonveg-dim: #b0543f;
    --line: rgba(251,244,230,0.12);
    --radius: 2px;
  }

  * { box-sizing: border-box; }
  html { scroll-behavior: smooth; }

  body{
    margin:0;
    background: var(--bg);
    color: var(--ivory);
    font-family: 'Work Sans', sans-serif;
    font-weight: 400;
    line-height: 1.6;
  }

  ::selection{ background: var(--gold); color: var(--bg); }

  a { color: inherit; }

  .wrap{
    max-width: 1120px;
    margin: 0 auto;
    padding: 0 32px;
  }

  /* ---------- NAV ---------- */
  header.site{
    position: sticky;
    top: 0;
    z-index: 50;
    background: rgba(28,20,16,0.92);
    backdrop-filter: blur(6px);
    border-bottom: 1px solid var(--line);
  }
  .nav-row{
    display:flex;
    align-items:center;
    justify-content: space-between;
    padding: 18px 0;
  }
  .brand{
    font-family:'Fraunces', serif;
    font-weight: 600;
    font-size: 22px;
    letter-spacing: 0.02em;
    text-decoration:none;
    display:flex;
    align-items:baseline;
    gap: 8px;
  }
  .brand .amp{ color: var(--gold); font-style: italic; font-weight: 500; }
  nav.links{
    display:flex;
    gap: 32px;
    font-family:'JetBrains Mono', monospace;
    font-size: 12px;
    letter-spacing: 0.08em;
    text-transform: uppercase;
  }
  nav.links a{
    text-decoration:none;
    color: var(--muted);
    border-bottom: 1px solid transparent;
    padding-bottom: 2px;
    transition: color .2s ease, border-color .2s ease;
  }
  nav.links a:hover{ color: var(--gold); border-color: var(--gold); }

  /* ---------- HERO ---------- */
  .hero{
    padding: 96px 0 72px;
    border-bottom: 1px solid var(--line);
    position: relative;
    overflow: hidden;
  }
  .hero-eyebrow{
    font-family:'JetBrains Mono', monospace;
    font-size: 12px;
    letter-spacing: 0.18em;
    text-transform: uppercase;
    color: var(--gold);
    margin: 0 0 20px;
  }
  .hero h1{
    font-family:'Fraunces', serif;
    font-weight: 600;
    font-size: clamp(44px, 7vw, 84px);
    line-height: 0.98;
    margin: 0 0 24px;
    max-width: 820px;
  }
  .hero h1 em{
    font-style: italic;
    font-weight: 500;
    color: var(--gold);
  }
  .hero p.lede{
    max-width: 520px;
    color: var(--muted);
    font-size: 17px;
    margin: 0 0 40px;
  }
  .hero-cta{
    display:flex;
    gap: 16px;
    flex-wrap: wrap;
    align-items:center;
  }
  .btn{
    display:inline-block;
    padding: 14px 28px;
    font-family:'JetBrains Mono', monospace;
    font-size: 12px;
    letter-spacing: 0.08em;
    text-transform: uppercase;
    text-decoration:none;
    border-radius: var(--radius);
    transition: transform .15s ease, background .2s ease;
  }
  .btn-solid{ background: var(--gold); color: var(--bg); }
  .btn-solid:hover{ transform: translateY(-2px); }
  .btn-outline{ border: 1px solid var(--line); color: var(--muted); }
  .btn-outline:hover{ border-color: var(--gold); color: var(--gold); }

  /* the key/legend for veg/non-veg symbols */
  .legend{
    display:flex;
    gap: 28px;
    margin-top: 56px;
    padding-top: 28px;
    border-top: 1px solid var(--line);
    flex-wrap: wrap;
  }
  .legend-item{
    display:flex;
    align-items:center;
    gap: 10px;
    font-family:'JetBrains Mono', monospace;
    font-size: 12px;
    letter-spacing: 0.05em;
    color: var(--muted);
  }

  /* ---------- BADGE (FSSAI-style veg / non-veg mark) ---------- */
  .badge{
    width: 16px;
    height: 16px;
    border: 1.5px solid currentColor;
    border-radius: 2px;
    display:inline-flex;
    align-items:center;
    justify-content:center;
    flex-shrink: 0;
  }
  .badge.veg{ color: var(--veg-dim); }
  .badge.veg::after{
    content:"";
    width: 8px; height: 8px;
    border-radius: 50%;
    background: var(--veg-dim);
  }
  .badge.nonveg{ color: var(--nonveg-dim); }
  .badge.nonveg::after{
    content:"";
    width: 0; height: 0;
    border-left: 5px solid transparent;
    border-right: 5px solid transparent;
    border-bottom: 8px solid var(--nonveg-dim);
  }

  /* ---------- MENU ---------- */
  .menu-section{ padding: 96px 0; border-bottom: 1px solid var(--line); }
  .section-head{
    display:flex;
    justify-content: space-between;
    align-items: flex-end;
    gap: 24px;
    margin-bottom: 48px;
    flex-wrap: wrap;
  }
  .section-head h2{
    font-family:'Fraunces', serif;
    font-weight: 600;
    font-size: clamp(32px, 4vw, 48px);
    margin: 0;
  }
  .section-head p{
    color: var(--muted);
    max-width: 360px;
    margin: 0;
    font-size: 14px;
  }

  .filters{
    display:flex;
    gap: 10px;
    margin-bottom: 40px;
    flex-wrap: wrap;
  }
  .filter-btn{
    font-family:'JetBrains Mono', monospace;
    font-size: 12px;
    letter-spacing: 0.06em;
    text-transform: uppercase;
    background: transparent;
    border: 1px solid var(--line);
    color: var(--muted);
    padding: 10px 18px;
    border-radius: var(--radius);
    cursor: pointer;
    display:flex;
    align-items:center;
    gap: 8px;
    transition: border-color .2s ease, color .2s ease, background .2s ease;
  }
  .filter-btn:hover{ border-color: var(--gold); color: var(--ivory); }
  .filter-btn.active{ background: var(--ivory); color: var(--bg); border-color: var(--ivory); }
  .filter-btn.active .badge{ color: currentColor; }

  .dish-grid{
    display:grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 1px;
    background: var(--line);
    border: 1px solid var(--line);
  }
  .dish{
    background: var(--panel);
    padding: 32px;
    display:flex;
    flex-direction: column;
    gap: 14px;
    transition: background .2s ease;
  }
  .dish:hover{ background: var(--panel-2); }
  .dish[hidden]{ display:none; }

  .dish-top{
    display:flex;
    justify-content: space-between;
    align-items:flex-start;
    gap: 16px;
  }
  .dish-name{
    display:flex;
    align-items:flex-start;
    gap: 10px;
    font-family:'Fraunces', serif;
    font-weight: 600;
    font-size: 21px;
    line-height: 1.25;
  }
  .dish-name .badge{ margin-top: 5px; }
  .dish-price{
    font-family:'JetBrains Mono', monospace;
    font-size: 15px;
    color: var(--gold);
    white-space: nowrap;
  }
  .dish-desc{
    color: var(--muted);
    font-size: 14px;
    max-width: 40ch;
  }
  .dish-tag{
    font-family:'JetBrains Mono', monospace;
    font-size: 10px;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    color: var(--muted-dim);
  }

  /* ---------- STORY STRIP ---------- */
  .story{
    padding: 96px 0;
    border-bottom: 1px solid var(--line);
    display:grid;
    grid-template-columns: 1fr 1fr;
    gap: 64px;
    align-items:center;
  }
  .story-mark{
    font-family:'Fraunces', serif;
    font-style: italic;
    font-size: clamp(28px, 3vw, 38px);
    line-height: 1.4;
    color: var(--ivory);
  }
  .story-mark span{ color: var(--gold); }
  .story-meta{
    font-family:'JetBrains Mono', monospace;
    font-size: 12px;
    color: var(--muted-dim);
    margin-top: 24px;
    letter-spacing: 0.05em;
  }
  .story-side p{
    color: var(--muted);
    font-size: 15px;
  }
  .story-side h3{
    font-family:'JetBrains Mono', monospace;
    font-size: 12px;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    color: var(--gold);
    margin-bottom: 16px;
  }

  /* ---------- VISIT / FOOTER ---------- */
  footer.site{
    padding: 80px 0 40px;
  }
  .visit-grid{
    display:grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 40px;
    padding-bottom: 56px;
    border-bottom: 1px solid var(--line);
  }
  .visit-col h4{
    font-family:'JetBrains Mono', monospace;
    font-size: 11px;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    color: var(--gold);
    margin: 0 0 14px;
  }
  .visit-col p, .visit-col a{
    color: var(--muted);
    font-size: 14px;
    text-decoration: none;
    margin: 0 0 6px;
  }
  .visit-col a:hover{ color: var(--ivory); }
  .foot-bottom{
    display:flex;
    justify-content: space-between;
    align-items:center;
    padding-top: 28px;
    font-family:'JetBrains Mono', monospace;
    font-size: 11px;
    color: var(--muted-dim);
    flex-wrap: wrap;
    gap: 12px;
  }

  @media (max-width: 760px){
    .wrap{ padding: 0 20px; }
    nav.links{ display:none; }
    .dish-grid{ grid-template-columns: 1fr; }
    .story{ grid-template-columns: 1fr; gap: 40px; }
    .visit-grid{ grid-template-columns: 1fr; gap: 32px; }
  }

  @media (prefers-reduced-motion: reduce){
    html{ scroll-behavior: auto; }
    .btn-solid:hover{ transform:none; }
  }
</style>
</head>
<body>

<header class="site">
  <div class="wrap nav-row">
    <a class="brand" href="#top">Mirchi <span class="amp">&amp;</span> Mint</a>
    <nav class="links">
      <a href="#menu">Menu</a>
      <a href="#story">Story</a>
      <a href="#visit">Visit</a>
    </nav>
  </div>
</header>

<section class="hero" id="top">
  <div class="wrap">
    <p class="hero-eyebrow">Modern Indian Kitchen — Hyderabad</p>
    <h1>Slow spice,<br><em>fast</em> table.</h1>
    <p class="lede">Everyday Indian cooking, built from a wood-fired tandoor and a spice grinder that never really stops. Every dish on our menu is marked so you always know what's in front of you.</p>
    <div class="hero-cta">
      <a class="btn btn-solid" href="#menu">View the menu</a>
      <a class="btn btn-outline" href="#visit">Reserve a table</a>
    </div>
    <div class="legend">
      <div class="legend-item"><span class="badge veg"></span> Vegetarian</div>
      <div class="legend-item"><span class="badge nonveg"></span> Non-Vegetarian</div>
    </div>
  </div>
</section>

<section class="menu-section" id="menu">
  <div class="wrap">
    <div class="section-head">
      <h2>The Menu</h2>
      <p>Twelve dishes, six from the garden, six from the fire. Filter by what you're eating tonight.</p>
    </div>

    <div class="filters">
      <button class="filter-btn active" data-filter="all">All Dishes</button>
      <button class="filter-btn" data-filter="veg"><span class="badge veg"></span> Vegetarian</button>
      <button class="filter-btn" data-filter="nonveg"><span class="badge nonveg"></span> Non-Vegetarian</button>
    </div>

    <div class="dish-grid" id="dishGrid">

      <article class="dish" data-type="nonveg">
        <div class="dish-top">
          <h3 class="dish-name"><span class="badge nonveg"></span> Butter Chicken</h3>
          <span class="dish-price">₹420</span>
        </div>
        <p class="dish-desc">Tandoor-charred chicken simmered in a tomato-cashew gravy, finished with cream and a spoon of ghee.</p>
        <span class="dish-tag">Serves 1 · Mild</span>
      </article>

      <article class="dish" data-type="veg">
        <div class="dish-top">
          <h3 class="dish-name"><span class="badge veg"></span> Paneer Tikka</h3>
          <span class="dish-price">₹340</span>
        </div>
        <p class="dish-desc">Chargrilled house paneer marinated in hung curd, kashmiri chilli, and mustard oil.</p>
        <span class="dish-tag">Serves 1 · Medium</span>
      </article>

      <article class="dish" data-type="nonveg">
        <div class="dish-top">
          <h3 class="dish-name"><span class="badge nonveg"></span> Hyderabadi Chicken Biryani</h3>
          <span class="dish-price">₹460</span>
        </div>
        <p class="dish-desc">Dum-cooked basmati layered with marinated chicken, fried onion, and saffron. Served with mirchi ka salan.</p>
        <span class="dish-tag">Serves 1 · Medium</span>
      </article>

      <article class="dish" data-type="veg">
        <div class="dish-top">
          <h3 class="dish-name"><span class="badge veg"></span> Dal Makhani</h3>
          <span class="dish-price">₹300</span>
        </div>
        <p class="dish-desc">Black lentils simmered overnight over slow coals with tomato, butter, and cream.</p>
        <span class="dish-tag">Serves 1 · Mild</span>
      </article>

      <article class="dish" data-type="nonveg">
        <div class="dish-top">
          <h3 class="dish-name"><span class="badge nonveg"></span> Mutton Rogan Josh</h3>
          <span class="dish-price">₹520</span>
        </div>
        <p class="dish-desc">Slow-braised goat in a Kashmiri red gravy, fennel, and ginger. Falls off the bone.</p>
        <span class="dish-tag">Serves 1 · Hot</span>
      </article>

      <article class="dish" data-type="veg">
        <div class="dish-top">
          <h3 class="dish-name"><span class="badge veg"></span> Vegetable Dum Biryani</h3>
          <span class="dish-price">₹360</span>
        </div>
        <p class="dish-desc">Seasonal vegetables and basmati sealed and cooked in dum, with fried cashew and mint.</p>
        <span class="dish-tag">Serves 1 · Medium</span>
      </article>

      <article class="dish" data-type="nonveg">
        <div class="dish-top">
          <h3 class="dish-name"><span class="badge nonveg"></span> Amritsari Fish Fry</h3>
          <span class="dish-price">₹440</span>
        </div>
        <p class="dish-desc">Basa fillets in a carom-seed and gram flour batter, fried till the crust cracks.</p>
        <span class="dish-tag">Serves 1 · Medium</span>
      </article>

      <article class="dish" data-type="veg">
        <div class="dish-top">
          <h3 class="dish-name"><span class="badge veg"></span> Palak Paneer</h3>
          <span class="dish-price">₹320</span>
        </div>
        <p class="dish-desc">Blanched spinach pureed with garlic and green chilli, folded through soft paneer cubes.</p>
        <span class="dish-tag">Serves 1 · Mild</span>
      </article>

      <article class="dish" data-type="nonveg">
        <div class="dish-top">
          <h3 class="dish-name"><span class="badge nonveg"></span> Chicken 65</h3>
          <span class="dish-price">₹360</span>
        </div>
        <p class="dish-desc">Double-fried curry-leaf chicken, dry red chilli, and a squeeze of lime. A bar-snack classic.</p>
        <span class="dish-tag">Serves 1 · Hot</span>
      </article>

      <article class="dish" data-type="veg">
        <div class="dish-top">
          <h3 class="dish-name"><span class="badge veg"></span> Malai Kofta</h3>
          <span class="dish-price">₹340</span>
        </div>
        <p class="dish-desc">Pan-fried potato and paneer dumplings in a cashew-tomato gravy, touched with saffron.</p>
        <span class="dish-tag">Serves 1 · Mild</span>
      </article>

      <article class="dish" data-type="nonveg">
        <div class="dish-top">
          <h3 class="dish-name"><span class="badge nonveg"></span> Malabar Prawn Curry</h3>
          <span class="dish-price">₹480</span>
        </div>
        <p class="dish-desc">Tiger prawns in a coconut and kokum curry, tempered with curry leaf and mustard seed.</p>
        <span class="dish-tag">Serves 1 · Medium</span>
      </article>

      <article class="dish" data-type="veg">
        <div class="dish-top">
          <h3 class="dish-name"><span class="badge veg"></span> Chole Bhature</h3>
          <span class="dish-price">₹280</span>
        </div>
        <p class="dish-desc">Spiced chickpeas simmered with black cardamom and amchur, alongside puffed fried bread.</p>
        <span class="dish-tag">Serves 1 · Medium</span>
      </article>

    </div>
  </div>
</section>

<section class="story" id="story">
  <div class="wrap" style="display:grid; grid-template-columns: 1fr 1fr; gap:64px; align-items:center;">
    <div class="story-main">
      <p class="story-mark">"We grind our spice twice a week, never more — <span>past that, it stops tasting like anything.</span>"</p>
      <p class="story-meta">— Head Chef, Mirchi &amp; Mint</p>
    </div>
    <div class="story-side">
      <h3>Our Kitchen</h3>
      <p>Mirchi &amp; Mint opened as a two-table stall before it had a roof. Today the tandoor is bigger, the menu is longer, but the rule hasn't changed: everything is cooked to order, and every plate tells you plainly whether it's veg or non-veg before you ever have to ask.</p>
    </div>
  </div>
</section>

<footer class="site" id="visit">
  <div class="wrap">
    <div class="visit-grid">
      <div class="visit-col">
        <h4>Visit</h4>
        <p>4-1-892, Abids Road</p>
        <p>Hyderabad, Telangana 500001</p>
      </div>
      <div class="visit-col">
        <h4>Hours</h4>
        <p>Tue – Sun, 12:00 – 15:30</p>
        <p>Tue – Sun, 19:00 – 23:00</p>
        <p>Closed Mondays</p>
      </div>
      <div class="visit-col">
        <h4>Contact</h4>
        <a href="tel:+914012345678">+91 40 1234 5678</a>
        <p><a href="mailto:table@mirchiandmint.in">table@mirchiandmint.in</a></p>
      </div>
    </div>
    <div class="foot-bottom">
      <span>© 2026 Mirchi &amp; Mint</span>
      <span>Built with care in Hyderabad</span>
    </div>
  </div>
</footer>

<script>
  const buttons = document.querySelectorAll('.filter-btn');
  const dishes = document.querySelectorAll('.dish');

  buttons.forEach(btn => {
    btn.addEventListener('click', () => {
      buttons.forEach(b => b.classList.remove('active'));
      btn.classList.add('active');
      const filter = btn.dataset.filter;

      dishes.forEach(dish => {
        if (filter === 'all' || dish.dataset.type === filter) {
          dish.hidden = false;
        } else {
          dish.hidden = true;
        }
      });
    });
  });
</script>

</body>
</html>
