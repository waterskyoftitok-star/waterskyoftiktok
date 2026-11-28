<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Lustro Slideshow</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@300;400;500;600;700&family=DM+Sans:wght@300;400;500;600;700&family=JetBrains+Mono:wght@400;500;700&display=swap" rel="stylesheet">
<style>
:root{
--ee:cubic-bezier(0.19,1,0.22,1);
  --eq:cubic-bezier(0.77,0,0.175,1);
  --es:cubic-bezier(0.34,1.56,0.64,1);
  --bg:#090508;
  --bg-2:#12080e;
  --ink:#ffffff;
  --ink-2:rgba(255,245,247,.75);
  --ink-3:rgba(255,245,247,.5);
  --ink-4:rgba(255,245,247,.28);
  --line:rgba(244,114,182,.14);
  --line-2:rgba(244,114,182,.07);
  --glass-bg:linear-gradient(135deg,rgba(157,23,77,.12),rgba(18,8,14,.4));
  --glass-border:rgba(244,114,182,.18);
  --glass-blur:blur(40px);
  --indigo:#9d174d; 
  --indigo-soft:#fda4af;
  --pink:#be123c;
  --pink-soft:#f472b6;
  --cyan:#fb923c;
  --green:#4ade80;
  --amber:#fbbf24;
  --grad-a:linear-gradient(135deg,#fff1f2 0%,#fda4af 45%,#be123c 85%,#4c0519 100%);
  --grad-b:linear-gradient(135deg,#be123c 0%,#881337 60%,#1f060e 100%);
  --grad-c:linear-gradient(90deg,#9d174d,#fda4af);
  --font-sans:'Space Grotesk',sans-serif;
  --font-body:'DM Sans',sans-serif;
  --font-mono:'JetBrains Mono',monospace;
  --r-sm:10px;
  --r-md:16px;
  --r-lg:22px;
  --r-xl:28px;
}
*{margin:0;padding:0;box-sizing:border-box}
html,body{height:100%;width:100%;background:var(--bg);color:var(--ink);font-family:var(--font-sans);-webkit-font-smoothing:antialiased;overflow:hidden}

/* Ambient background */
.deck::before{
  content:'';
  position:fixed;
  inset:0;
  background:
    radial-gradient(circle at 20% 25%,rgba(190,18,60,.26) 0%,transparent 52%),
    radial-gradient(circle at 80% 75%,rgba(136,19,55,.22) 0%,transparent 55%),
    radial-gradient(circle at 50% 90%,rgba(251,146,60,.10) 0%,transparent 50%);
  z-index:0;
  animation:ambient 14s ease-in-out infinite alternate;
  pointer-events:none;
}

.deck::after{content:'';position:fixed;inset:0;background-image:linear-gradient(rgba(255,255,255,.025) 1px,transparent 1px),linear-gradient(90deg,rgba(255,255,255,.025) 1px,transparent 1px);background-size:64px 64px;mask-image:radial-gradient(ellipse at center,black 25%,transparent 80%);-webkit-mask-image:radial-gradient(ellipse at center,black 25%,transparent 80%);z-index:0;pointer-events:none}

.deck{position:fixed;inset:0;overflow:hidden}

/* === SLIDES: scrollable on mobile when content overflows === */
.slide{position:absolute;inset:0;opacity:0;visibility:hidden;transition:opacity .9s var(--eq),visibility .9s;z-index:1;overflow-y:auto;overflow-x:hidden;-webkit-overflow-scrolling:touch}
.slide.active{opacity:1;visibility:visible;transition-delay:.4s}
.slide.exiting{transition-delay:0s}
/* Fill viewport on desktop, allow grow on mobile */
.slide-inner{min-height:100%;padding:90px 6vmin 80px;display:flex;flex-direction:column;position:relative}

/* Persistent chrome */
.brand{position:fixed;top:28px;left:32px;z-index:100;display:flex;align-items:center;gap:11px;font-family:var(--font-sans);font-weight:600;font-size:16px;letter-spacing:-.01em}
.brand .logo{width:28px;height:28px;border-radius:8px;background:var(--grad-b);position:relative;flex-shrink:0}
.brand .logo::after{content:'';position:absolute;inset:5px;background:var(--bg);border-radius:4px}
.brand .slash{color:var(--indigo-soft)}

.nav{position:fixed;top:24px;right:24px;display:flex;gap:6px;align-items:center;z-index:100;font-family:var(--font-mono)}
.nav button{background:rgba(255,255,255,.1);backdrop-filter:blur(20px);-webkit-backdrop-filter:blur(20px);border:1px solid rgba(255,255,255,.22);color:var(--ink);cursor:pointer;width:34px;height:34px;display:grid;place-items:center;border-radius:50%;font-family:inherit;font-size:13px;transition:all .25s}
.nav button:hover{background:rgba(255,255,255,.22);transform:scale(1.06)}
.counter{font-size:11px;letter-spacing:.18em;padding:0 14px;color:var(--ink);min-width:62px;text-align:center;background:rgba(255,255,255,.08);border:1px solid var(--glass-border);height:34px;display:flex;align-items:center;justify-content:center;border-radius:100px;backdrop-filter:blur(20px);-webkit-backdrop-filter:blur(20px)}

.section-tag{position:fixed;bottom:28px;left:32px;z-index:100;font-family:var(--font-mono);font-size:10px;letter-spacing:.25em;text-transform:uppercase;color:var(--ink-3);display:flex;gap:10px;align-items:center;pointer-events:none}
.section-tag .pip{width:5px;height:5px;border-radius:50%;background:var(--indigo-soft);box-shadow:0 0 10px var(--indigo);animation:pip 2s infinite}
@keyframes pip{0%,100%{opacity:1}50%{opacity:.3}}

/* Custom scrollbar — WebKit / Blink */
.menu-panel::-webkit-scrollbar{width:10px;height:10px}
.menu-panel::-webkit-scrollbar-track{background:transparent;margin:18px 0;border-radius:100px}
.menu-panel::-webkit-scrollbar-thumb{background:linear-gradient(180deg,rgba(165,180,252,.4),rgba(236,72,153,.35));border-radius:100px;border:2px solid transparent;background-clip:padding-box;transition:background .25s}
.menu-panel::-webkit-scrollbar-thumb:hover{background:linear-gradient(180deg,rgba(165,180,252,.7),rgba(236,72,153,.6));background-clip:padding-box;border:2px solid transparent}
.menu-panel::-webkit-scrollbar-corner{background:transparent}
/* Slide-level scrollbar (mobile / short screens) */
.slide{scrollbar-width:thin;scrollbar-color:rgba(165,180,252,.25) transparent}
.slide::-webkit-scrollbar{width:8px;height:8px}
.slide::-webkit-scrollbar-track{background:transparent}
.slide::-webkit-scrollbar-thumb{background:linear-gradient(180deg,rgba(165,180,252,.3),rgba(236,72,153,.25));border-radius:100px;border:2px solid transparent;background-clip:padding-box}
.slide::-webkit-scrollbar-thumb:hover{background:linear-gradient(180deg,rgba(165,180,252,.55),rgba(236,72,153,.5));background-clip:padding-box;border:2px solid transparent}
/* Comparison-table horizontal scrollbar */
.cmp-table-wrap{scrollbar-width:thin;scrollbar-color:rgba(165,180,252,.3) transparent}
.cmp-table-wrap::-webkit-scrollbar{height:8px}
.cmp-table-wrap::-webkit-scrollbar-track{background:transparent}
.cmp-table-wrap::-webkit-scrollbar-thumb{background:linear-gradient(90deg,rgba(165,180,252,.4),rgba(236,72,153,.3));border-radius:100px}
.cmp-table-wrap::-webkit-scrollbar-thumb:hover{background:linear-gradient(90deg,rgba(165,180,252,.65),rgba(236,72,153,.5))}
.menu-panel.open{opacity:1;visibility:visible;transform:translate(-50%,-50%) scale(1)}
.menu-header{padding:24px 28px 20px;border-bottom:1px solid var(--line-2);display:flex;justify-content:space-between;align-items:center}
.menu-header h3{font-family:var(--font-sans);font-weight:500;font-size:17px;letter-spacing:-.01em}
.menu-header .menu-meta{font-family:var(--font-mono);font-size:10px;letter-spacing:.2em;text-transform:uppercase;color:var(--ink-3)}
.menu-list{padding:12px 12px 20px;display:flex;flex-direction:column;gap:2px}
.menu-item{display:flex;align-items:center;gap:18px;padding:14px 18px;border-radius:14px;cursor:pointer;transition:all .25s var(--ee);border:1px solid transparent}
.menu-item:hover{background:rgba(255,255,255,.05);border-color:var(--line)}
.menu-item.current{background:linear-gradient(90deg,rgba(99,102,241,.18),rgba(236,72,153,.08));border-color:rgba(99,102,241,.3)}
.menu-item .mi-num{font-family:var(--font-mono);font-size:11px;color:var(--ink-3);letter-spacing:.15em;width:28px;flex-shrink:0}
.menu-item.current .mi-num{color:var(--indigo-soft)}
.menu-item .mi-label{font-family:var(--font-sans);font-weight:500;font-size:15px;letter-spacing:-.01em;flex:1}
.menu-item .mi-sub{font-family:var(--font-body);font-size:12px;color:var(--ink-3);margin-top:2px}
.menu-item .mi-arr{color:var(--ink-4);font-size:14px;transition:all .25s}
.menu-item:hover .mi-arr{color:var(--ink);transform:translateX(3px)}
.menu-item.current .mi-arr{color:var(--indigo-soft)}
.menu-footer{padding:14px 28px 22px;border-top:1px solid var(--line-2);display:flex;justify-content:space-between;align-items:center;font-family:var(--font-mono);font-size:10px;letter-spacing:.18em;text-transform:uppercase;color:var(--ink-3)}
.menu-footer kbd{background:rgba(255,255,255,.06);border:1px solid var(--line);border-radius:5px;padding:3px 8px;font-family:var(--font-mono);font-size:9.5px;color:var(--ink-2);margin:0 4px}

/* ====== SHARED UTILITIES ====== */
.reveal{opacity:0;transform:translateY(30px);transition:opacity 1s var(--ee),transform 1s var(--ee)}
.slide.active .reveal{opacity:1;transform:translateY(0)}
.slide.active .reveal:nth-of-type(1){transition-delay:.5s}
.slide.active .reveal:nth-of-type(2){transition-delay:.65s}
.slide.active .reveal:nth-of-type(3){transition-delay:.8s}
.slide.active .reveal:nth-of-type(4){transition-delay:.95s}
.slide.active .reveal:nth-of-type(5){transition-delay:1.1s}
.slide.active .reveal:nth-of-type(6){transition-delay:1.25s}
.slide.active .reveal:nth-of-type(7){transition-delay:1.4s}
.slide.active .reveal:nth-of-type(8){transition-delay:1.55s}

.mw{display:inline-block;overflow:hidden;vertical-align:bottom}
.mw>span{display:inline-block;transform:translateY(110%);transition:transform 1.2s var(--ee)}
.slide.active .mw>span{transform:translateY(0)}

.eyebrow{display:inline-flex;align-items:center;gap:9px;background:rgba(99,102,241,.12);border:1px solid rgba(99,102,241,.3);padding:7px 16px;border-radius:100px;font-family:var(--font-body);font-size:12px;color:var(--indigo-soft);width:fit-content;letter-spacing:.02em}
.eyebrow .dt{width:6px;height:6px;border-radius:50%;background:var(--indigo);box-shadow:0 0 10px var(--indigo);animation:pip 2s infinite}

.h-display{font-family:var(--font-sans);font-weight:500;line-height:1.02;letter-spacing:-.035em}
.h-display .grd{background:var(--grad-a);-webkit-background-clip:text;background-clip:text;color:transparent}

.body-lg{font-family:var(--font-body);font-size:clamp(15px,1.4vw,18px);line-height:1.6;color:var(--ink-2);font-weight:400}
.body-md{font-family:var(--font-body);font-size:14px;line-height:1.6;color:var(--ink-2)}
.body-sm{font-family:var(--font-body);font-size:12px;line-height:1.5;color:var(--ink-3)}

.btn-primary{background:#fff;color:var(--bg);padding:13px 24px;border-radius:100px;font-family:var(--font-body);font-size:14px;font-weight:600;display:inline-flex;align-items:center;gap:10px;cursor:pointer;transition:all .3s;border:none;text-decoration:none}
.btn-primary:hover{background:linear-gradient(135deg,var(--indigo-soft),#fff);transform:translateY(-2px);box-shadow:0 10px 30px rgba(165,180,252,.25)}
.btn-secondary{background:rgba(255,255,255,.06);backdrop-filter:blur(20px);-webkit-backdrop-filter:blur(20px);color:var(--ink);padding:13px 24px;border-radius:100px;font-family:var(--font-body);font-size:14px;font-weight:500;display:inline-flex;align-items:center;gap:10px;cursor:pointer;transition:all .3s;border:1px solid var(--glass-border);text-decoration:none}
.btn-secondary:hover{background:rgba(255,255,255,.12)}

.glass-card{background:var(--glass-bg);backdrop-filter:var(--glass-blur);-webkit-backdrop-filter:var(--glass-blur);border:1px solid var(--glass-border);border-radius:var(--r-lg);position:relative;overflow:hidden}

/* ====== SLIDE 1 — COVER ====== */
.s-cover{align-items:center;justify-content:center;text-align:center;padding:90px 6vmin 80px}
.s-cover-inner{max-width:1100px;width:100%;display:flex;flex-direction:column;align-items:center;gap:32px;position:relative;margin:auto 0}
.s-cover-glow{position:absolute;top:50%;left:50%;transform:translate(-50%,-50%);width:120%;height:140%;background:radial-gradient(ellipse,rgba(99,102,241,.25),transparent 60%);filter:blur(60px);z-index:-1;animation:coverPulse 6s ease-in-out infinite alternate}
@keyframes coverPulse{to{opacity:.7;transform:translate(-50%,-50%) scale(1.1)}}
.s-cover h1{font-size:clamp(54px,8vw,140px)}
.s-cover h1 .line{display:block;overflow:hidden}
.s-cover h1 .line>span{display:inline-block;transform:translateY(110%);transition:transform 1.4s var(--ee)}
.slide.active .s-cover h1 .line>span{transform:translateY(0)}
.slide.active .s-cover h1 .line:nth-child(1)>span{transition-delay:.5s}
.slide.active .s-cover h1 .line:nth-child(2)>span{transition-delay:.7s}
.s-cover-meta{display:flex;gap:32px;align-items:center;flex-wrap:wrap;justify-content:center;margin-top:8px;font-family:var(--font-mono);font-size:12px;letter-spacing:.2em;text-transform:uppercase;color:var(--ink-3)}
.s-cover-meta .sep{width:24px;height:1px;background:var(--ink-4)}
.s-cover-cta{display:flex;gap:14px;margin-top:16px;flex-wrap:wrap;justify-content:center}
.s-cover-version{position:absolute;bottom:-32px;left:50%;transform:translateX(-50%);font-family:var(--font-mono);font-size:10px;color:var(--ink-4);letter-spacing:.3em;text-transform:uppercase;white-space:nowrap}

/* ====== SLIDE 2 — PROBLEM ====== */
.s-problem{justify-content:center}
.s-problem-grid{display:grid;grid-template-columns:1fr 1fr;gap:6vmin;align-items:center;flex:1}
.s-problem-left{padding-left:2vmin;display:flex;flex-direction:column;gap:24px}
.s-problem h2{font-size:clamp(40px,5.5vw,80px)}
.s-problem h2 em{font-style:normal;background:linear-gradient(135deg,var(--pink-soft),var(--pink));-webkit-background-clip:text;background-clip:text;color:transparent}
.s-problem-right{display:flex;flex-direction:column;gap:14px}
.problem-card{padding:22px 24px;display:flex;gap:18px;align-items:flex-start;transition:all .4s var(--ee)}
.problem-card:hover{border-color:rgba(255,255,255,.2);transform:translateX(6px)}
.problem-card .pc-num{font-family:var(--font-mono);font-size:11px;color:var(--indigo-soft);letter-spacing:.15em;flex-shrink:0;margin-top:5px;width:24px}
.problem-card .pc-body h3{font-family:var(--font-sans);font-weight:500;font-size:18px;margin-bottom:6px;letter-spacing:-.01em}
.problem-card .pc-body p{font-family:var(--font-body);font-size:13px;line-height:1.55;color:var(--ink-3)}
.problem-card .pc-icon{font-size:22px;color:var(--ink-4);margin-left:auto;align-self:center}

/* ====== TEMPLATEMO CREDIT (bottom-right, mirrors section-tag) ====== */
.tm-credit{position:fixed;bottom:28px;right:32px;z-index:100;font-family:var(--font-mono);font-size:10px;letter-spacing:.25em;text-transform:uppercase;color:var(--ink-3);text-decoration:none;display:flex;gap:8px;align-items:center;transition:color .25s}
.tm-credit:hover{color:var(--ink)}
.tm-credit .tm-dot{width:5px;height:5px;border-radius:50%;background:var(--pink-soft);box-shadow:0 0 10px var(--pink);animation:pip 2s infinite}
.tm-credit .tm-label{opacity:.7}
.tm-credit:hover .tm-label{opacity:1}

/* In-flow footer — only renders on mobile, sits at bottom of each slide content */
.slide-footer{display:none}
@media (max-width:640px){
  /* Hide fixed chrome that would be sticky */
  .section-tag,.tm-credit{display:none}
  /* Show in-flow footer at bottom of slide content */
  .slide-footer{display:flex;justify-content:space-between;align-items:center;gap:14px;padding:24px 0 0;margin-top:auto;border-top:1px solid var(--line-2);font-family:var(--font-mono);font-size:9px;letter-spacing:.2em;text-transform:uppercase;color:var(--ink-3);flex-wrap:wrap}
  .slide-footer .sf-section{display:flex;align-items:center;gap:8px}
  .slide-footer .sf-section .pip{width:5px;height:5px;border-radius:50%;background:var(--indigo-soft);box-shadow:0 0 10px var(--indigo);animation:pip 2s infinite}
  .slide-footer .sf-credit{display:flex;align-items:center;gap:7px;color:var(--ink-3);text-decoration:none}
  .slide-footer .sf-credit .pip{width:5px;height:5px;border-radius:50%;background:var(--pink-soft);box-shadow:0 0 10px var(--pink)}
}

/* ====== RESPONSIVE: tablet & mobile ====== */
@media (max-width:1024px){
  .s-problem-grid,.s-product-grid{grid-template-columns:1fr;gap:32px}
  .feature-grid,.metric-grid,.more-grid{grid-template-columns:repeat(2,1fr)}
  .timeline{grid-template-columns:repeat(2,1fr)}
  .timeline::before{display:none}
  .s-cta-launch-info{grid-template-columns:1fr;gap:18px;text-align:center}
  .launch-item{align-items:center;text-align:center}
  .tm-credit{right:18px;bottom:18px}
}
@media (max-width:640px){
  html,body{overflow:hidden}
  .slide-inner,.s-cover,.s-cta{padding:72px 18px 24px}
  .s-cover-inner{gap:24px}
  .s-cover-version{position:static;transform:none;margin-top:24px;display:block}
  .brand{top:18px;left:18px;font-size:14px}
  .brand .logo{width:24px;height:24px}
  .nav{top:16px;right:16px;gap:5px}
  .nav button{width:32px;height:32px;font-size:12px}
  .counter{padding:0 10px;font-size:10px;height:32px;min-width:54px}
  .feature-grid,.metric-grid,.more-grid{grid-template-columns:1fr}
  .timeline{grid-template-columns:1fr;padding-top:10px}
  .tl-item{padding:24px 16px 16px}
  .tl-item::before{top:18px;left:0;transform:none}
  .s-features-head,.s-metrics-head,.s-roadmap-head,.s-compare-head{margin-top:40px}
  .s-cover h1{font-size:44px}
  .s-cta h2{font-size:42px}
  .menu-panel{width:94vw;max-height:88vh}
  .menu-header{padding:18px 20px 14px}
  .menu-list{padding:10px}
  .menu-item{padding:12px 14px;gap:14px}
  .menu-item .mi-num{width:24px;font-size:10px}
  .menu-item .mi-label{font-size:14px}
  .menu-item .mi-sub{font-size:11px}
  .menu-footer{padding:12px 20px 16px;font-size:9px}
}
@media (max-height:500px) and (orientation:landscape){
  .slide-inner,.s-cover,.s-cta{padding:60px 28px 40px}
  .nav{top:12px;right:12px}
  .brand{top:12px;left:14px}
  .section-tag{bottom:12px;left:14px}
  .tm-credit{bottom:12px;right:14px}
}
.wish-gold-card {
  position: relative;
  padding: 28px 32px;
  border-radius: var(--r-lg);
  background: linear-gradient(135deg, rgba(251, 191, 36, 0.16) 0%, rgba(217, 119, 6, 0.08) 50%, rgba(251, 191, 36, 0.14) 100%);
  border: 1px solid rgba(251, 191, 36, 0.45);
  box-shadow: 0 12px 40px rgba(251, 191, 36, 0.12), inset 0 0 24px rgba(251, 191, 36, 0.08);
  overflow: hidden;
}
.wish-gold-card::after {
  content: '';
  position: absolute;
  top: 0;
  left: -120%;
  width: 70%;
  height: 100%;
  background: linear-gradient(
    110deg,
    transparent 0%,
    rgba(255, 251, 235, 0.05) 35%,
    rgba(253, 224, 71, 0.42) 50%,
    rgba(255, 251, 235, 0.05) 65%,
    transparent 100%
  );
  transform: skewX(-20deg);
  animation: goldShine 5s infinite ease-in-out;
  pointer-events: none;
}
@keyframes goldShine {
  0% { left: -120%; }
  65%, 100% { left: 160%; }
}
.wish-gold-card p {
  font-family: var(--font-body);
  font-size: 16px;
  line-height: 1.75;
  color: #fef3c7;
  position: relative;
  z-index: 1;
}
.pull-photo-zone {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: flex-start;
  min-height: 400px;
  position: relative;
  user-select: none;
}
.photo-cord {
  width: 2px;
  height: 44px;
  background: linear-gradient(180deg, rgba(251, 191, 36, 0.2), #fbbf24);
  transform-origin: top center;
  transition: height 0.1s ease-out;
}
.draggable-photo-card {
  width: min(320px, 85%);
  padding: 14px 14px 22px;
  background: rgba(255, 255, 255, 0.08);
  backdrop-filter: blur(24px);
  -webkit-backdrop-filter: blur(24px);
  border: 1px solid rgba(251, 191, 36, 0.35);
  border-radius: var(--r-md);
  box-shadow: 0 20px 50px rgba(0, 0, 0, 0.45);
  cursor: grab;
  touch-action: none;
  transform-origin: top center;
  transition: transform 0.45s cubic-bezier(0.34, 1.56, 0.64, 1);
}
.draggable-photo-card:active {
  cursor: grabbing;
  transition: none;
}
.draggable-photo-card img {
  width: 100%;
  aspect-ratio: 4 / 5;
  object-fit: cover;
  border-radius: var(--r-sm);
  display: block;
  pointer-events: none;
}
.photo-hint {
  margin-top: 12px;
  text-align: center;
  font-family: var(--font-mono);
  font-size: 11px;
  letter-spacing: 0.15em;
  text-transform: uppercase;
  color: #fde68a;
}
.confetti-piece {
  position: fixed;
  top: -12px;
  width: 9px;
  height: 16px;
  border-radius: 2px;
  z-index: 9999;
  pointer-events: none;
  animation: confettiFall linear forwards;
}
@keyframes confettiFall {
  0% {
    transform: translateY(0) rotate(0deg) scale(1);
    opacity: 1;
  }
  100% {
    transform: translateY(105vh) rotate(720deg) scale(0.8);
    opacity: 0;
  }
}
</style>
</head>
<!--
  Lustro Slideshow
  https://templatemo.com/tm-624-lustro-slideshow
-->
<body>

<audio id="bg-music" src="music.wav" ></audio>
<div class="brand">
  <span class="logo"></span> Watersky
</div>

<div class="section-tag"><span class="pip"></span><span id="sectionName">Cover</span></div>

<a class="tm-credit" href="https://templatemo.com" target="_blank" rel="nofollow noopener" aria-label="Designed by TemplateMo">
  <span class="tm-dot"></span><span class="tm-label">Design: TemplateMo</span>
</a>

<div class="deck" id="deck">


  <!-- ============ 1. COVER ============ -->
  <section class="slide active" id="screen-cover" data-section="Cover" data-sub="The launch headline">
    <div class="slide-inner s-cover">
      <div class="s-cover-inner">
        <div class="s-cover-glow"></div>
        <div class="eyebrow reveal"></span>28/11/2026</div>
        <h1 class="h-display">
          <span class="line"><span><span class="grd">Happy Birthday</span>
          <span class="line"></span>Phạm Công Vinh</span> 
        </h1>
        <p class="body-lg reveal" style="max-width:680px">Hôm nay là ngày 28/11 đúng không nhỉ. Đây là ngày mà bé Dinh của chúng ta chào đời, và cũng là ngày mà bé Dinh chính thức bước qua tuổi trưởng thành</p>
        <div class="s-cover-cta reveal">
          <button id="music" type="button" class="btn-primary">Nhấn để nghe nhạc sinh nhật</button>
          <button id="wish" type="button" class="btn-primary" data-goto="2">Hiển thị lời chúc</button>
        </div>
      </div>
    </div>
  </section>

  <!-- ============ 2. Loi chuc ============ -->
  <section class="slide" id="screen-wish" data-section="Lời chúc">
    <div class="slide-inner s-problem">
      <div class="s-problem-grid">
        <div class="s-problem-left">
          <div class="eyebrow reveal"><span class="dt"></span>Happy Birthday</div>
          <h2 class="h-display reveal">Chúc mừng <span class="grd">tuổi trưởng thành</span> rạng rỡ.</h2>
          
          <div class="wish-gold-card reveal">
            <p>
              Chúc Vinh sau này sẽ có thật nhiều kỉ niệm bên những người bạn mới ở đại học, cũng như sau này là cuộc sống, sẽ luôn vui vẻ và thuận lợi trong mọi thứ mà ông làm. 
            </p>
          </div>

          <div style="margin-top: 8px;" class="reveal">
            <button type="button" class="btn-secondary" id="back">&larr; Quay lại</button>
          </div>
        </div>
        <div class="s-problem-right">
          <div class="pull-photo-zone reveal">
            <div class="photo-cord" id="photoCord"></div>
            <div class="draggable-photo-card" id="dragPhoto">
              <img src="anh.jpg" alt="xinloiem">
              <div class="photo-hint" id="photoHint">&darr; Kéo ảnh xuống để mở bất ngờ</div>
            </div>
          </div>
        </div>

      </div>
    </div>
  </section>

</div>

<script>
(function(){
  const screenCover = document.getElementById('screen-cover');
  const screenWish = document.getElementById('screen-wish');
  const sectionEl = document.getElementById('sectionName');
  const btnMusic = document.getElementById('music');
  const btnWish = document.getElementById('wish');
  const btnBack = document.getElementById('back');
  const audio = document.getElementById('bg-music');
  let isPlaying = false;

  function switchScreen(fromScreen, toScreen) {
    fromScreen.classList.add('exiting');
    fromScreen.classList.remove('active');
    setTimeout(function() {
      toScreen.classList.add('active');
      toScreen.scrollTop = 0;
      fromScreen.classList.remove('exiting');
      if (sectionEl) sectionEl.textContent = toScreen.dataset.section;
    }, 350);
  }
  btnWish.addEventListener('click', function() {
    switchScreen(screenCover, screenWish);
  });
  if (btnBack) {
    btnBack.addEventListener('click', function() {
      switchScreen(screenWish, screenCover);
    });
  }
  btnMusic.addEventListener('click', function() {
    if (!isPlaying) {
      audio.play();
      btnMusic.textContent = "Tạm dừng nhạc";
      isPlaying = true;
    } else {
      audio.pause();
      btnMusic.textContent = "Tiếp tục nghe nhạc";
      isPlaying = false;
    }
  });
  function launchConfetti(amount = 65) {
    const colors = ['#fbbf24', '#fde047', '#f43f5e', '#fb7185', '#ffffff', '#38bdf8'];
    for (let i = 0; i < amount; i++) {
      const piece = document.createElement('div');
      piece.className = 'confetti-piece';
      piece.style.left = Math.random() * 100 + 'vw';
      piece.style.backgroundColor = colors[Math.floor(Math.random() * colors.length)];
      piece.style.animationDuration = (Math.random() * 2 + 2.2) + 's';
      piece.style.animationDelay = (Math.random() * 0.4) + 's';
      document.body.appendChild(piece);
      setTimeout(() => piece.remove(), 4600);
    }
  }
  audio.addEventListener('ended', function() {
    btnMusic.textContent = "Nghe lại nhạc sinh nhật";
    isPlaying = false;
  });
  const wishBtn = document.getElementById('wish');
  const boomBtn = document.getElementById('boomBtn');
  if (wishBtn) wishBtn.addEventListener('click', () => setTimeout(() => launchConfetti(75), 400));
  if (boomBtn) boomBtn.addEventListener('click', () => launchConfetti(75));
  const dragPhoto = document.getElementById('dragPhoto');
  const photoCord = document.getElementById('photoCord');
  const photoHint = document.getElementById('photoHint');
  if (dragPhoto && photoCord) {
    let isDragging = false;
    let startY = 0;
    let currentPull = 0;
    let triggeredBoom = false;
    const MAX_PULL = 140;
    const BASE_CORD = 44;
    dragPhoto.addEventListener('pointerdown', (e) => {
      isDragging = true;
      startY = e.clientY;
      triggeredBoom = false;
      dragPhoto.setPointerCapture(e.pointerId);
    });
    dragPhoto.addEventListener('pointermove', (e) => {
      if (!isDragging) return;
      const deltaY = e.clientY - startY;
      currentPull = Math.max(0, Math.min(deltaY, MAX_PULL));
      photoCord.style.height = (BASE_CORD + currentPull) + 'px';
      dragPhoto.style.transform = `translateY(${currentPull}px) rotate(${currentPull * 0.03}deg)`;
      if (currentPull >= 100 && !triggeredBoom) {
        triggeredBoom = true;
        launchConfetti(80);
        if (photoHint) photoHint.textContent = '🎉 Chúc mừng sinh nhật! 🎉';
      }
    });
    function releasePhoto() {
      if (!isDragging) return;
      isDragging = false;
      photoCord.style.transition = 'height 0.45s cubic-bezier(0.34, 1.56, 0.64, 1)';
      photoCord.style.height = BASE_CORD + 'px';
      dragPhoto.style.transform = 'translateY(0px) rotate(0deg)';
      setTimeout(() => { photoCord.style.transition = 'none'; }, 450);
    }
    dragPhoto.addEventListener('pointerup', releasePhoto);
    dragPhoto.addEventListener('pointercancel', releasePhoto);
  }
  })();
</script>

</body>
</html>
