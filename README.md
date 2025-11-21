# Pricehub.pk
Pricehub.pk- mobile prices website 
<!DOCTYPE html><html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>PriceHub.pk – Mobile Prices in Pakistan</title>
  <style>
    body { font-family: Arial, sans-serif; margin: 0; background: #f5f5f5; }
    header { background: #0d6efd; color: #fff; padding: 20px; text-align: center; font-size: 28px; }
    .search-box { padding: 20px; text-align: center; }
    input { width: 80%; padding: 12px; font-size: 18px; border-radius: 8px; border: 1px solid #ccc; }
    .mobile-list { display: grid; grid-template-columns: repeat(auto-fit, minmax(230px, 1fr)); gap: 20px; padding: 20px; }
    .card { background: #fff; padding: 15px; border-radius: 12px; box-shadow: 0 2px 6px rgba(0,0,0,0.1); text-align: center; }
    .card img { width: 120px; height: 160px; object-fit: contain; }
    .price { font-size: 20px; color: #0d6efd; margin-top: 10px; font-weight: bold; }
  </style>
</head>
<body>
  <header>PriceHub.pk – Latest Mobile Prices</header>  <div class="search-box">
    <input type="text" placeholder="Search mobile..." />
  </div>  <div class="mobile-list">
    <div class="card">
      <img src="mobile1.jpg" alt="Mobile 1" />
      <h3>Samsung Galaxy S23</h3>
      <p class="price">PKR 189,999</p>
    </div>
    <div class="card">
      <img src="mobile2.jpg" alt="Mobile 2" />
      <h3>iPhone 14 Pro Max</h3>
      <p class="price">PKR 345,000</p>
    </div>
    <div class="card">
      <img src="mobile3.jpg" alt="Mobile 3" />
      <h3>Infinix Hot 40</h3>
      <p class="price">PKR 34,999</p>
    </div>
  </div></body>
</html><!--
PriceHub.pk - AdSense-ready Single-file Website Template
Usage:
1) Open this file (index.html) in a browser to preview locally.
2) Replace the AD_SENSE_PLACEHOLDER comment with your Google AdSense script and ad units after your AdSense account is approved.
3) Customize posts, logo, colors, and SEO meta.
4) To publish: upload this file (and any images) to your web host (Netlify, Vercel, shared host) or use a simple static hosting service.Files: This single-file template contains an SPA (hash-based routing) with Home, Blog, Post, About, Contact.

Note about AdSense: do NOT place AdSense code on sites with scraped or auto-generated content. Use original articles and follow AdSense policies. -->

<!doctype html>

<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>PriceHub.pk — Mobile Prices & Reviews</title>
  <meta name="description" content="PriceHub.pk — latest mobile prices, comparisons, and reviews in Pakistan. Updated price lists, specs, and buying advice." />
  <link rel="icon" href="data:image/svg+xml,<svg xmlns=%22http://www.w3.org/2000/svg%22 viewBox=%220 0 100 100%22><text y=%22.9em%22 font-size=%2290%22>📱</text></svg>">
  <meta name="theme-color" content="#0f172a" />  <!-- Open Graph -->  <meta property="og:title" content="PriceHub.pk — Mobile Prices & Reviews" />
  <meta property="og:description" content="Latest mobile prices and reviews in Pakistan. Compare phones and find the best deals." />
  <meta property="og:type" content="website" />  <!-- Styles (responsive, modern) -->  <style>
    :root{--bg:#0f172a;--card:#ffffff;--muted:#64748b;--accent:#06b6d4}
    *{box-sizing:border-box}
    body{margin:0;font-family:Inter,system-ui,-apple-system,Segoe UI,Roboto,Helvetica,Arial,'Noto Sans',sans-serif;background:#f8fafc;color:#0f172a;line-height:1.45}
    a{color:inherit;text-decoration:none}
    header{background:linear-gradient(90deg,#0ea5a5,#0369a1);color:#fff;padding:18px 20px;position:sticky;top:0;z-index:50}
    .container{max-width:1100px;margin:0 auto;padding:20px}
    .brand{display:flex;gap:12px;align-items:center}
    .brand h1{font-size:22px;margin:0}
    nav{display:flex;gap:12px;align-items:center;margin-left:auto}
    nav a{color:rgba(255,255,255,0.95);padding:8px 10px;border-radius:8px}
    nav a.active{background:rgba(255,255,255,0.08)}

    .grid{display:grid;grid-template-columns:1fr 320px;gap:24px}
    main{min-height:60vh}
    .card{background:#fff;border-radius:12px;padding:16px;box-shadow:0 6px 18px rgba(15,23,42,0.06)}
    .post{display:flex;gap:14px}
    .post img{width:120px;height:90px;object-fit:cover;border-radius:8px}
    .post h3{margin:0;font-size:16px}
    .meta{color:var(--muted);font-size:13px}

    .sidebar .search{margin-bottom:16px}
    input[type="search"]{width:100%;padding:10px;border-radius:8px;border:1px solid #e2e8f0}
    .tag{display:inline-block;background:#eef2ff;color:#3730a3;padding:6px 8px;border-radius:999px;font-size:12px;margin:4px}

    footer{padding:24px 0;text-align:center;color:var(--muted);font-size:14px}

    /* Article page */
    .article-title{font-size:26px;margin:0 0 8px}
    .article-img{width:100%;height:320px;object-fit:cover;border-radius:10px}
    .content p{margin:12px 0}

    /* Responsive */
    @media (max-width:900px){
      .grid{grid-template-columns:1fr}
      nav{display:none}
      header{padding:12px}
    }

    /* small helpers */
    .btn{display:inline-block;padding:8px 12px;border-radius:8px;background:var(--accent);color:#fff}
    .muted{color:var(--muted)}
    .center{display:flex;justify-content:center;align-items:center}
  </style></head>
<body>
  <header>
    <div class="container" style="display:flex;align-items:center">
      <div class="brand" onclick="navigateTo('#/')" style="cursor:pointer">
        <div style="font-size:26px">📱</div>
        <div>
          <h1>PriceHub.pk</h1>
          <div style="font-size:12px;color:rgba(255,255,255,0.9);margin-top:2px">Latest mobile prices & reviews — Pakistan</div>
        </div>
      </div>
      <nav id="main-nav">
        <a href="#/" data-link>Home</a>
        <a href="#/blog" data-link>Blog</a>
        <a href="#/about" data-link>About</a>
        <a href="#/contact" data-link>Contact</a>
      </nav>
    </div>
  </header>  <div class="container">
    <div id="app" class="grid">
      <main id="view">
        <!-- content injected by JS -->
      </main><aside class="sidebar">
    <div class="card search">
      <input id="search-input" type="search" placeholder="Search phones, brands, prices..." />
    </div>

    <div class="card" style="margin-top:12px">
      <h3 style="margin-top:0">Popular Phones</h3>
      <div id="popular-list"></div>
    </div>

    <div class="card" style="margin-top:12px">
      <h3 style="margin-top:0">Categories</h3>
      <div style="margin-top:8px">
        <span class="tag">Android</span>
        <span class="tag">iPhone</span>
        <span class="tag">Budget</span>
        <span class="tag">Gaming</span>
      </div>
    </div>

    <!-- Placeholder for AdSense ad unit (replace with your ad code) -->
    <div class="card center" style="margin-top:12px;height:90px">
      <!-- AD_SENSE_SIDEBAR_UNIT -->
      <div class="muted">Ad unit (sidebar) — replace with AdSense code</div>
    </div>
  </aside>
</div>

  </div>  <footer>
    <div class="container">
      <div>© <span id="year"></span> PriceHub.pk — All rights reserved • Built for AdSense</div>
    </div>
  </footer>  <!-- Minimal client-side router + content -->  <script>
    // Basic sample posts — replace with your own articles and images
    const POSTS = [
      {id: 'poco-x6', title: 'Poco X6 Pro — Price & Specs in Pakistan', date: '2025-11-15', excerpt: 'Poco X6 Pro price, specs and best places to buy in Pakistan.', image:'https://images.pexels.com/photos/607812/pexels-photo-607812.jpeg?auto=compress&cs=tinysrgb&w=800', content: '<p>The Poco X6 Pro offers a powerful chipset and attractive price...</p><h3>Price</h3><p>PKR 79,999 (expected)</p>'},
      {id: 'samsung-galaxy-s25', title: 'Samsung Galaxy S25: Expected Price in Pakistan', date: '2025-10-05', excerpt: 'Everything we know about Galaxy S25 prices and variants.', image:'https://images.pexels.com/photos/404280/pexels-photo-404280.jpeg?auto=compress&cs=tinysrgb&w=800', content: '<p>Samsung continues to push camera innovations...</p><h3>Variants</h3><p>Base model: 256GB</p>'},
      {id: 'iphone-17', title: 'iPhone 17 Rumours & Price Expectations', date: '2025-09-20', excerpt: 'Rumours about iPhone 17 pricing and launch in Pakistan.', image:'https://images.pexels.com/photos/267394/pexels-photo-267394.jpeg?auto=compress&cs=tinysrgb&w=800', content: '<p>Apple might change its naming strategy...</p><h3>Launch</h3><p>Expected Q4 2025</p>'}
    ];

    function el(html){ const div=document.createElement('div'); div.innerHTML=html.trim(); return div.firstChild; }

    function renderHome(){
      const html = `
        <div class="card">
          <h2 style="margin:0">Latest Mobile Prices</h2>
          <p class="muted">Updated price lists and quick reviews from PriceHub.pk</p>
          <div style="margin-top:16px">
            ${POSTS.map(p => `
              <article class="post" style="margin-bottom:14px">
                <img src="${p.image}" alt="${escapeHTML(p.title)}">
                <div>
                  <h3><a href="#/post/${p.id}">${escapeHTML(p.title)}</a></h3>
                  <div class="meta">${p.date} • ${p.excerpt}</div>
                </div>
              </article>
            `).join('')}
          </div>
        </div>

        <div style="height:16px"></div>

        <div class="card">
          <h3 style="margin-top:0">Price Comparison Tool</h3>
          <p class="muted">Quick compare two phones' prices</p>
          <div style="display:flex;gap:8px;margin-top:8px;flex-wrap:wrap">
            <select id="cmp-a"></select>
            <select id="cmp-b"></select>
            <button class="btn" onclick="compare()">Compare</button>
          </div>
          <div id="cmp-result" style="margin-top:12px" class="muted"></div>
        </div>
      `;
      return html;
    }

    function renderBlog(){
      return `
      <div class="card">
        <h2 style="margin:0">All Articles</h2>
        <div style="margin-top:12px">
          ${POSTS.map(p => `
            <article style="margin-bottom:14px">
              <h3 style="margin:0"><a href="#/post/${p.id}">${escapeHTML(p.title)}</a></h3>
              <div class="meta">${p.date}</div>
              <p class="muted">${escapeHTML(p.excerpt)}</p>
            </article>
          `).join('')}
        </div>
      </div>
      `;
    }

    function renderPost(id){
      const post = POSTS.find(x=>x.id===id);
      if(!post) return `<div class="card"><h2>Article not found</h2><p class="muted">We could not find this article.</p></div>`;
      return `
        <div class="card">
          <h1 class="article-title">${escapeHTML(post.title)}</h1>
          <div class="meta">${post.date} • PriceHub.pk</div>
          <img class="article-img" src="${post.image}" alt="${escapeHTML(post.title)}">
          <div class="content">${post.content}</div>

          <hr style="margin:18px 0">

          <!-- In-article AdSense placeholder (replace with your ad unit code) -->
          <div class="center muted" style="padding:12px 0">Ad unit (article) — replace with AdSense code</div>

        </div>
      `;
    }

    function renderAbout(){
      return `
        <div class="card">
          <h2 style="margin-top:0">About PriceHub.pk</h2>
          <p class="muted">PriceHub.pk focuses on mobile phone prices, quick reviews, and buying advice for Pakistan. Our goal is to provide accurate price information to help you choose the best phone.</p>
        </div>
      `;
    }

    function renderContact(){
      return `
        <div class="card">
          <h2 style="margin-top:0">Contact</h2>
          <p class="muted">For collaborations, advertising or tips, email: <strong>contact@pricehub.pk</strong></p>
          <form onsubmit="contactSubmit(event)">
            <div style="margin-top:8px"><input required placeholder="Your name" id="cname" style="width:100%;padding:10px;border-radius:8px;border:1px solid #e6eef5"></div>
            <div style="margin-top:8px"><input required placeholder="Your email" id="cemail" style="width:100%;padding:10px;border-radius:8px;border:1px solid #e6eef5"></div>
            <div style="margin-top:8px"><textarea required placeholder="Message" id="cmsg" style="width:100%;padding:10px;border-radius:8px;border:1px solid #e6eef5;min-height:100px"></textarea></div><div style="margin-top:8px"><button class="btn">Send Message</button></div>
      </form>
    </div>
  `;
}

// Router
function router(){
  const hash = location.hash || '#/';
  // highlight nav
  document.querySelectorAll('[data-link]').forEach(a=>{
    a.classList.remove('active');
    if(a.getAttribute('href')===hash.split('?')[0]) a.classList.add('active');
  });

  const view = document.getElementById('view');
  if(hash.startsWith('#/post/')){
    const id = hash.replace('#/post/','');
    view.innerHTML = renderPost(id);
  } else if(hash.startsWith('#/blog')){
    view.innerHTML = renderBlog();
  } else if(hash.startsWith('#/about')){
    view.innerHTML = renderAbout();
  } else if(hash.startsWith('#/contact')){
    view.innerHTML = renderContact();
  } else {
    view.innerHTML = renderHome();
  }

  // post-render hooks
  populatePopular();
  setupCompare();
}

window.addEventListener('hashchange',router);
window.addEventListener('load',()=>{ document.getElementById('year').innerText = new Date().getFullYear(); router(); });

// small utilities
function escapeHTML(s){ return String(s).replaceAll('&','&amp;').replaceAll('<','&lt;').replaceAll('>','&gt;'); }

function populatePopular(){
  const el=document.getElementById('popular-list'); if(!el) return;
  el.innerHTML = POSTS.slice(0,5).map(p=>`<div style="margin-bottom:10px"><a href="#/post/${p.id}"><strong>${p.title}</strong></a><div class="muted">${p.date}</div></div>`).join('');
}

// Compare tool (demo) — in real site use real price data
function setupCompare(){
  const a=document.getElementById('cmp-a'); const b=document.getElementById('cmp-b');
  if(!a||!b) return;
  a.innerHTML = POSTS.map(p=>`<option value="${p.id}">${p.title}</option>`).join('');
  b.innerHTML = POSTS.map(p=>`<option value="${p.id}">${p.title}</option>`).join('');
}

function compare(){
  const a=document.getElementById('cmp-a').value; const b=document.getElementById('cmp-b').value; const r=document.getElementById('cmp-result');
  if(a===b){ r.innerText='Please select two different phones.'; return; }
  const pa=POSTS.find(x=>x.id===a); const pb=POSTS.find(x=>x.id===b);
  r.innerHTML = `<strong>${pa.title}</strong> vs <strong>${pb.title}</strong><br>Check specs and prices in each article.`;
}

// Search
document.getElementById('search-input').addEventListener('input', (e)=>{
  const q = e.target.value.trim().toLowerCase();
  if(!q){ if(location.hash.startsWith('#/post/')){} else router(); return; }
  const results = POSTS.filter(p=> (p.title+p.excerpt).toLowerCase().includes(q));
  const html = `<div class=\"card\"><h2>Search results for \"${q}\"</h2>${results.map(r=>`<article style=\"margin-bottom:12px\"><h3><a href=\"#/post/${r.id}\">${r.title}</a></h3><div class=\"muted\">${r.date}</div><p class=\"muted\">${r.excerpt}</p></article>`).join('')}</div>`;
  document.getElementById('view').innerHTML = html;
});

// Contact form demo (does not send email — replace with your API)
function contactSubmit(e){ e.preventDefault(); alert('Thank you! Your message was received (demo). Replace contactSubmit with a backend to receive messages.'); location.hash='#/'; }

function navigateTo(h){ location.hash=h; }

// Simple SEO-friendly JSON-LD (example)
const ld = {
  "@context":"https://schema.org",
  "@type":"WebSite",
  "name":"PriceHub.pk",
  "url":"https://pricehub.pk"
};
const s = document.createElement('script'); s.type='application/ld+json'; s.textContent = JSON.stringify(ld); document.head.appendChild(s);

  </script>  <!--
    AD SENSE NOTES:
    1) Before adding AdSense, ensure your site has original quality content and complies with AdSense policies.
    2) To add AdSense: paste your global site tag (gtag) into the <head> and add ad unit code where the AD_SENSE_SIDEBAR_UNIT and the in-article placeholders are.
    Example (replace with your real publisher id):

    <script async src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js?client=ca-pub-XXXXXXXXXXXXXXXX"
            crossorigin="anonymous"></script>

    And an ad unit (example):
    <ins class="adsbygoogle"
         style="display:block"
         data-ad-client="ca-pub-XXXXXXXXXXXXXXXX"
         data-ad-slot="1234567890"
         data-ad-format="auto"
         data-full-width-responsive="true"></ins>
    <script>(adsbygoogle = window.adsbygoogle || []).push({});</script>

  --></body>
</html>
