<!doctype html>
<html lang="fr">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>OBSIDIA — Création de sites web professionnels</title>
<meta name="description" content="Création de sites web professionnels, adaptés téléphone, tablette et ordinateur." />
<meta name="theme-color" content="#08080a" />
<link rel="icon" type="image/svg+xml" href="favicon.svg" />
<link rel="preconnect" href="https://fonts.googleapis.com" />
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
<link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@300;400;500;600;700&family=Syne:wght@600;700;800&family=JetBrains+Mono:wght@400;500&display=swap" rel="stylesheet" />
<style>
/* ====== VOS COORDONNÉES : modifiez aussi les liens tel:, wa.me et mailto: plus bas ====== */
:root {
    --bg: #08080a; --bg2: #0f0f13; --surface: #14141a;
    --line: rgba(255,255,255,.1); --line2: rgba(255,255,255,.18);
    --text: #f4f4f5; --muted: #a1a1aa; --soft: #d4d4d8;
    --accent: #c8ff2e; --wa: #25D366;
    --ease: cubic-bezier(.16,1,.3,1);
    --display: "Syne", sans-serif; --mono: "JetBrains Mono", monospace;
}
* { box-sizing: border-box; margin: 0; padding: 0; }
html.lenis, html.lenis body { height: auto; }
.lenis.lenis-smooth { scroll-behavior: auto !important; }
body { background: var(--bg); color: var(--text); font-family: "Plus Jakarta Sans", sans-serif; -webkit-font-smoothing: antialiased; overflow-x: clip; }
a { color: inherit; text-decoration: none; }
button { font: inherit; cursor: pointer; background: none; border: 0; color: inherit; }
img { display: block; max-width: 100%; }
::selection { background: var(--accent); color: var(--bg); }
.wrap { max-width: 1280px; margin: 0 auto; padding: 0 20px; }
@media (min-width: 768px) { .wrap { padding: 0 32px; } }
.display { font-family: var(--display); font-weight: 800; letter-spacing: -.045em; line-height: .95; }
.mono { font-family: var(--mono); }
.outline { color: transparent; -webkit-text-stroke: 1.5px rgba(244,244,245,.85); }
.eyebrow { font-family: var(--mono); font-size: 12px; letter-spacing: .25em; text-transform: uppercase; color: var(--muted); display: flex; align-items: center; gap: 12px; }
.eyebrow::before { content: ""; width: 32px; height: 1px; background: var(--accent); }
.grain { pointer-events: none; position: fixed; inset: 0; z-index: 60; opacity: .06;
    background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='160' height='160'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='3' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)'/%3E%3C/svg%3E"); }
.icon { width: 20px; height: 20px; flex-shrink: 0; }

/* Révélations au scroll (le contenu reste visible si JavaScript est désactivé) */
.js .reveal { opacity: 0; transform: translateY(40px); transition: opacity .9s var(--ease), transform .9s var(--ease); }
.js .reveal.in { opacity: 1; transform: none; }

/* Boutons */
.btn { display: inline-flex; align-items: center; justify-content: center; gap: 10px; border-radius: 999px; padding: 17px 30px; font-weight: 600; transition: transform .35s var(--ease), background-color .3s, border-color .3s; }
.btn:hover { transform: translateY(-3px); }
.btn-primary { background: var(--accent); color: var(--bg); }
.btn-ghost { border: 1px solid var(--line2); }
.btn-ghost:hover { background: rgba(255,255,255,.06); border-color: rgba(255,255,255,.4); }

/* Navigation */
header { position: fixed; inset: 0 0 auto 0; z-index: 50; padding: 12px 12px 0; animation: navIn 1s .1s var(--ease) both; }
@keyframes navIn { from { opacity: 0; transform: translateY(-40px); } }
.nav { max-width: 1280px; margin: 0 auto; display: flex; align-items: center; justify-content: space-between; border: 1px solid var(--line); border-radius: 999px; background: rgba(15,15,19,.7); backdrop-filter: blur(20px); -webkit-backdrop-filter: blur(20px); padding: 10px 12px 10px 16px; }
.logo { display: flex; align-items: center; gap: 12px; font-family: var(--display); font-weight: 800; font-size: 18px; letter-spacing: -.02em; }
.logo svg { width: 36px; height: 36px; transition: transform .5s; }
.logo:hover svg { transform: rotate(90deg); }
.nav-links { display: none; gap: 32px; }
.nav-link { position: relative; font-size: 14px; color: var(--soft); transition: color .3s; }
.nav-link:hover { color: #fff; }
.nav-link::after { content: ""; position: absolute; left: 0; bottom: -4px; height: 1px; width: 100%; background: var(--accent); transform: scaleX(0); transform-origin: right; transition: transform .45s var(--ease); }
.nav-link:hover::after { transform: scaleX(1); transform-origin: left; }
.nav-cta { display: none; padding: 11px 20px; font-size: 14px; }
.burger { width: 40px; height: 40px; border-radius: 50%; border: 1px solid var(--line2); display: grid; place-items: center; }
.mobile-menu { display: none; margin: 8px 0 0; border: 1px solid var(--line); border-radius: 24px; background: rgba(15,15,19,.96); backdrop-filter: blur(20px); padding: 24px; }
.mobile-menu.open { display: block; animation: menuIn .4s var(--ease); }
@keyframes menuIn { from { opacity: 0; transform: translateY(-16px); } }
.mobile-menu a.item { display: flex; justify-content: space-between; align-items: baseline; padding: 16px 0; border-bottom: 1px solid var(--line); font-family: var(--display); font-weight: 700; font-size: 30px; }
.mobile-menu a.item span { font-family: var(--mono); font-size: 12px; color: var(--muted); }
.mobile-menu .btn { width: 100%; margin-top: 24px; }
@media (min-width: 1024px) { .nav-links { display: flex; } .nav-cta { display: inline-flex; } .burger, .mobile-menu { display: none !important; } }

/* Hero */
.hero { position: relative; overflow: hidden; padding: 128px 0 80px; }
@media (min-width: 768px) { .hero { padding-top: 160px; } }
.hero-glow { position: absolute; top: -20%; right: -10%; width: 70vw; height: 70vw; max-width: 900px; max-height: 900px; background: radial-gradient(circle, rgba(200,255,46,.12), transparent 60%); filter: blur(40px); pointer-events: none; }
.badge { display: inline-flex; align-items: center; gap: 10px; border: 1px solid var(--line); background: rgba(255,255,255,.03); border-radius: 999px; padding: 8px 16px; font-family: var(--mono); font-size: 11px; letter-spacing: .2em; text-transform: uppercase; color: var(--soft); margin-bottom: 32px; animation: fade 1s .1s both; }
.dot { width: 8px; height: 8px; border-radius: 50%; background: var(--accent); animation: pulse 2s infinite; }
@keyframes pulse { 0% { box-shadow: 0 0 0 0 rgba(200,255,46,.6); } 70%, 100% { box-shadow: 0 0 0 10px rgba(200,255,46,0); } }
@keyframes fade { from { opacity: 0; } }
.hero h1 { font-size: 2.6rem; }
@media (min-width: 640px) { .hero h1 { font-size: 3.75rem; } }
@media (min-width: 768px) { .hero h1 { font-size: 4.5rem; } }
@media (min-width: 1024px) { .hero h1 { font-size: 5.6rem; } .hero h1 .l2 { padding-left: 12%; } }
@media (min-width: 1280px) { .hero h1 { font-size: 6.4rem; } }
.line { display: block; overflow: hidden; padding-bottom: .1em; }
.line > span { display: block; animation: lineUp 1.1s var(--ease) both; }
.line:nth-child(1) > span { animation-delay: .25s; }
.line:nth-child(2) > span { animation-delay: .38s; }
.line:nth-child(3) > span { animation-delay: .51s; }
@keyframes lineUp { from { transform: translateY(110%) rotate(3deg); } }
.hero-grid { display: grid; gap: 56px; margin-top: 56px; }
@media (min-width: 1024px) { .hero-grid { grid-template-columns: 5fr 1fr 6fr; align-items: start; } .hero-grid > :last-child { grid-column: 3; } }
.hero-lead { max-width: 560px; color: var(--soft); font-size: 16px; line-height: 1.7; animation: up 1s .8s var(--ease) both; }
@media (min-width: 768px) { .hero-lead { font-size: 18px; } }
.hero-ctas { display: flex; flex-direction: column; gap: 12px; margin-top: 40px; animation: up 1s .95s var(--ease) both; }
@media (min-width: 640px) { .hero-ctas { flex-direction: row; } }
@keyframes up { from { opacity: 0; transform: translateY(20px); } }

/* Carte 3D du hero */
.visual-wrap { padding: 0 12px; perspective: 1200px; animation: scaleIn 1.4s .5s var(--ease) both; }
@media (min-width: 640px) { .visual-wrap { padding: 0 40px; } }
@media (min-width: 1024px) { .visual-wrap { padding: 0; } }
@keyframes scaleIn { from { opacity: 0; transform: scale(.92); } }
.visual { position: relative; aspect-ratio: 4/5; transform-style: preserve-3d; transition: transform .25s ease-out; }
@media (min-width: 640px) { .visual { aspect-ratio: 4/3; } }
.visual-frame { position: absolute; inset: 0; overflow: hidden; border-radius: 28px; border: 1px solid var(--line); background: var(--surface); clip-path: inset(0 round 28px); }
.visual-frame img { width: 100%; height: 100%; object-fit: cover; opacity: .8; transform: scale(1.1); }
.visual-frame::after { content: ""; position: absolute; inset: 0; background: linear-gradient(to top, var(--bg), rgba(8,8,10,.3), transparent); }
.spot { position: absolute; inset: 0; z-index: 1; background: radial-gradient(420px circle at var(--sx,50%) var(--sy,50%), rgba(200,255,46,.22), transparent 60%); }
.chip { position: absolute; z-index: 2; border: 1px solid var(--line2); background: rgba(15,15,19,.8); backdrop-filter: blur(16px); border-radius: 16px; padding: 12px 16px; }
.chip small { display: block; font-family: var(--mono); font-size: 11px; letter-spacing: .15em; text-transform: uppercase; color: var(--muted); }
.chip b { font-family: var(--display); font-size: 24px; }
.chip.a { left: -16px; top: 40px; transform: translateZ(60px); }
.chip.b { right: -12px; top: 50%; transform: translateZ(90px); }
.visual-foot { position: absolute; z-index: 2; left: 24px; right: 24px; bottom: 24px; display: flex; justify-content: space-between; align-items: flex-end; transform: translateZ(40px); }
.visual-foot small { font-family: var(--mono); font-size: 11px; letter-spacing: .15em; text-transform: uppercase; color: var(--accent); }
.visual-foot b { display: block; font-family: var(--display); font-size: 36px; font-weight: 800; }
.spinner { width: 64px; height: 64px; border-radius: 50%; border: 1px solid rgba(255,255,255,.2); display: grid; place-items: center; color: var(--soft); animation: spin 14s linear infinite; }
@keyframes spin { to { transform: rotate(360deg); } }

/* Bandeau défilant */
.marquee { border-block: 1px solid var(--line); background: #0b0b0e; padding: 28px 0; overflow: hidden; }
.marquee-track { display: flex; width: max-content; animation: marquee 60s linear infinite; }
.marquee-track:hover { animation-play-state: paused; }
@keyframes marquee { to { transform: translateX(-50%); } }
.marquee span { display: flex; align-items: center; font-family: var(--display); font-weight: 700; font-size: 30px; letter-spacing: -.02em; white-space: nowrap; }
.marquee i { font-style: normal; color: var(--accent); font-size: 24px; margin: 0 32px; }
@media (min-width: 768px) { .marquee span { font-size: 48px; } .marquee i { margin: 0 48px; } }

/* Sections */
section.block { padding: 96px 0; position: relative; }
@media (min-width: 768px) { section.block { padding: 144px 0; } }
.head { display: grid; gap: 32px; margin-bottom: 56px; }
@media (min-width: 768px) { .head { grid-template-columns: 7fr 5fr; align-items: end; margin-bottom: 80px; } }
.head h2 { margin-top: 24px; font-size: 2.25rem; line-height: 1; }
@media (min-width: 640px) { .head h2 { font-size: 3rem; } }
@media (min-width: 1024px) { .head h2 { font-size: 3.75rem; } }
.head p { color: var(--muted); font-size: 16px; line-height: 1.7; }
@media (min-width: 768px) { .head p { font-size: 18px; } }

/* Services (bento) */
.bento { display: grid; gap: 20px; }
@media (min-width: 768px) { .bento { grid-template-columns: repeat(12, 1fr); gap: 24px; } .s7 { grid-column: span 7; } .s5 { grid-column: span 5; } .s12 { grid-column: span 12; } }
.card { position: relative; overflow: hidden; border: 1px solid var(--line); border-radius: 28px; background: var(--bg2); padding: 28px; display: flex; flex-direction: column; transition: transform .4s var(--ease), border-color .4s; }
@media (min-width: 768px) { .card { padding: 36px; } }
.card:hover { transform: translateY(-6px); }
.card::before { content: ""; position: absolute; inset: 0; z-index: 1; pointer-events: none; opacity: 0; transition: opacity .4s; background: radial-gradient(500px circle at var(--x,50%) var(--y,50%), rgba(200,255,46,.08), transparent 45%); }
.card:hover::before { opacity: 1; }
.card-img { display: none; position: absolute; inset: 0 0 0 auto; width: 42%; }
.card-img img { width: 100%; height: 100%; object-fit: cover; opacity: .5; transition: transform 1.2s; }
.card:hover .card-img img { transform: scale(1.1); }
.card-img::after { content: ""; position: absolute; inset: 0; background: linear-gradient(to right, var(--bg2), transparent); }
.card-body { position: relative; display: flex; flex-direction: column; height: 100%; }
@media (min-width: 768px) { .card-img { display: block; } .has-img .card-body { max-width: 58%; } }
.card-top { display: flex; justify-content: space-between; align-items: center; }
.tag { font-family: var(--mono); font-size: 12px; letter-spacing: .2em; text-transform: uppercase; color: var(--muted); }
.ic { width: 48px; height: 48px; border-radius: 50%; border: 1px solid var(--line2); display: grid; place-items: center; transition: background-color .3s, color .3s; }
.card:hover .ic { background: var(--accent); color: #000; }
.card h3 { margin-top: 40px; font-family: var(--display); font-weight: 700; font-size: 24px; letter-spacing: -.03em; }
@media (min-width: 768px) { .card h3 { font-size: 30px; } }
.card p { margin-top: 16px; color: var(--muted); font-size: 15px; line-height: 1.7; }
.card ul { list-style: none; margin-top: auto; padding-top: 32px; display: grid; gap: 10px; }
.card li { display: flex; gap: 12px; font-size: 14px; color: var(--soft); }
.card li::before { content: "✓"; color: var(--accent); font-weight: 700; }

/* Simulateur responsive */
.sim-head { display: flex; flex-direction: column; gap: 24px; }
@media (min-width: 768px) { .sim-head { flex-direction: row; justify-content: space-between; align-items: flex-end; } }
.sim-head h3 { margin-top: 16px; }
.switch { display: flex; gap: 6px; border: 1px solid var(--line); background: rgba(0,0,0,.4); border-radius: 999px; padding: 6px; align-self: flex-start; }
.switch button { display: flex; align-items: center; gap: 8px; border-radius: 999px; padding: 8px 16px; font-size: 14px; color: var(--soft); transition: background-color .4s var(--ease), color .3s; }
.switch button.active { background: var(--accent); color: #000; }
.switch .lbl { display: none; }
@media (min-width: 640px) { .switch .lbl { display: inline; } }
.stage { margin-top: 32px; height: 320px; border: 1px solid rgba(255,255,255,.05); border-radius: 16px; background: var(--bg); padding: 16px; display: flex; justify-content: center; align-items: center; }
.screen { height: 100%; width: 100%; min-width: 120px; overflow: hidden; border: 1px solid var(--line2); border-radius: 12px; background: var(--surface); transition: width .8s var(--ease); }
.screen-bar { display: flex; gap: 6px; padding: 8px 12px; border-bottom: 1px solid var(--line); }
.screen-bar i { width: 8px; height: 8px; border-radius: 50%; background: #52525b; }
.screen-bar i:last-child { background: var(--accent); }
.screen-body { padding: 16px; display: grid; gap: 12px; }
.bar { height: 12px; border-radius: 4px; }
.tiles { display: grid; gap: 8px; padding-top: 8px; grid-template-columns: repeat(3, 1fr); }
.tiles div { height: 96px; border-radius: 8px; background: linear-gradient(135deg, rgba(255,255,255,.1), rgba(255,255,255,.02)); }
.pill { height: 24px; width: 96px; border-radius: 999px; background: rgba(200,255,46,.8); }

/* Réalisations */
.projects { display: grid; gap: 56px; }
@media (min-width: 768px) { .projects { grid-template-columns: 1fr 1fr; gap: 40px 32px; } .project:nth-child(even) { margin-top: 96px; } }
.browser { overflow: hidden; border: 1px solid var(--line); border-radius: 24px; background: var(--surface); transition: border-color .5s; }
.project:hover .browser { border-color: rgba(200,255,46,.5); }
.browser-bar { display: flex; align-items: center; gap: 6px; padding: 12px 16px; border-bottom: 1px solid var(--line); }
.browser-bar i { width: 10px; height: 10px; border-radius: 50%; background: #52525b; }
.browser-bar i:nth-child(3) { background: var(--accent); }
.browser-bar span { margin-left: 12px; border-radius: 999px; background: rgba(255,255,255,.05); padding: 4px 12px; font-family: var(--mono); font-size: 11px; color: var(--muted); }
.shot { position: relative; aspect-ratio: 4/3; overflow: hidden; }
.shot-img { position: absolute; inset: 0; background-size: cover; background-repeat: no-repeat; background-position: 50% 0; animation: shot 16s cubic-bezier(.65,0,.35,1) infinite; transition: transform .7s; }
.project:hover .shot-img { transform: scale(1.03); }
@keyframes shot { 0%, 12% { background-position: 50% 0%; } 50%, 62% { background-position: 50% 100%; } 100% { background-position: 50% 0%; } }
.shot em { position: absolute; left: 16px; top: 16px; font-style: normal; border-radius: 999px; background: rgba(0,0,0,.7); padding: 4px 12px; font-family: var(--mono); font-size: 11px; letter-spacing: .15em; text-transform: uppercase; color: #e4e4e7; }
.project-info { margin-top: 20px; display: flex; justify-content: space-between; align-items: flex-start; gap: 16px; }
.project-info h3 { margin-top: 8px; font-family: var(--display); font-weight: 700; font-size: 26px; letter-spacing: -.03em; }
.arrow { width: 48px; height: 48px; flex-shrink: 0; border-radius: 50%; border: 1px solid var(--line2); display: grid; place-items: center; transition: transform .5s, background-color .5s, color .5s; }
.project:hover .arrow { transform: rotate(45deg); background: var(--accent); color: #000; }

/* Contact */
.contact-glow { position: absolute; inset: 20% 0 auto 0; height: 60%; pointer-events: none; background: radial-gradient(ellipse at 20% 50%, rgba(37,211,102,.09), transparent 60%); }
.contact h2 { margin-top: 24px; font-size: 2.25rem; line-height: 1; }
@media (min-width: 640px) { .contact h2 { font-size: 3.75rem; } }
@media (min-width: 1024px) { .contact h2 { font-size: 4.5rem; } }
.contact .lead { margin-top: 24px; max-width: 560px; color: var(--muted); font-size: 17px; line-height: 1.7; }
.methods { margin-top: 56px; display: grid; gap: 20px; }
@media (min-width: 768px) { .methods { grid-template-columns: repeat(3, 1fr); gap: 24px; } }
.method { position: relative; display: flex; flex-direction: column; border: 1px solid var(--line); border-radius: 28px; background: var(--bg2); padding: 28px; }
.method.main { border-color: rgba(37,211,102,.4); background: rgba(37,211,102,.07); }
.method-top { display: flex; justify-content: space-between; align-items: center; }
.m-ic { width: 56px; height: 56px; border-radius: 16px; display: grid; place-items: center; background: rgba(255,255,255,.1); }
.main .m-ic { background: var(--wa); color: #000; }
.copy { width: 40px; height: 40px; border-radius: 50%; border: 1px solid var(--line2); display: grid; place-items: center; color: var(--soft); transition: background-color .3s, color .3s; }
.copy:hover { background: #fff; color: #000; }
.method h3 { margin-top: 32px; font-family: var(--display); font-weight: 700; font-size: 30px; }
.method p { margin-top: 12px; color: var(--muted); font-size: 14px; line-height: 1.6; }
.method .val { margin-top: 24px; font-family: var(--mono); font-size: 14px; color: #e4e4e7; word-break: break-all; }
.method .go { margin-top: auto; padding-top: 32px; }
.method .go a { display: flex; justify-content: space-between; align-items: center; border-radius: 999px; padding: 16px 24px; font-weight: 600; background: #fff; color: #000; transition: transform .3s; }
.method.main .go a { background: var(--wa); }
.method .go a:hover { transform: translateY(-4px); }

/* Footer */
footer { border-top: 1px solid var(--line); padding-top: 64px; overflow: hidden; }
.foot { display: flex; flex-direction: column; gap: 24px; }
@media (min-width: 768px) { .foot { flex-direction: row; justify-content: space-between; align-items: center; } }
.foot nav { display: flex; flex-wrap: wrap; gap: 8px 24px; }
.big { text-align: center; padding-top: 40px; font-family: var(--display); font-weight: 800; font-size: 24vw; line-height: .85; letter-spacing: -.05em; color: rgba(255,255,255,.06); user-select: none; }
.copyright { text-align: center; padding: 0 0 32px; font-family: var(--mono); font-size: 12px; color: var(--muted); }

/* Notification « copié » */
.toast { position: fixed; left: 50%; bottom: 24px; z-index: 70; transform: translate(-50%, 20px); opacity: 0; pointer-events: none; border: 1px solid var(--line2); background: var(--surface); border-radius: 12px; padding: 12px 20px; font-size: 14px; transition: opacity .3s, transform .3s var(--ease); }
.toast.show { opacity: 1; transform: translate(-50%, 0); }

@media (prefers-reduced-motion: reduce) {
    *, *::before, *::after { animation: none !important; transition: none !important; }
    .js .reveal { opacity: 1; transform: none; }
}
</style>
</head>
<body>
<div class="grain"></div>

<!-- Icônes SVG réutilisables -->
<svg width="0" height="0" style="position:absolute">
    <symbol id="i-arrow" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M7 17 17 7M7 7h10v10"/></symbol>
    <symbol id="i-down" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M7 7l10 10M17 7v10H7"/></symbol>
    <symbol id="i-wa" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M7.9 20A9 9 0 1 0 4 16.1L2 22Z"/></symbol>
    <symbol id="i-phone" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M22 16.9v3a2 2 0 0 1-2.2 2 19.8 19.8 0 0 1-8.6-3.1 19.5 19.5 0 0 1-6-6A19.8 19.8 0 0 1 2.1 4.2 2 2 0 0 1 4.1 2h3a2 2 0 0 1 2 1.7c.1.9.4 1.8.7 2.7a2 2 0 0 1-.5 2.1L8 9.8a16 16 0 0 0 6 6l1.3-1.3a2 2 0 0 1 2.1-.4c.9.3 1.8.6 2.7.7a2 2 0 0 1 1.7 2Z"/></symbol>
    <symbol id="i-mail" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="2" y="4" width="20" height="16" rx="2"/><path d="m22 7-10 6L2 7"/></symbol>
    <symbol id="i-copy" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="8" y="8" width="14" height="14" rx="2"/><path d="M4 16c-1.1 0-2-.9-2-2V4c0-1.1.9-2 2-2h10c1.1 0 2 .9 2 2"/></symbol>
    <symbol id="i-gem" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M6 3h12l4 6-10 13L2 9Z"/><path d="M2 9h20M12 22 8 9l4-6 4 6-4 13"/></symbol>
    <symbol id="i-target" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="10"/><circle cx="12" cy="12" r="6"/><circle cx="12" cy="12" r="2"/></symbol>
    <symbol id="i-mobile" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><rect x="5" y="2" width="14" height="20" rx="2"/><path d="M12 18h.01"/></symbol>
    <symbol id="i-tablet" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><rect x="4" y="2" width="16" height="20" rx="2"/><path d="M12 18h.01"/></symbol>
    <symbol id="i-desktop" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><rect x="2" y="3" width="20" height="14" rx="2"/><path d="M8 21h8M12 17v4"/></symbol>
    <symbol id="i-refresh" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M3 12a9 9 0 0 1 15-6.7L21 8M21 3v5h-5M21 12a9 9 0 0 1-15 6.7L3 16M8 16H3v5"/></symbol>
    <symbol id="i-menu" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><path d="M4 7h16M4 12h16M4 17h16"/></symbol>
    <symbol id="logo" viewBox="0 0 64 64"><rect width="64" height="64" rx="14" fill="#0f0f13"/><circle cx="32" cy="32" r="17" fill="none" stroke="#f4f4f5" stroke-width="5"/><path d="M14 50 L50 14" stroke="#c8ff2e" stroke-width="6" stroke-linecap="round"/></symbol>
</svg>

<!-- ============ NAVIGATION ============ -->
<header>
    <div class="nav">
        <a href="#accueil" class="logo"><svg><use href="#logo"/></svg>OBSIDIA</a>
        <nav class="nav-links">
            <a href="#accueil" class="nav-link">Accueil</a>
            <a href="#services" class="nav-link">Services</a>
            <a href="#realisations" class="nav-link">Réalisations</a>
            <a href="#contact" class="nav-link">Contact</a>
        </nav>
        <a href="https://wa.me/33600000000" target="_blank" rel="noopener" class="btn btn-primary nav-cta">Démarrer un projet <svg class="icon" style="width:16px;height:16px"><use href="#i-arrow"/></svg></a>
        <button class="burger" id="burger" aria-label="Menu"><svg class="icon"><use href="#i-menu"/></svg></button>
    </div>
    <nav class="mobile-menu" id="mobileMenu">
        <a href="#accueil" class="item">Accueil <span>01</span></a>
        <a href="#services" class="item">Services <span>02</span></a>
        <a href="#realisations" class="item">Réalisations <span>03</span></a>
        <a href="#contact" class="item">Contact <span>04</span></a>
        <a href="https://wa.me/33600000000" target="_blank" rel="noopener" class="btn btn-primary">Démarrer un projet</a>
    </nav>
</header>

<main>
<!-- ============ ACCUEIL ============ -->
<section class="hero" id="accueil">
    <div class="hero-glow"></div>
    <div class="wrap" style="position:relative">
        <p class="badge"><span class="dot"></span>Studio de création web</p>
        <h1 class="display" id="heroTitle">
            <span class="line"><span>Des sites web</span></span>
            <span class="line l2"><span>qui captivent</span></span>
            <span class="line"><span class="outline">vos clients.</span></span>
        </h1>
        <div class="hero-grid">
            <div>
                <p class="hero-lead">Création de sites web professionnels sur-mesure, élégants et rapides — pensés pour s'afficher parfaitement sur téléphone, tablette et ordinateur.</p>
                <div class="hero-ctas">
                    <a href="#contact" class="btn btn-primary">Me contacter <svg class="icon"><use href="#i-down"/></svg></a>
                    <a href="https://wa.me/33600000000" target="_blank" rel="noopener" class="btn btn-ghost"><svg class="icon" style="color:var(--wa)"><use href="#i-wa"/></svg> Écrire sur WhatsApp</a>
                </div>
            </div>
            <div class="visual-wrap" id="visualWrap">
                <div class="visual" id="visual">
                    <div class="visual-frame">
                        <img src="img/hero.jpg" alt="Ordinateur portable affichant un site web" />
                        <div class="spot" id="spot"></div>
                    </div>
                    <div class="chip a"><small>Mobile</small><b>390px</b></div>
                    <div class="chip b"><small>Tablette</small><b>768px</b></div>
                    <div class="visual-foot">
                        <div><small>Ordinateur</small><b>1440px</b></div>
                        <span class="spinner">✦</span>
                    </div>
                </div>
            </div>
        </div>
    </div>
</section>

<!-- ============ BANDEAU DÉFILANT ============ -->
<div class="marquee"><div class="marquee-track" id="marquee"></div></div>

<!-- ============ SERVICES ============ -->
<section class="block" id="services">
    <div class="wrap">
        <div class="head">
            <div class="reveal">
                <p class="eyebrow">Services</p>
                <h2 class="display">Ce que je crée<br /><span class="outline">pour vous.</span></h2>
            </div>
            <p class="reveal">Du premier échange à la mise en ligne, je conçois des sites qui donnent envie de vous contacter.</p>
        </div>
        <div class="bento">
            <article class="card s7 has-img reveal">
                <div class="card-img"><img src="img/sculpture.jpg" alt="" /></div>
                <div class="card-body">
                    <div class="card-top"><span class="tag">01 / Vitrine</span><span class="ic"><svg class="icon"><use href="#i-gem"/></svg></span></div>
                    <h3>Sites vitrines professionnels</h3>
                    <p>Une présence en ligne qui inspire confiance : votre activité, vos services et vos coordonnées présentés avec élégance.</p>
                    <ul><li>Design unique à votre image</li><li>Animations fluides et soignées</li><li>Adapté téléphone, tablette, ordinateur</li></ul>
                </div>
            </article>
            <article class="card s5 reveal">
                <div class="card-body">
                    <div class="card-top"><span class="tag">02 / Conversion</span><span class="ic"><svg class="icon"><use href="#i-target"/></svg></span></div>
                    <h3>Landing pages</h3>
                    <p>Des pages percutantes qui guident vos visiteurs vers une seule action : vous contacter.</p>
                    <ul><li>Structure pensée pour convertir</li><li>Boutons d'appel à l'action clairs</li><li>Chargement rapide</li></ul>
                </div>
            </article>
            <article class="card s5 reveal">
                <div class="card-body">
                    <div class="card-top"><span class="tag">03 / Mobile</span><span class="ic"><svg class="icon"><use href="#i-mobile"/></svg></span></div>
                    <h3>Expérience mobile</h3>
                    <p>La majorité des visites se font sur smartphone. Chaque page est pensée d'abord pour le pouce.</p>
                    <ul><li>Navigation tactile intuitive</li><li>Textes lisibles sur petit écran</li><li>Contact en un seul geste</li></ul>
                </div>
            </article>
            <article class="card s7 has-img reveal">
                <div class="card-img"><img src="img/studio.jpg" alt="" /></div>
                <div class="card-body">
                    <div class="card-top"><span class="tag">04 / Refonte</span><span class="ic"><svg class="icon"><use href="#i-refresh"/></svg></span></div>
                    <h3>Refonte &amp; modernisation</h3>
                    <p>Votre site actuel a vieilli ? Je le réinvente avec un design moderne et des performances actuelles.</p>
                    <ul><li>Analyse de l'existant</li><li>Conservation de votre contenu</li><li>Bonnes pratiques de référencement</li></ul>
                </div>
            </article>
            <div class="card s12 reveal">
                <div class="sim-head">
                    <div><span class="tag">05 / Responsive</span><h3>Un site, trois écrans, zéro compromis.</h3></div>
                    <div class="switch" id="switch">
                        <button data-w="32%" data-c="1"><svg class="icon" style="width:16px;height:16px"><use href="#i-mobile"/></svg><span class="lbl">Téléphone</span></button>
                        <button data-w="62%" data-c="2"><svg class="icon" style="width:16px;height:16px"><use href="#i-tablet"/></svg><span class="lbl">Tablette</span></button>
                        <button data-w="100%" data-c="3" class="active"><svg class="icon" style="width:16px;height:16px"><use href="#i-desktop"/></svg><span class="lbl">Ordinateur</span></button>
                    </div>
                </div>
                <div class="stage">
                    <div class="screen" id="screen">
                        <div class="screen-bar"><i></i><i></i><i></i></div>
                        <div class="screen-body">
                            <div class="bar" style="width:66%;background:rgba(255,255,255,.8)"></div>
                            <div class="bar" style="width:50%;background:rgba(255,255,255,.3)"></div>
                            <div class="tiles" id="tiles"><div></div><div></div><div></div></div>
                            <div class="pill"></div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>
</section>

<!-- ============ RÉALISATIONS (projets d'exemple à remplacer) ============ -->
<section class="block" id="realisations">
    <div class="wrap">
        <div class="head">
            <div class="reveal">
                <p class="eyebrow">Réalisations</p>
                <h2 class="display">Des sites qui<br /><span class="outline">parlent d'eux-mêmes.</span></h2>
            </div>
            <p class="reveal">Quelques projets conçus sur-mesure, chacun avec sa propre identité, pensés pour tous les écrans.</p>
        </div>
        <div class="projects">
            <a href="#contact" class="project reveal">
                <div class="browser"><div class="browser-bar"><i></i><i></i><i></i><span>maisonambre.fr</span></div>
                    <div class="shot"><div class="shot-img" style="background-image:url(realisations/restaurant.jpg)"></div><em>Projet d'exemple</em></div></div>
                <div class="project-info"><div><span class="tag">01 / Restaurant gastronomique</span><h3>Maison Ambre</h3></div><span class="arrow"><svg class="icon"><use href="#i-arrow"/></svg></span></div>
            </a>
            <a href="#contact" class="project reveal">
                <div class="browser"><div class="browser-bar"><i></i><i></i><i></i><span>lignesatelier.fr</span></div>
                    <div class="shot"><div class="shot-img" style="background-image:url(realisations/architecte.jpg);animation-delay:-3s"></div><em>Projet d'exemple</em></div></div>
                <div class="project-info"><div><span class="tag">02 / Studio d'architecture</span><h3>Lignes Atelier</h3></div><span class="arrow"><svg class="icon"><use href="#i-arrow"/></svg></span></div>
            </a>
            <a href="#contact" class="project reveal">
                <div class="browser"><div class="browser-bar"><i></i><i></i><i></i><span>pulsecoaching.fr</span></div>
                    <div class="shot"><div class="shot-img" style="background-image:url(realisations/coach.jpg);animation-delay:-6s"></div><em>Projet d'exemple</em></div></div>
                <div class="project-info"><div><span class="tag">03 / Coach sportif</span><h3>Pulse Coaching</h3></div><span class="arrow"><svg class="icon"><use href="#i-arrow"/></svg></span></div>
            </a>
            <a href="#contact" class="project reveal">
                <div class="browser"><div class="browser-bar"><i></i><i></i><i></i><span>severose.fr</span></div>
                    <div class="shot"><div class="shot-img" style="background-image:url(realisations/cosmetique.jpg);animation-delay:-9s"></div><em>Projet d'exemple</em></div></div>
                <div class="project-info"><div><span class="tag">04 / Boutique cosmétique</span><h3>Sève &amp; Rose</h3></div><span class="arrow"><svg class="icon"><use href="#i-arrow"/></svg></span></div>
            </a>
        </div>
    </div>
</section>

<!-- ============ CONTACT ============ -->
<section class="block contact" id="contact">
    <div class="contact-glow"></div>
    <div class="wrap" style="position:relative">
        <div class="reveal">
            <p class="eyebrow">Contact</p>
            <h2 class="display">Parlons de <span style="color:var(--accent)">votre</span><br />futur site web.</h2>
            <p class="lead">Pas de formulaire. Choisissez simplement le moyen qui vous convient et contactez-moi directement.</p>
        </div>
        <div class="methods">
            <div class="method main reveal">
                <div class="method-top"><span class="m-ic"><svg class="icon"><use href="#i-wa"/></svg></span><button class="copy" data-copy="[Votre numéro de téléphone]" aria-label="Copier"><svg class="icon" style="width:16px;height:16px"><use href="#i-copy"/></svg></button></div>
                <h3>WhatsApp</h3>
                <p>Le plus rapide pour échanger et m'envoyer vos idées.</p>
                <p class="val">+1(438)468-9670</p>
                <div class="go"><a href="https://wa.me/+14384689670?text=Bonjour%2C%20je%20souhaite%20cr%C3%A9er%20un%20site%20web%20professionnel." target="_blank" rel="noopener">Ouvrir WhatsApp <svg class="icon"><use href="#i-arrow"/></svg></a></div>
            </div>
            <div class="method reveal">
                <div class="method-top"><span class="m-ic"><svg class="icon"><use href="#i-phone"/></svg></span><button class="copy" data-copy="[Votre numéro de téléphone]" aria-label="Copier"><svg class="icon" style="width:16px;height:16px"><use href="#i-copy"/></svg></button></div>
                <h3>Téléphone</h3>
                <p>Un appel pour parler de votre projet de vive voix.</p>
                <p class="val">+1(438)468-9670</p>
                <div class="go"><a href="tel:+14384689670">Appeler <svg class="icon"><use href="#i-arrow"/></svg></a></div>
            </div>
            <div class="method reveal">
                <div class="method-top"><span class="m-ic"><svg class="icon"><use href="#i-mail"/></svg></span><button class="copy" data-copy="[votre-email@exemple.com]" aria-label="Copier"><svg class="icon" style="width:16px;height:16px"><use href="#i-copy"/></svg></button></div>
                <h3>Email</h3>
                <p>Pour une demande de devis détaillée ou vos documents.</p>
                <p class="val">adamoxura733@gmail.com</p>
                <div class="go"><a href="mailto:adamoxura733@gmail.com?subject=Projet%20de%20cr%C3%A9ation%20de%20site%20web">Envoyer un email <svg class="icon"><use href="#i-arrow"/></svg></a></div>
            </div>
        </div>
    </div>
</section>
</main>

<!-- ============ PIED DE PAGE ============ -->
<footer>
    <div class="wrap foot">
        <div class="logo" style="font-size:14px;font-family:inherit;font-weight:400;color:var(--muted)"><svg style="width:32px;height:32px"><use href="#logo"/></svg>Création de sites web professionnels</div>
        <nav>
            <a href="#accueil" class="nav-link">Accueil</a>
            <a href="#services" class="nav-link">Services</a>
            <a href="#realisations" class="nav-link">Réalisations</a>
            <a href="#contact" class="nav-link">Contact</a>
        </nav>
    </div>
    <p class="big reveal">OBSIDIA</p>
    <p class="copyright">© 2026 OBSIDIA — Tous droits réservés</p>
</footer>

<div class="toast" id="toast">Copié dans le presse-papiers</div>

<script src="https://unpkg.com/lenis@1.1.13/dist/lenis.min.js"></script>
<script>
document.documentElement.classList.add("js");

// Défilement fluide (Lenis) + liens d'ancre
let lenis = null;
if (window.Lenis) {
    lenis = new Lenis({ duration: 1.2, smoothWheel: true });
    const raf = (t) => { lenis.raf(t); requestAnimationFrame(raf); };
    requestAnimationFrame(raf);
}
document.querySelectorAll('a[href^="#"]').forEach((a) => {
    a.addEventListener("click", (e) => {
        const el = document.querySelector(a.getAttribute("href"));
        if (!el) return;
        e.preventDefault();
        menu.classList.remove("open");
        lenis ? lenis.scrollTo(el, { offset: -20, duration: 1.4 }) : el.scrollIntoView({ behavior: "smooth" });
    });
});

// Menu mobile
const menu = document.getElementById("mobileMenu");
document.getElementById("burger").addEventListener("click", () => menu.classList.toggle("open"));

// Bandeau défilant
const items = ["Design sur-mesure", "Responsive mobile", "Sites vitrines", "Landing pages", "Refonte de site", "Performance", "Référencement SEO"];
const row = [...items, ...items, ...items, ...items];
document.getElementById("marquee").innerHTML = row
    .map((t, i) => `<span><span class="${i % 2 ? "outline" : ""}">${t}</span><i>✦</i></span>`).join("");

// Apparition au scroll
const io = new IntersectionObserver((entries) => {
    entries.forEach((en) => { if (en.isIntersecting) { en.target.classList.add("in"); io.unobserve(en.target); } });
}, { threshold: 0.15 });
document.querySelectorAll(".reveal").forEach((el, i) => { el.style.transitionDelay = `${(i % 2) * 0.1}s`; io.observe(el); });

// Carte 3D du hero : inclinaison à la souris + parallaxe au scroll
const wrap = document.getElementById("visualWrap");
const visual = document.getElementById("visual");
const spot = document.getElementById("spot");
let rx = 0, ry = 0, py = 0;
const apply = () => { visual.style.transform = `translateY(${py}px) rotateX(${rx}deg) rotateY(${ry}deg)`; };
wrap.addEventListener("mousemove", (e) => {
    const r = wrap.getBoundingClientRect();
    const x = (e.clientX - r.left) / r.width, y = (e.clientY - r.top) / r.height;
    ry = (x - 0.5) * 24; rx = (0.5 - y) * 20;
    spot.style.setProperty("--sx", `${x * 100}%`); spot.style.setProperty("--sy", `${y * 100}%`);
    apply();
});
wrap.addEventListener("mouseleave", () => { rx = 0; ry = 0; apply(); });
const title = document.getElementById("heroTitle");
window.addEventListener("scroll", () => {
    const s = Math.min(window.scrollY, 900);
    py = s * 0.15; title.style.transform = `translateY(${-s * 0.06}px)`; apply();
}, { passive: true });

// Halo lumineux sur les cartes services
document.querySelectorAll(".card").forEach((c) => c.addEventListener("mousemove", (e) => {
    const r = c.getBoundingClientRect();
    c.style.setProperty("--x", `${e.clientX - r.left}px`); c.style.setProperty("--y", `${e.clientY - r.top}px`);
}));

// Simulateur téléphone / tablette / ordinateur
const screen = document.getElementById("screen"), tiles = document.getElementById("tiles");
document.querySelectorAll("#switch button").forEach((b) => b.addEventListener("click", () => {
    document.querySelectorAll("#switch button").forEach((x) => x.classList.remove("active"));
    b.classList.add("active");
    screen.style.width = b.dataset.w;
    tiles.style.gridTemplateColumns = `repeat(${b.dataset.c}, 1fr)`;
}));

// Boutons « copier »
const toast = document.getElementById("toast");
document.querySelectorAll(".copy").forEach((b) => b.addEventListener("click", async () => {
    try { await navigator.clipboard.writeText(b.dataset.copy); toast.textContent = "Copié dans le presse-papiers"; }
    catch { toast.textContent = "Copie impossible"; }
    toast.classList.add("show"); setTimeout(() => toast.classList.remove("show"), 1800);
}));
</script>
</body>
</html>
