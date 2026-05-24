<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>CH Store — Boutique Universelle</title>
<link href="https://fonts.googleapis.com/css2?family=Clash+Display:wght@400;500;600;700&family=Cabinet+Grotesk:wght@300;400;500;700;800&display=swap" rel="stylesheet">
<style>
*,*::before,*::after{box-sizing:border-box;margin:0;padding:0}
:root{
  --bg:#f7f5f0;--black:#111;--white:#fff;
  --accent:#e8401c;--accent2:#f5a623;--accent3:#2563eb;
  --gray:#888;--light:#ece9e2;--card:#fff;
  --shadow:0 4px 24px rgba(0,0,0,.08);
  --radius:16px;
}
html{scroll-behavior:smooth}
body{background:var(--bg);color:var(--black);font-family:'Cabinet Grotesk',sans-serif;font-weight:400;overflow-x:hidden}

/* SCROLLBAR */
::-webkit-scrollbar{width:6px}
::-webkit-scrollbar-track{background:var(--light)}
::-webkit-scrollbar-thumb{background:var(--accent);border-radius:3px}

/* ══ NAV ══ */
nav{position:fixed;top:0;left:0;right:0;z-index:200;background:rgba(247,245,240,.95);backdrop-filter:blur(20px);border-bottom:1px solid rgba(0,0,0,.07);padding:0 2.5rem;height:64px;display:flex;align-items:center;justify-content:space-between;animation:fadeDown .5s ease both}
.logo{font-family:'Clash Display',sans-serif;font-weight:700;font-size:1.5rem;letter-spacing:-1px;cursor:pointer}
.logo span{color:var(--accent)}
.nav-center{display:flex;gap:0;background:var(--light);border-radius:100px;padding:4px}
.nav-btn{border:none;background:transparent;padding:.45rem 1.2rem;border-radius:100px;cursor:pointer;font-family:'Cabinet Grotesk',sans-serif;font-size:.85rem;font-weight:500;color:var(--gray);transition:all .2s}
.nav-btn.active,.nav-btn:hover{background:var(--white);color:var(--black);box-shadow:0 2px 8px rgba(0,0,0,.1)}
.nav-right{display:flex;align-items:center;gap:.8rem}
.icon-btn{border:none;background:var(--light);width:40px;height:40px;border-radius:50%;cursor:pointer;font-size:1rem;transition:all .2s;position:relative}
.icon-btn:hover{background:var(--accent);color:var(--white)}
.badge{position:absolute;top:-4px;right:-4px;background:var(--accent);color:#fff;border-radius:50%;width:18px;height:18px;font-size:.65rem;font-weight:700;display:flex;align-items:center;justify-content:center}
.btn-login{border:1.5px solid var(--black);background:transparent;padding:.45rem 1.2rem;border-radius:100px;cursor:pointer;font-family:'Cabinet Grotesk',sans-serif;font-size:.85rem;font-weight:500;transition:all .2s}
.btn-login:hover{background:var(--black);color:var(--white)}

/* ══ PAGES ══ */
.page{display:none;min-height:100vh;padding-top:64px}
.page.active{display:block}

/* ══ HERO ══ */
.hero{background:var(--black);color:var(--white);padding:5rem 2.5rem 4rem;display:grid;grid-template-columns:1fr 1fr;gap:4rem;align-items:center;position:relative;overflow:hidden;min-height:90vh}
.hero-orb{position:absolute;width:600px;height:600px;background:radial-gradient(circle,rgba(232,64,28,.25),transparent 70%);top:-100px;right:-100px;pointer-events:none}
.hero-orb2{position:absolute;width:400px;height:400px;background:radial-gradient(circle,rgba(245,166,35,.15),transparent 70%);bottom:-50px;left:200px;pointer-events:none}
.hero-left{position:relative;z-index:1}
.hero-pill{display:inline-flex;align-items:center;gap:.5rem;background:rgba(255,255,255,.08);border:1px solid rgba(255,255,255,.12);border-radius:100px;padding:.35rem .9rem .35rem .5rem;font-size:.78rem;margin-bottom:1.5rem;animation:fadeUp .6s .1s both}
.pill-dot{width:8px;height:8px;background:var(--accent2);border-radius:50%;animation:pulse 1.5s infinite}
.hero h1{font-family:'Clash Display',sans-serif;font-weight:700;font-size:clamp(2.5rem,5vw,4.5rem);line-height:.95;letter-spacing:-2px;animation:fadeUp .6s .2s both}
.hero h1 em{color:var(--accent);font-style:normal}
.hero-sub{margin-top:1.2rem;color:rgba(255,255,255,.6);font-size:1rem;line-height:1.7;animation:fadeUp .6s .3s both}
.hero-actions{margin-top:2rem;display:flex;gap:1rem;animation:fadeUp .6s .4s both}
.btn-hero{background:var(--accent);color:#fff;border:none;padding:.85rem 2rem;border-radius:100px;cursor:pointer;font-family:'Cabinet Grotesk',sans-serif;font-size:.95rem;font-weight:700;transition:all .2s;box-shadow:0 0 30px rgba(232,64,28,.4)}
.btn-hero:hover{transform:translateY(-2px);box-shadow:0 0 40px rgba(232,64,28,.6)}
.btn-hero2{background:rgba(255,255,255,.08);border:1px solid rgba(255,255,255,.15);color:#fff;padding:.85rem 2rem;border-radius:100px;cursor:pointer;font-family:'Cabinet Grotesk',sans-serif;font-size:.95rem;font-weight:500;transition:all .2s}
.btn-hero2:hover{background:rgba(255,255,255,.15)}
.hero-right{display:grid;grid-template-columns:1fr 1fr;gap:1rem;position:relative;z-index:1;animation:fadeUp .7s .3s both}
.hero-card{background:rgba(255,255,255,.06);border:1px solid rgba(255,255,255,.1);border-radius:var(--radius);padding:1.5rem;transition:all .3s}
.hero-card:hover{background:rgba(255,255,255,.1);transform:translateY(-3px)}
.hero-card:nth-child(2){margin-top:1.5rem}
.hero-card:nth-child(4){margin-top:-1.5rem}
.hc-icon{font-size:2rem;margin-bottom:.8rem}
.hc-name{font-family:'Clash Display',sans-serif;font-size:1rem;font-weight:600;margin-bottom:.3rem}
.hc-price{color:var(--accent2);font-weight:700;font-size:1.1rem}
.hc-old{color:rgba(255,255,255,.35);text-decoration:line-through;font-size:.82rem;margin-left:.4rem}
.hero-stats{position:absolute;bottom:0;left:0;right:0;background:rgba(255,255,255,.04);border-top:1px solid rgba(255,255,255,.07);display:flex;padding:1.5rem 2.5rem;gap:3rem}
.hs-item{text-align:center}
.hs-num{font-family:'Clash Display',sans-serif;font-size:1.8rem;font-weight:700}
.hs-num span{color:var(--accent)}
.hs-lbl{font-size:.78rem;color:rgba(255,255,255,.4);margin-top:.2rem}

/* ══ SECTION ══ */
.section{padding:4rem 2.5rem}
.s-head{display:flex;align-items:flex-end;justify-content:space-between;margin-bottom:2rem}
.s-tag{font-size:.72rem;letter-spacing:.1em;text-transform:uppercase;color:var(--accent);font-weight:700;margin-bottom:.4rem}
.s-title{font-family:'Clash Display',sans-serif;font-size:clamp(1.6rem,3vw,2.4rem);font-weight:700;letter-spacing:-1px}
.s-link{font-size:.85rem;color:var(--accent);text-decoration:none;font-weight:600;border-bottom:1px solid var(--accent);padding-bottom:2px;cursor:pointer}

/* ══ CATEGORY CHIPS ══ */
.cat-chips{display:flex;gap:.6rem;flex-wrap:wrap;margin-bottom:2rem}
.chip{border:1.5px solid var(--light);background:var(--white);padding:.45rem 1.1rem;border-radius:100px;cursor:pointer;font-size:.85rem;font-weight:500;transition:all .2s;display:flex;align-items:center;gap:.4rem}
.chip:hover,.chip.active{border-color:var(--accent);background:var(--accent);color:#fff}

/* ══ PRODUCTS GRID ══ */
.products-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(220px,1fr));gap:1.2rem}
.prod-card{background:var(--card);border-radius:var(--radius);overflow:hidden;box-shadow:var(--shadow);transition:all .25s;cursor:pointer;border:1.5px solid transparent}
.prod-card:hover{transform:translateY(-5px);border-color:rgba(232,64,28,.2);box-shadow:0 12px 40px rgba(0,0,0,.12)}
.prod-img{aspect-ratio:1;background:linear-gradient(135deg,#f0ece4,#e8e2d8);display:flex;align-items:center;justify-content:center;font-size:4rem;position:relative}
.prod-badge{position:absolute;top:.7rem;left:.7rem;font-size:.68rem;font-weight:700;padding:.2rem .65rem;border-radius:100px;letter-spacing:.04em}
.badge-new{background:#111;color:#fff}
.badge-sale{background:var(--accent);color:#fff}
.badge-hot{background:var(--accent2);color:#000}
.prod-fav{position:absolute;top:.7rem;right:.7rem;width:32px;height:32px;background:var(--white);border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:.9rem;cursor:pointer;transition:all .2s;box-shadow:0 2px 8px rgba(0,0,0,.1)}
.prod-fav:hover{background:var(--accent);color:var(--white)}
.prod-body{padding:1rem}
.prod-cat{font-size:.72rem;color:var(--gray);text-transform:uppercase;letter-spacing:.06em;margin-bottom:.3rem}
.prod-name{font-family:'Clash Display',sans-serif;font-weight:600;font-size:.95rem;margin-bottom:.3rem;line-height:1.3}
.prod-desc{font-size:.78rem;color:var(--gray);margin-bottom:.8rem;line-height:1.5}
.prod-stars{color:var(--accent2);font-size:.75rem;margin-bottom:.8rem}
.prod-stars span{color:var(--gray);margin-left:.3rem}
.prod-footer{display:flex;align-items:center;justify-content:space-between}
.prod-price{font-family:'Clash Display',sans-serif;font-weight:700;font-size:1.05rem}
.prod-price-old{font-size:.78rem;color:var(--gray);text-decoration:line-through;margin-left:.3rem}
.btn-add{background:var(--black);color:var(--white);border:none;padding:.45rem 1rem;border-radius:100px;cursor:pointer;font-size:.78rem;font-weight:700;font-family:'Cabinet Grotesk',sans-serif;transition:all .2s}
.btn-add:hover{background:var(--accent)}
.btn-add.in-cart{background:#16a34a;color:#fff}

/* ══ CART PANEL ══ */
.overlay{position:fixed;inset:0;background:rgba(0,0,0,.5);z-index:300;opacity:0;pointer-events:none;transition:opacity .3s;backdrop-filter:blur(4px)}
.overlay.show{opacity:1;pointer-events:all}
.panel{position:fixed;top:0;right:0;bottom:0;width:420px;max-width:95vw;background:var(--white);z-index:301;display:flex;flex-direction:column;transform:translateX(100%);transition:transform .35s cubic-bezier(.22,.68,0,1.2);box-shadow:-8px 0 40px rgba(0,0,0,.15)}
.panel.open{transform:translateX(0)}
.panel-head{padding:1.5rem;border-bottom:1px solid var(--light);display:flex;align-items:center;justify-content:space-between}
.panel-title{font-family:'Clash Display',sans-serif;font-size:1.3rem;font-weight:700}
.panel-close{border:none;background:var(--light);width:36px;height:36px;border-radius:50%;cursor:pointer;font-size:1rem}
.panel-body{flex:1;overflow-y:auto;padding:1.5rem}
.cart-empty{text-align:center;padding:3rem 0;color:var(--gray)}
.cart-empty-icon{font-size:3rem;margin-bottom:1rem}
.cart-item{display:flex;gap:1rem;padding:1rem 0;border-bottom:1px solid var(--light);align-items:center}
.ci-img{width:60px;height:60px;border-radius:10px;background:var(--light);display:flex;align-items:center;justify-content:center;font-size:1.8rem;flex-shrink:0}
.ci-info{flex:1}
.ci-name{font-weight:600;font-size:.9rem;margin-bottom:.2rem}
.ci-price{color:var(--accent);font-weight:700;font-size:.9rem}
.ci-qty{display:flex;align-items:center;gap:.5rem;margin-top:.4rem}
.qty-btn{width:26px;height:26px;border-radius:50%;border:1.5px solid var(--light);background:transparent;cursor:pointer;font-size:.9rem;display:flex;align-items:center;justify-content:center;transition:all .2s}
.qty-btn:hover{background:var(--black);color:var(--white);border-color:var(--black)}
.qty-val{font-weight:700;font-size:.9rem;min-width:20px;text-align:center}
.ci-del{border:none;background:transparent;cursor:pointer;color:var(--gray);font-size:1rem;transition:color .2s}
.ci-del:hover{color:var(--accent)}
.panel-foot{padding:1.5rem;border-top:1px solid var(--light)}
.cart-summary{margin-bottom:1rem}
.cs-row{display:flex;justify-content:space-between;font-size:.88rem;color:var(--gray);margin-bottom:.4rem}
.cs-total{display:flex;justify-content:space-between;font-family:'Clash Display',sans-serif;font-weight:700;font-size:1.1rem;padding-top:.6rem;border-top:1px solid var(--light);margin-top:.6rem}
.btn-checkout{width:100%;background:var(--accent);color:#fff;border:none;padding:1rem;border-radius:var(--radius);cursor:pointer;font-family:'Clash Display',sans-serif;font-size:1rem;font-weight:700;transition:all .2s;margin-bottom:.6rem}
.btn-checkout:hover{background:#c73310;transform:translateY(-1px)}
.btn-continue{width:100%;background:var(--light);color:var(--black);border:none;padding:.8rem;border-radius:var(--radius);cursor:pointer;font-family:'Cabinet Grotesk',sans-serif;font-size:.88rem;font-weight:500;transition:all .2s}
.btn-continue:hover{background:#e0dbd0}

/* ══ CHECKOUT PAGE ══ */
.checkout-grid{display:grid;grid-template-columns:1.2fr 1fr;gap:2rem;max-width:1000px;margin:0 auto;padding:2rem 2.5rem}
.checkout-form{background:var(--white);border-radius:var(--radius);padding:2rem;box-shadow:var(--shadow)}
.form-title{font-family:'Clash Display',sans-serif;font-size:1.3rem;font-weight:700;margin-bottom:1.5rem;display:flex;align-items:center;gap:.6rem}
.form-step{width:28px;height:28px;background:var(--accent);color:#fff;border-radius:50%;font-size:.8rem;font-weight:700;display:flex;align-items:center;justify-content:center}
.form-grid{display:grid;grid-template-columns:1fr 1fr;gap:.9rem;margin-bottom:1rem}
.form-group{display:flex;flex-direction:column;gap:.4rem}
.form-group.full{grid-column:1/-1}
label{font-size:.8rem;font-weight:600;color:var(--gray);text-transform:uppercase;letter-spacing:.05em}
input,select,textarea{border:1.5px solid var(--light);background:var(--bg);border-radius:10px;padding:.7rem 1rem;font-family:'Cabinet Grotesk',sans-serif;font-size:.9rem;transition:border-color .2s;width:100%}
input:focus,select:focus,textarea:focus{outline:none;border-color:var(--accent)}
textarea{resize:vertical;min-height:80px}
.delivery-options{display:grid;grid-template-columns:1fr 1fr;gap:.8rem;margin-bottom:1rem}
.del-opt{border:1.5px solid var(--light);border-radius:var(--radius);padding:1rem;cursor:pointer;transition:all .2s}
.del-opt:hover,.del-opt.selected{border-color:var(--accent);background:#fff5f3}
.del-opt-icon{font-size:1.5rem;margin-bottom:.4rem}
.del-opt-name{font-weight:700;font-size:.88rem;margin-bottom:.2rem}
.del-opt-info{font-size:.75rem;color:var(--gray)}
.del-opt-price{font-weight:700;color:var(--accent);font-size:.88rem;margin-top:.3rem}
.payment-methods{display:flex;gap:.8rem;margin-bottom:1rem;flex-wrap:wrap}
.pay-method{border:1.5px solid var(--light);border-radius:10px;padding:.7rem 1.2rem;cursor:pointer;transition:all .2s;font-size:.85rem;font-weight:600;display:flex;align-items:center;gap:.4rem}
.pay-method:hover,.pay-method.selected{border-color:var(--accent);background:#fff5f3}
.btn-order{width:100%;background:var(--accent);color:#fff;border:none;padding:1.1rem;border-radius:var(--radius);cursor:pointer;font-family:'Clash Display',sans-serif;font-size:1.05rem;font-weight:700;transition:all .2s;margin-top:1rem;box-shadow:0 4px 20px rgba(232,64,28,.3)}
.btn-order:hover{background:#c73310;transform:translateY(-1px);box-shadow:0 8px 30px rgba(232,64,28,.4)}
.order-summary-box{background:var(--white);border-radius:var(--radius);padding:1.5rem;box-shadow:var(--shadow);position:sticky;top:80px}
.os-title{font-family:'Clash Display',sans-serif;font-weight:700;font-size:1.1rem;margin-bottom:1rem}
.os-item{display:flex;justify-content:space-between;align-items:center;padding:.6rem 0;border-bottom:1px solid var(--light);font-size:.88rem}
.os-item-name{display:flex;align-items:center;gap:.6rem}
.os-item-emoji{width:36px;height:36px;background:var(--light);border-radius:8px;display:flex;align-items:center;justify-content:center;font-size:1.2rem}
.os-row{display:flex;justify-content:space-between;font-size:.85rem;color:var(--gray);margin-top:.6rem}
.os-total{display:flex;justify-content:space-between;font-family:'Clash Display',sans-serif;font-weight:700;font-size:1.15rem;margin-top:.8rem;padding-top:.8rem;border-top:2px solid var(--black)}
.trust-badges{display:flex;gap:.8rem;flex-wrap:wrap;margin-top:1.5rem}
.trust-badge{background:var(--bg);border-radius:10px;padding:.6rem .9rem;font-size:.75rem;font-weight:600;display:flex;align-items:center;gap:.4rem;color:var(--gray)}

/* ══ SUCCESS ══ */
.success-page{text-align:center;padding:5rem 2rem;max-width:600px;margin:0 auto}
.success-icon{font-size:5rem;margin-bottom:1rem;animation:bounce .6s ease}
.success-title{font-family:'Clash Display',sans-serif;font-size:2.5rem;font-weight:700;margin-bottom:.8rem}
.success-sub{color:var(--gray);line-height:1.7;margin-bottom:2rem}
.tracking-box{background:var(--white);border-radius:var(--radius);padding:2rem;box-shadow:var(--shadow);margin-bottom:2rem}
.track-steps{display:flex;justify-content:space-between;position:relative;margin-top:1rem}
.track-steps::before{content:'';position:absolute;top:20px;left:10%;right:10%;height:3px;background:var(--light);z-index:0}
.track-steps::after{content:'';position:absolute;top:20px;left:10%;width:33%;height:3px;background:var(--accent);z-index:1}
.track-step{display:flex;flex-direction:column;align-items:center;gap:.5rem;position:relative;z-index:2}
.ts-dot{width:40px;height:40px;border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:1.1rem;background:var(--light)}
.ts-dot.done{background:var(--accent);color:#fff}
.ts-dot.active{background:var(--accent2);color:#000}
.ts-lbl{font-size:.75rem;font-weight:600;color:var(--gray)}
.ts-lbl.done,.ts-lbl.active{color:var(--black)}

/* ══ REVIEWS PAGE ══ */
.reviews-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(300px,1fr));gap:1.2rem}
.review-card{background:var(--white);border-radius:var(--radius);padding:1.5rem;box-shadow:var(--shadow)}
.rc-head{display:flex;align-items:center;gap:.8rem;margin-bottom:1rem}
.rc-avatar{width:44px;height:44px;border-radius:50%;background:linear-gradient(135deg,var(--accent),var(--accent2));display:flex;align-items:center;justify-content:center;font-weight:700;color:#fff;font-size:1rem;flex-shrink:0}
.rc-name{font-weight:700;font-size:.9rem}
.rc-date{font-size:.75rem;color:var(--gray)}
.rc-stars{color:var(--accent2);font-size:.85rem;margin-bottom:.7rem}
.rc-product{font-size:.78rem;color:var(--accent);font-weight:600;margin-bottom:.6rem}
.rc-text{font-size:.87rem;color:#444;line-height:1.7}
.rc-verified{display:inline-flex;align-items:center;gap:.3rem;font-size:.72rem;color:#16a34a;font-weight:600;margin-top:.7rem;background:#f0fdf4;padding:.2rem .6rem;border-radius:100px}
.write-review-box{background:var(--white);border-radius:var(--radius);padding:2rem;box-shadow:var(--shadow);margin-bottom:2rem}
.star-input{display:flex;gap:.3rem;margin:1rem 0}
.star-btn{font-size:1.8rem;background:none;border:none;cursor:pointer;transition:transform .2s}
.star-btn:hover,.star-btn.lit{transform:scale(1.2)}
.stats-summary{background:var(--white);border-radius:var(--radius);padding:2rem;box-shadow:var(--shadow);margin-bottom:2rem;display:grid;grid-template-columns:auto 1fr;gap:2rem;align-items:center}
.big-rating{text-align:center}
.big-num{font-family:'Clash Display',sans-serif;font-size:4rem;font-weight:700;line-height:1;color:var(--accent)}
.big-stars{color:var(--accent2);font-size:1.2rem;margin:.3rem 0}
.big-count{font-size:.8rem;color:var(--gray)}
.rating-bars{flex:1}
.rb-row{display:flex;align-items:center;gap:.8rem;margin-bottom:.5rem;font-size:.82rem}
.rb-label{width:20px;text-align:right;color:var(--gray)}
.rb-bar{flex:1;height:8px;background:var(--light);border-radius:100px;overflow:hidden}
.rb-fill{height:100%;background:var(--accent2);border-radius:100px}
.rb-count{width:24px;color:var(--gray)}

/* ══ CHATBOT ══ */
.chat-fab{position:fixed;bottom:2rem;right:2rem;z-index:400;width:60px;height:60px;background:var(--accent);border-radius:50%;border:none;cursor:pointer;box-shadow:0 4px 20px rgba(232,64,28,.4);font-size:1.5rem;transition:all .3s;display:flex;align-items:center;justify-content:center}
.chat-fab:hover{transform:scale(1.1);box-shadow:0 8px 30px rgba(232,64,28,.5)}
.chat-window{position:fixed;bottom:6rem;right:2rem;z-index:400;width:380px;max-width:calc(100vw - 2rem);background:var(--white);border-radius:20px;box-shadow:0 20px 60px rgba(0,0,0,.2);display:flex;flex-direction:column;transform:translateY(20px) scale(.95);opacity:0;pointer-events:none;transition:all .3s cubic-bezier(.34,1.56,.64,1)}
.chat-window.open{transform:translateY(0) scale(1);opacity:1;pointer-events:all}
.cw-head{background:linear-gradient(135deg,var(--accent),#f5603a);color:#fff;border-radius:20px 20px 0 0;padding:1.2rem 1.5rem;display:flex;align-items:center;gap:.8rem}
.cw-avatar{width:40px;height:40px;border-radius:50%;background:rgba(255,25# Ch-store-
Boutique en ligne 
