<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Shouvik Baidya — GitHub Profile · The Deck</title>
<meta name="description" content="Shouvik Baidya — aspiring data scientist. NLP, LLM fine-tuning, explainable AI. GitHub profile README, dealt as playing cards.">
<meta name="theme-color" content="#191919">
<link rel="icon" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 64 64'%3E%3Crect x='4' y='4' width='56' height='56' rx='10' fill='%23ece9e1' stroke='%23191919' stroke-width='4'/%3E%3Cpath d='M32 14c-6 7-11 9.5-11 15a5.5 5.5 0 0 0 9 4v6h-3.5v4h11v-4H34v-6a5.5 5.5 0 0 0 9-4c0-5.5-5-8-11-15Z' fill='%230067ff'/%3E%3C/svg%3E">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Archivo+Black&family=Archivo:wght@400;500;600;700&family=Instrument+Serif:ital@0;1&family=Space+Mono:wght@400;700&display=swap" rel="stylesheet">
<style>
/* ============================================================
   THE PROFILE DECK — Shouvik Baidya · GitHub README
   Same table, same cream stock, same four neon suits —
   the README dealt one card at a time.
   ============================================================ */
:root{
  --table:#191919; --table-2:#141414; --cream:#ece9e1; --paper:#f8f6f0;
  --ink:#191919; --ink-dim:rgba(25,25,25,.64); --ink-faint:rgba(25,25,25,.5);
  --cream-dim:rgba(236,233,225,.66); --cream-faint:rgba(236,233,225,.48);
  --line:rgba(236,233,225,.16); --line-ink:rgba(25,25,25,.16);
  --blue:#0067ff; --magenta:#ff0070; --orange:#ff5200; --green:#03d352;
  --blue-ink:#0047b3; --magenta-ink:#c4005a; --orange-ink:#c24100; --green-ink:#007a2a;
  --suit-spade:#0067ff; --suit-heart:#ff0070; --suit-diamond:#ff5200; --suit-club:#03d352;
  --hot:#ff5200;
  --display:'Archivo Black','Arial Black',Impact,sans-serif;
  --sans:'Archivo','Helvetica Neue',Arial,sans-serif;
  --mono:'Space Mono',ui-monospace,SFMono-Regular,Menlo,monospace;
  --serif:'Instrument Serif',Georgia,'Times New Roman',serif;
  --ease:cubic-bezier(.22,.9,.3,1);
  --nav-h:64px;
  --shadow:6px 6px 0 rgba(0,0,0,.55);
  --shadow-sm:4px 4px 0 rgba(0,0,0,.45);
  --uc-w:min(440px,100%);
}
*,*::before,*::after{box-sizing:border-box;margin:0;padding:0;}
html{scroll-behavior:smooth;scroll-padding-top:calc(var(--nav-h) + 26px);}
html,body{overflow-x:clip;}
body{background:var(--table);color:var(--cream);font-family:var(--sans);font-size:16px;line-height:1.62;-webkit-font-smoothing:antialiased;text-rendering:optimizeLegibility;}
body::after{content:"";position:fixed;inset:0;z-index:1;pointer-events:none;opacity:.045;
  background-image:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='220' height='220'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.85' numOctaves='2'/%3E%3C/filter%3E%3Crect width='220' height='220' filter='url(%23n)'/%3E%3C/svg%3E");}
::selection{background:var(--blue);color:#fff;}
a{color:inherit;text-decoration:none;}
button{font:inherit;color:inherit;background:none;border:0;cursor:pointer;}
svg{display:block;}
:focus-visible{outline:2px solid var(--green);outline-offset:3px;border-radius:4px;}
.mono{font-family:var(--mono);}
.suit{width:1em;height:1em;fill:currentColor;flex:none;}
.wrap{width:100%;max-width:1180px;margin:0 auto;padding:0 clamp(18px,4vw,44px);}
.hero-grid>*,.about-grid>*,.contact-grid>*,.mini-grid>*,.stat-trio>*,.deck-wrap,.deck,.stat-panel,.stat-panel img{min-width:0;}
html{scrollbar-color:#3a3a3a var(--table);scrollbar-width:thin;}
::-webkit-scrollbar{width:10px;height:8px;}
::-webkit-scrollbar-track{background:var(--table);}
::-webkit-scrollbar-thumb{background:#3a3a3a;border-radius:8px;border:2px solid var(--table);}
::-webkit-scrollbar-thumb:hover{background:var(--orange);}
main,header,footer{position:relative;z-index:2;}

/* ---------- table decor ---------- */
.table-decor{position:fixed;inset:0;z-index:0;pointer-events:none;overflow:hidden;}
.td-grid{position:absolute;inset:0;
  background-image:linear-gradient(rgba(236,233,225,.05) 1px,transparent 1px),linear-gradient(90deg,rgba(236,233,225,.05) 1px,transparent 1px);
  background-size:64px 64px;
  -webkit-mask-image:radial-gradient(120% 100% at 50% 0%,#000 30%,transparent 82%);
  mask-image:radial-gradient(120% 100% at 50% 0%,#000 30%,transparent 82%);}
.td-checker{position:absolute;top:-34px;left:-34px;width:196px;height:196px;opacity:.55;
  background:conic-gradient(var(--orange) 25%,transparent 0 50%,var(--orange) 0 75%,transparent 0) 0 0/44px 44px;
  -webkit-mask-image:linear-gradient(135deg,#000 45%,transparent 78%);
  mask-image:linear-gradient(135deg,#000 45%,transparent 78%);}
.td-stripes{position:absolute;bottom:9%;left:-60px;width:300px;height:26px;opacity:.22;transform:rotate(-9deg);
  background:repeating-linear-gradient(45deg,var(--cream) 0 7px,transparent 7px 15px);}
.td-sphere{position:absolute;top:6%;right:-70px;width:320px;height:320px;color:var(--cream);opacity:.14;}
.td-atom{position:absolute;bottom:-40px;right:-30px;width:300px;height:300px;color:var(--blue);opacity:.2;}
.td-vignette{position:absolute;inset:0;background:radial-gradient(90% 70% at 50% 40%,transparent 40%,rgba(0,0,0,.55) 100%);}

/* ---------- card language ---------- */
.card{position:relative;background:var(--cream);color:var(--ink);border:2px solid var(--ink);border-radius:14px;box-shadow:var(--shadow);
  aspect-ratio:5/7;container-type:inline-size;}
.card.framed::after,.ucard.framed::after{content:"";position:absolute;inset:9px;border:1px dashed rgba(25,25,25,.22);border-radius:8px;pointer-events:none;}
.card.lift{transition:transform .38s var(--ease),box-shadow .38s var(--ease);}
.card.lift:hover{transform:translate(-3px,-3px) rotate(var(--rot,0deg));box-shadow:11px 11px 0 rgba(0,0,0,.5);}
.card.lift::before{content:"";position:absolute;inset:0;border-radius:inherit;z-index:1;pointer-events:none;opacity:0;transition:opacity .35s ease;
  background:radial-gradient(340px circle at var(--mx,50%) var(--my,50%),rgba(25,25,25,.07),transparent 65%);}
.card.lift:hover::before{opacity:1;}
.ix{position:absolute;top:11px;left:12px;display:flex;flex-direction:column;align-items:center;gap:1px;z-index:3;line-height:1;pointer-events:none;background:var(--cream);padding:1px 2px;border-radius:3px;}
.ix b{font-family:var(--mono);font-weight:700;font-size:11px;letter-spacing:-.02em;}
.ix .suit{width:11px;height:11px;}
.ix.br{top:auto;left:auto;bottom:11px;right:12px;transform:rotate(180deg);}
.btn{display:inline-flex;align-items:center;gap:10px;padding:12px 20px;border:2px solid var(--cream);border-radius:10px;
  font-family:var(--mono);font-weight:700;font-size:11.5px;letter-spacing:.08em;text-transform:uppercase;color:var(--cream);
  background:transparent;transition:.3s var(--ease);white-space:nowrap;}
.btn svg{width:15px;height:15px;}
.btn:hover{transform:translate(-2px,-2px);box-shadow:5px 5px 0 rgba(0,0,0,.5);border-color:var(--green);color:var(--green);}
.btn.primary{background:var(--cream);color:var(--ink);box-shadow:5px 5px 0 rgba(0,0,0,.5);}
.btn.primary:hover{background:#fff;color:var(--ink);border-color:var(--cream);box-shadow:8px 8px 0 rgba(0,0,0,.5);}

/* ---------- sections ---------- */
section{position:relative;padding:clamp(66px,9vh,112px) 0;}
#about{--accent:var(--suit-spade);--accent-ink:var(--blue-ink);}
#now{--accent:var(--suit-heart);--accent-ink:var(--magenta-ink);}
#exploring{--accent:var(--suit-diamond);--accent-ink:var(--orange-ink);}
#projects{--accent:var(--suit-club);--accent-ink:var(--green-ink);}
#stats{--accent:var(--suit-spade);--accent-ink:var(--blue-ink);}
#stack{--accent:var(--suit-heart);--accent-ink:var(--magenta-ink);}
#connect{--accent:var(--suit-diamond);--accent-ink:var(--orange-ink);}
.sec-head{position:relative;margin-bottom:clamp(32px,5vh,54px);z-index:2;}
.eyebrow{display:flex;align-items:center;flex-wrap:wrap;row-gap:6px;gap:13px;font-family:var(--mono);font-size:11px;letter-spacing:.2em;text-transform:uppercase;color:var(--cream-dim);margin-bottom:20px;}
.eyebrow .rule{flex:0 0 54px;border-top:1px solid var(--line);}
.ix-tab{display:inline-flex;align-items:center;gap:3px;background:var(--cream);color:var(--ink);border:2px solid var(--ink);border-radius:6px;
  padding:3px 6px;font-family:var(--mono);font-weight:700;font-size:10px;line-height:1;box-shadow:3px 3px 0 rgba(0,0,0,.5);transform:rotate(-3deg);}
.ix-tab .suit{width:9px;height:9px;}
.sec-head h2{font-family:var(--display);font-size:clamp(2.5rem,5.6vw,4.5rem);line-height:.98;letter-spacing:-.035em;text-transform:uppercase;font-weight:400;max-width:18ch;}
.sec-head h2 em{font-family:var(--serif);font-style:italic;font-weight:400;text-transform:none;letter-spacing:0;color:var(--accent);font-size:1.04em;}
.sec-head .lede{margin-top:16px;max-width:64ch;color:var(--cream-dim);font-size:1.02rem;}
.sec-count{position:absolute;right:0;bottom:6px;font-family:var(--mono);font-size:10px;letter-spacing:.18em;color:var(--cream-faint);}
.sec-mark{position:absolute;top:-46px;right:-30px;width:clamp(150px,20vw,250px);height:auto;color:var(--accent);opacity:.07;pointer-events:none;z-index:0;}
.cutline{display:flex;align-items:center;gap:14px;max-width:1180px;margin:0 auto;padding:0 clamp(18px,4vw,44px);}
.cutline::before,.cutline::after{content:"";flex:1;border-top:1.5px dashed var(--line);}
.cutline span{display:inline-flex;align-items:center;gap:12px;color:var(--cream-faint);}
.cutline .suit{width:11px;height:11px;}

/* ---------- marquee ---------- */
.marquee{position:relative;z-index:2;overflow:hidden;border-top:1px solid var(--line);border-bottom:1px solid var(--line);background:var(--table-2);}
.marquee-track{display:flex;width:max-content;animation:marq 38s linear infinite;}
.marquee-track span{display:inline-flex;align-items:center;gap:14px;padding:10px 28px;font-family:var(--mono);font-size:9.5px;letter-spacing:.34em;text-transform:uppercase;color:var(--cream-faint);white-space:nowrap;}
.marquee-track .suit{width:10px;height:10px;}
@keyframes marq{to{transform:translateX(-50%);}}

/* ---------- nav ---------- */
.nav{position:fixed;top:0;left:0;right:0;height:var(--nav-h);z-index:50;display:flex;align-items:center;
  background:rgba(25,25,25,.9);backdrop-filter:blur(10px);-webkit-backdrop-filter:blur(10px);border-bottom:1px solid var(--line);transition:box-shadow .3s ease;}
.nav.scrolled{box-shadow:0 14px 40px rgba(0,0,0,.55);}
.nav .wrap{display:flex;align-items:center;gap:14px;}
.brand{display:flex;align-items:center;gap:12px;flex:none;}
.brand .mini-card{position:relative;width:34px;aspect-ratio:5/7;flex:none;display:grid;place-items:center;background:var(--cream);color:var(--ink);
  border:2px solid var(--ink);border-radius:6px;font-family:var(--display);font-size:12px;box-shadow:3px 3px 0 rgba(0,0,0,.55);transform:rotate(-4deg);}
.brand .mini-card::after{content:"♠";position:absolute;right:2px;bottom:0;font-family:var(--sans);font-size:8px;line-height:1;color:var(--blue);}
.brand .b-name{display:block;font-weight:700;font-size:14.5px;letter-spacing:.01em;line-height:1.15;}
.brand .b-sub{display:block;font-family:var(--mono);font-size:8.5px;letter-spacing:.2em;text-transform:uppercase;color:var(--cream-faint);margin-top:2px;}
.nav-links{display:flex;gap:1px;margin-left:auto;align-items:center;}
.nav-links a{position:relative;font-family:var(--mono);font-size:10.5px;letter-spacing:.13em;text-transform:uppercase;color:var(--cream-dim);padding:9px 8px;transition:color .25s ease;}
.nav-links a::after{content:"";position:absolute;left:8px;right:8px;bottom:4px;height:2px;border-radius:2px;
  background:linear-gradient(90deg,var(--blue),var(--magenta),var(--orange),var(--green));transform:scaleX(0);transform-origin:left;transition:transform .35s var(--ease);}
.nav-links a:hover{color:var(--cream);}
.nav-links a.active{color:var(--cream);}
.nav-links a.active::after{transform:scaleX(1);}
.sound-btn{display:inline-flex;align-items:center;gap:7px;margin-left:8px;font-family:var(--mono);font-size:9.5px;letter-spacing:.12em;text-transform:uppercase;
  color:var(--cream-dim);border:1.5px solid var(--line);border-radius:999px;padding:7px 12px;transition:.25s ease;white-space:nowrap;}
.sound-btn svg{width:15px;height:15px;flex:none;}
.sound-btn .ic-off{display:none;}
.sound-btn.muted .ic-on{display:none;}
.sound-btn.muted .ic-off{display:block;}
.sound-btn:hover{color:var(--green);border-color:var(--green);}
.nav-cta{font-family:var(--mono);font-weight:700;font-size:10.5px;letter-spacing:.1em;text-transform:uppercase;border:2px solid var(--cream);border-radius:8px;
  padding:8px 14px;transition:.25s ease;white-space:nowrap;box-shadow:3px 3px 0 rgba(0,0,0,.5);}
.nav-cta:hover{background:var(--cream);color:var(--ink);transform:translate(-1px,-1px);}
.burger{display:none;width:44px;height:44px;position:relative;flex:none;}
.burger span{position:absolute;left:10px;right:10px;height:2px;background:var(--cream);border-radius:2px;transition:.3s ease;}
.burger span:nth-child(1){top:14px;}
.burger span:nth-child(2){top:21px;}
.burger span:nth-child(3){top:28px;}
.burger[aria-expanded="true"] span:nth-child(1){top:21px;transform:rotate(45deg);}
.burger[aria-expanded="true"] span:nth-child(2){opacity:0;}
.burger[aria-expanded="true"] span:nth-child(3){top:21px;transform:rotate(-45deg);}
#progress{position:absolute;left:0;right:0;bottom:-1px;height:3px;transform-origin:left;transform:scaleX(0);
  background:linear-gradient(90deg,var(--blue),var(--magenta),var(--orange),var(--green));}
.menu{position:fixed;inset:0;z-index:49;background:rgba(20,20,20,.98);display:flex;flex-direction:column;justify-content:center;
  padding:88px 22px 36px;opacity:0;pointer-events:none;transform:translateY(-8px);transition:.35s ease;overflow-y:auto;}
.menu.open{opacity:1;pointer-events:auto;transform:none;}
.menu a.m-link{display:flex;align-items:center;gap:14px;background:var(--cream);color:var(--ink);border:2px solid var(--ink);border-radius:10px;
  padding:11px 16px;margin-bottom:9px;font-family:var(--display);font-size:1.05rem;letter-spacing:.01em;text-transform:uppercase;
  box-shadow:4px 4px 0 rgba(0,0,0,.55);opacity:0;transform:translateY(14px) rotate(-1deg);transition:.4s var(--ease);}
.menu.open a.m-link{opacity:1;transform:none;}
.menu a.m-link:hover{background:#fff;}
.menu a.m-link .mono{font-family:var(--mono);font-size:9.5px;font-weight:700;color:var(--accent);letter-spacing:.08em;min-width:34px;}
.menu a.m-link .m-suit{margin-left:auto;color:var(--accent);}
.menu a.m-link .m-suit .suit{width:12px;height:12px;}
.menu .m-social{margin-top:22px;display:flex;gap:18px;flex-wrap:wrap;font-family:var(--mono);font-size:11px;}
.menu .m-social a{color:var(--cream-dim);text-decoration:none;border-bottom:1px dashed var(--line);padding-bottom:2px;}
.menu .m-social a:hover{color:var(--cream);border-color:var(--cream);}
body.menu-open{overflow:hidden;}

/* ---------- hero ---------- */
.hero{position:relative;min-height:94svh;display:flex;align-items:center;padding:calc(var(--nav-h) + clamp(28px,5vh,58px)) 0 54px;overflow:hidden;}
.hero .wrap{width:100%;}
.hero-grid{display:grid;grid-template-columns:1.04fr .96fr;gap:clamp(24px,4vw,54px);align-items:center;position:relative;z-index:2;}
.hero-copy{position:relative;z-index:3;}
.hero h1{font-family:var(--display);font-size:clamp(3.1rem,8.2vw,6.3rem);line-height:.87;letter-spacing:-.045em;text-transform:uppercase;font-weight:400;}
.hero h1 .l1,.hero h1 .l2{display:block;}
.hero h1 .dot{color:var(--green);display:inline-block;transform:translateY(-.02em);}
.hero h1 .dot .suit{width:.22em;height:.22em;display:block;}
.role{margin-top:20px;display:inline-block;font-family:var(--serif);font-style:italic;font-size:clamp(1.3rem,2.6vw,1.75rem);line-height:1.2;
  color:var(--cream);border-bottom:2px solid var(--green);padding-bottom:3px;min-height:1.35em;}
.caret{display:inline-block;width:.55em;height:2px;background:var(--green);margin-left:7px;vertical-align:middle;animation:blink 1.1s steps(1) infinite;}
@keyframes blink{50%{opacity:0;}}
.hero-sum{margin-top:22px;max-width:54ch;color:var(--cream-dim);font-size:1.03rem;}
.hero-sum strong{color:var(--cream);font-weight:600;}
.status-row{display:flex;flex-wrap:wrap;gap:10px;margin-top:22px;}
.status{display:inline-flex;align-items:center;gap:9px;font-family:var(--mono);font-size:10px;letter-spacing:.14em;text-transform:uppercase;
  color:var(--green);border:1.5px solid rgba(3,211,82,.45);border-radius:999px;padding:7px 14px;background:rgba(3,211,82,.06);}
.status i{width:7px;height:7px;border-radius:50%;background:var(--green);animation:pulse 2.2s ease infinite;}
.status.alt{color:var(--magenta);border-color:rgba(255,0,112,.45);background:rgba(255,0,112,.06);}
.status.alt i{background:var(--magenta);animation:pulse-m 2.2s ease infinite;}
@keyframes pulse{0%,100%{box-shadow:0 0 0 0 rgba(3,211,82,.45);}55%{box-shadow:0 0 0 7px rgba(3,211,82,0);}}
@keyframes pulse-m{0%,100%{box-shadow:0 0 0 0 rgba(255,0,112,.4);}55%{box-shadow:0 0 0 7px rgba(255,0,112,0);}}
.cta-row{display:flex;flex-wrap:wrap;gap:14px;margin-top:28px;}
.social-row{display:flex;flex-wrap:wrap;gap:8px 22px;margin-top:26px;}
.social-row a{display:inline-flex;align-items:center;gap:8px;font-family:var(--mono);font-size:11.5px;color:var(--cream-dim);transition:.25s ease;padding:4px 0;}
.social-row a svg{width:16px;height:16px;}
.social-row a:hover{color:var(--green);transform:translateY(-1px);}
.float-pip{position:absolute;color:var(--cream);opacity:.13;pointer-events:none;z-index:1;will-change:transform;}
.float-pip svg{width:100%;height:100%;animation:pipFloat var(--fd,9s) ease-in-out infinite alternate;animation-delay:var(--fdel,0s);}
@keyframes pipFloat{from{transform:translateY(-8px) rotate(-8deg);}to{transform:translateY(10px) rotate(9deg);}}
.scroll-cue{position:absolute;left:50%;bottom:12px;transform:translateX(-50%);display:flex;flex-direction:column;align-items:center;gap:4px;
  color:var(--cream-faint);font-family:var(--mono);font-size:9.5px;letter-spacing:.22em;text-transform:uppercase;z-index:3;}
.scroll-cue svg{width:14px;height:18px;animation:cue 2s ease infinite;}
@keyframes cue{0%,100%{transform:translateY(0);opacity:.45;}50%{transform:translateY(6px);opacity:1;}}

/* ---------- hero deck ---------- */
.deck-wrap{position:relative;z-index:2;}
.deck{position:relative;height:clamp(360px,40vw,470px);max-width:640px;margin:0 auto;--cw:clamp(106px,10.4vw,152px);animation:deckFloat 7s ease-in-out infinite alternate;}
@keyframes deckFloat{from{transform:translateY(-4px);}to{transform:translateY(5px);}}
.cardback{position:absolute;left:50%;top:50%;width:var(--cw);aspect-ratio:5/7;margin-left:calc(var(--cw)/-2);margin-top:calc(var(--cw)*.7/-2);
  border:2px solid var(--ink);border-radius:14px;background:repeating-linear-gradient(45deg,var(--cream) 0 5px,#d7d2c5 5px 10px);
  box-shadow:var(--shadow);z-index:1;}
.cardback::after{content:"";position:absolute;inset:7px;border:1px dashed rgba(25,25,25,.35);border-radius:8px;}
.cardback .cb-mono{position:absolute;left:50%;top:50%;transform:translate(-50%,-50%);width:34%;aspect-ratio:1;border-radius:50%;
  background:var(--cream);border:2px solid var(--ink);display:grid;place-items:center;font-family:var(--display);font-size:calc(var(--cw)*.13);color:var(--ink);}
.cardback.s1{transform:translate(-10px,16px) rotate(-7deg);}
.cardback.s2{transform:translate(9px,22px) rotate(5deg);}
.pcard{position:absolute;left:50%;top:50%;width:var(--cw);aspect-ratio:5/7;margin-left:calc(var(--cw)/-2);margin-top:calc(var(--cw)*.7/-2);
  display:block;background:var(--cream);color:var(--ink);border:2px solid var(--ink);border-radius:14px;box-shadow:0 16px 34px rgba(0,0,0,.5);
  transform:translate(0,0) rotate(0deg);opacity:0;z-index:var(--z,5);transition:transform .62s var(--ease),opacity .4s ease,box-shadow .35s ease;will-change:transform;}
.pcard::after{content:"";position:absolute;inset:6px;border:1px dashed rgba(25,25,25,.2);border-radius:9px;pointer-events:none;}
.deck.dealt .pcard{opacity:1;transform:translate(calc(var(--tx)*var(--cw)),calc(var(--ty)*var(--cw))) rotate(var(--rot));}
.pcard:hover,.pcard:focus-visible{transform:translate(calc(var(--tx)*var(--cw)),calc(var(--ty)*var(--cw) - 26px)) rotate(var(--rot)) scale(1.05);z-index:30 !important;box-shadow:0 30px 60px rgba(0,0,0,.6);}
.pcard .ix b{font-size:10px;}
.pcard .ix .suit{width:10px;height:10px;}
.pcard .face{position:absolute;inset:20px 14px 28px;display:block;}
.pip{position:absolute;left:var(--x);top:var(--y);width:calc(var(--cw)*.095*var(--s,1));height:calc(var(--cw)*.095*var(--s,1));
  transform:translate(-50%,-50%) rotate(var(--r,0deg));color:var(--suit);display:block;}
.pip svg{width:100%;height:100%;}
.orbit-art{position:absolute;left:50%;top:50%;width:calc(var(--cw)*.72);height:calc(var(--cw)*.72);transform:translate(-50%,-50%);color:var(--ink);opacity:.3;}
.orbit-art svg{width:100%;height:100%;}
.pcard-label{position:absolute;left:0;right:0;bottom:8px;text-align:center;font-family:var(--mono);font-size:calc(var(--cw)*.048);font-weight:700;
  letter-spacing:.16em;text-transform:uppercase;color:var(--ink-dim);z-index:2;}
.court{position:absolute;inset:0;display:grid;place-items:center;}
.court .cword{position:absolute;inset:0;display:flex;flex-direction:column;justify-content:space-between;align-items:center;padding:2px 0;
  font-family:var(--mono);font-weight:700;font-size:calc(var(--cw)*.052);letter-spacing:.28em;color:var(--ink);opacity:.22;}
.court b{font-family:var(--display);font-weight:400;font-size:calc(var(--cw)*.4);line-height:1;color:var(--suit);position:relative;z-index:2;}
.court .csuit{position:absolute;bottom:12%;left:50%;transform:translateX(-50%);width:calc(var(--cw)*.13);height:calc(var(--cw)*.13);color:var(--suit);z-index:2;}
.court .corbit{position:absolute;width:74%;height:auto;color:var(--ink);opacity:.3;}
.deck-ui{display:flex;align-items:center;justify-content:center;gap:16px;margin-top:2px;flex-wrap:wrap;}
#dealBtn{display:inline-flex;align-items:center;gap:9px;font-family:var(--mono);font-weight:700;font-size:10px;letter-spacing:.14em;text-transform:uppercase;
  color:var(--cream);border:1.5px solid var(--line);border-radius:999px;padding:9px 16px;transition:.25s ease;}
#dealBtn svg{width:14px;height:14px;}
#dealBtn:hover{color:var(--green);border-color:var(--green);transform:translateY(-1px);}
.deck-hint{font-family:var(--mono);font-size:9px;letter-spacing:.12em;text-transform:uppercase;color:var(--cream-faint);}
.deck-legend{margin-top:12px;text-align:center;font-family:var(--mono);font-size:8.5px;letter-spacing:.08em;color:var(--cream-faint);line-height:1.9;}
.deck-legend b{font-weight:700;}
.deck-legend .l-spade{color:var(--blue);} .deck-legend .l-heart{color:var(--magenta);}
.deck-legend .l-diamond{color:var(--orange);} .deck-legend .l-club{color:var(--green);}

/* ---------- uniform information cards ---------- */
.ucard{position:relative;width:var(--uc-w);aspect-ratio:5/7;display:flex;flex-direction:column;padding:46px 22px 22px;
  background:var(--cream);color:var(--ink);border:2px solid var(--ink);border-radius:16px;box-shadow:var(--shadow);overflow:hidden;container-type:inline-size;}
.ucard>.ix{border-radius:3px;}
.ucard .uc-kicker{display:flex;align-items:center;gap:10px;font-family:var(--mono);font-size:9px;font-weight:700;letter-spacing:.2em;text-transform:uppercase;color:var(--ink-faint);}
.ucard .uc-kicker::after{content:"";flex:1;border-top:1.5px dashed var(--line-ink);}
.uc-head{display:flex;align-items:flex-start;gap:14px;margin:14px 0 4px;}
.uc-head .uc-ic{flex:none;display:flex;align-items:center;color:var(--accent);margin-top:2px;}
.uc-head .uc-ic svg{width:30px;height:30px;}
.uc-head h3{font-family:var(--sans);font-weight:700;font-size:clamp(1.15rem,2.2vw,1.4rem);line-height:1.18;letter-spacing:-.02em;}
.uc-meta{font-family:var(--mono);font-size:9.5px;color:var(--ink-faint);letter-spacing:.06em;margin-top:5px;}
.ucard .slist{margin-top:12px;}
.ucard .slist li{font-size:14px;}
.ucard .tags{margin:14px 0 0;}
.uc-foot{margin-top:auto;padding-top:14px;}
.uc-mark{position:absolute;right:-4px;bottom:-34px;font-family:var(--display);font-size:8.5rem;line-height:1;color:transparent;
  -webkit-text-stroke:1.5px rgba(25,25,25,.09);pointer-events:none;z-index:0;}
.ucard>.uc-kicker,.ucard>.uc-head,.ucard>.slist,.ucard>.tags,.ucard>.uc-degree,.ucard>.uc-quote,.ucard>.skillicons,.ucard>.shield-row,.ucard>.uc-body{position:relative;z-index:2;}
.uc-quote{position:relative;margin:auto 0;padding-left:18px;border-left:4px solid var(--accent);font-family:var(--serif);font-style:italic;
  font-size:clamp(1.5rem,2.8vw,1.85rem);line-height:1.32;color:var(--ink);}
.uc-quote em{color:var(--accent-ink);}
.uc-quote .qmark{position:absolute;right:-4px;top:-30px;font-family:var(--display);font-size:4.6rem;line-height:1;color:var(--accent);opacity:.16;}
.uc-quote-note{margin-top:auto;font-family:var(--mono);font-size:9.5px;letter-spacing:.08em;color:var(--ink-faint);position:relative;z-index:2;}
.uc-body p{font-size:14px;line-height:1.6;color:var(--ink-dim);margin-bottom:12px;}
.uc-body p:last-child{margin-bottom:0;}
.uc-body p strong{color:var(--ink);font-weight:600;}
.uc-degree{margin:auto 0;position:relative;z-index:2;}
.uc-big{font-family:var(--display);font-size:clamp(2.4rem,4.5vw,3.2rem);line-height:1;letter-spacing:-.03em;color:var(--ink);}
.uc-degree h3{font-weight:700;font-size:1.2rem;line-height:1.25;margin-top:12px;letter-spacing:-.02em;}
.uc-school{color:var(--accent-ink);font-weight:600;font-size:13.5px;margin-top:6px;}
.uc-dates{font-family:var(--mono);font-size:10px;color:var(--ink-faint);letter-spacing:.08em;margin-top:10px;}
.uc-note{margin-top:auto;padding-top:12px;border-top:1.5px dashed var(--line-ink);font-family:var(--serif);font-style:italic;font-size:1.1rem;color:var(--ink-dim);position:relative;z-index:2;}
.copy-badge{border:1.5px dashed rgba(25,25,25,.32);border-radius:10px;padding:10px 13px;background:var(--paper);
  font-family:var(--mono);font-size:9.5px;letter-spacing:.05em;line-height:1.75;color:var(--ink-dim);}
.copy-badge b{color:var(--green-ink);font-weight:700;}
/* stack-card media */
.ucard .skillicons{display:block;width:100%;height:auto;border-radius:10px;margin:auto 0;}
.ucard .shield-row{display:flex;flex-wrap:wrap;align-items:center;gap:9px;margin:auto 0;}
.ucard .shield-row img{height:24px;width:auto;display:block;border-radius:3px;}

/* ---------- card decks ---------- */
.about-grid{display:flex;flex-wrap:wrap;gap:clamp(24px,3.4vw,44px);justify-content:center;align-items:flex-start;position:relative;z-index:2;}
.carddeck{width:var(--uc-w);margin:0 auto;position:relative;z-index:2;}
html.js .carddeck .cd-stack{position:relative;width:100%;aspect-ratio:5/7;outline:none;}
html.js .carddeck .ucard{position:absolute;inset:0;width:auto;height:auto;
  transform:translate(calc(var(--d,0)*8px),calc(var(--d,0)*10px)) rotate(calc(var(--d,0)*2deg));
  transition:transform .5s var(--ease),opacity .35s ease;will-change:transform;}
html.js [data-reveal]:not(.revealed) .carddeck .ucard{transform:translate(0,0) rotate(0deg);}
html.js .carddeck .ucard.leave{transform:translate(135%,-6%) rotate(17deg) !important;opacity:0;transition:transform .42s var(--ease),opacity .3s ease;}
html.js .carddeck .ucard.snap{transition:none !important;}
html.js .carddeck .ucard.is-top{cursor:pointer;}
html.js .carddeck .ucard.is-top:hover{transform:translate(0,-8px) rotate(-.4deg);box-shadow:12px 14px 0 rgba(0,0,0,.5);}
.cd-ui{display:none;align-items:center;justify-content:center;gap:14px;margin-top:42px;position:relative;z-index:50;}
html.js .cd-ui{display:flex;}
.cd-btn{width:42px;height:42px;border:2px solid var(--ink);background:var(--cream);color:var(--ink);border-radius:11px;display:grid;place-items:center;
  box-shadow:3px 3px 0 rgba(0,0,0,.5);transition:.22s var(--ease);}
.cd-btn svg{width:17px;height:17px;}
.cd-btn:hover{transform:translate(-1px,-1px);box-shadow:5px 5px 0 rgba(0,0,0,.5);background:#fff;}
.cd-btn:active{transform:translate(1px,1px);box-shadow:1px 1px 0 rgba(0,0,0,.5);}
.cd-count{font-family:var(--mono);font-weight:700;font-size:11px;letter-spacing:.16em;color:var(--cream-dim);min-width:74px;text-align:center;}
.cd-hint{display:none;margin-top:12px;text-align:center;font-family:var(--mono);font-size:9px;letter-spacing:.14em;text-transform:uppercase;color:var(--cream-faint);}
html.js .cd-hint{display:block;}
.stamp{position:absolute;top:14px;right:16px;transform:rotate(4deg);background:var(--ink);color:var(--green);border:2px solid var(--green);
  font-family:var(--mono);font-weight:700;font-size:9px;letter-spacing:.2em;text-transform:uppercase;padding:5px 11px;border-radius:999px;z-index:4;}

/* ---------- scoreboard minis (exploring) ---------- */
.mini-grid{display:grid;grid-template-columns:repeat(4,1fr);gap:18px;margin-top:34px;position:relative;z-index:2;}
.mini{width:100%;max-width:360px;margin:0 auto;background:var(--cream);color:var(--ink);border:2px solid var(--ink);border-radius:14px;box-shadow:var(--shadow);
  padding:18px 16px 14px;position:relative;aspect-ratio:5/7;container-type:inline-size;display:flex;flex-direction:column;text-align:center;}
.mini .ix{top:8px;left:9px;}
.mini .ix b{font-size:9px;}
.mini .ix .suit{width:8px;height:8px;}
.ring-wrap{position:relative;width:86px;height:86px;margin:0 auto 8px;}
.ring{width:100%;height:100%;overflow:visible;}
.ring .ring-track{fill:none;stroke:rgba(25,25,25,.14);stroke-width:6;}
.ring .ring-fill{fill:none;stroke:var(--accent);stroke-width:6;stroke-linecap:butt;stroke-dasharray:226.2;stroke-dashoffset:226.2;transition:stroke-dashoffset 1.5s var(--ease) .25s;}
.ring-num{position:absolute;inset:0;display:flex;align-items:baseline;justify-content:center;gap:1px;font-family:var(--display);font-size:19px;letter-spacing:-.03em;padding-top:29px;}
.ring-num i{font-style:normal;font-family:var(--mono);font-size:9px;color:var(--ink-faint);}
.mini h4{font-size:13px;font-weight:700;text-align:center;line-height:1.25;}
.mini .stack{font-family:var(--mono);font-size:8.5px;color:var(--ink-faint);text-align:center;margin-top:3px;letter-spacing:.02em;}
.mini .sub{font-family:var(--mono);font-size:9px;color:var(--ink-dim);text-align:center;margin-top:6px;}

/* ---------- shared list / tag bits ---------- */
.slist{list-style:none;display:grid;gap:8px;}
.slist li{position:relative;padding-left:22px;font-size:14.5px;color:var(--ink-dim);line-height:1.5;max-width:78ch;}
.slist li::before{content:"♦";position:absolute;left:0;top:0;color:var(--accent);font-size:.85em;line-height:1.8;}
.slist li strong{color:var(--ink);font-weight:600;}
.tags{display:flex;flex-wrap:wrap;gap:7px;}
.tag{font-family:var(--mono);font-size:9.5px;letter-spacing:.03em;border:1.5px dashed var(--line-ink);border-radius:999px;padding:4px 10px;color:var(--ink-dim);transition:.25s ease;}
.tag:hover{border-color:var(--accent);color:var(--accent-ink);transform:rotate(-1.2deg);}
.paper-link{display:inline-flex;align-items:center;gap:7px;font-family:var(--mono);font-size:11px;font-weight:700;color:var(--accent-ink);
  border-bottom:1.5px dashed var(--accent);padding-bottom:2px;transition:.25s ease;}
.paper-link svg{width:12px;height:13px;}
.paper-link:hover{transform:translateX(3px);border-bottom-style:solid;}
.live{display:inline-block;width:7px;height:7px;border-radius:50%;background:var(--green);margin-right:7px;animation:pulse 2.2s ease infinite;}

/* ---------- github stat figures (on the table) ---------- */
.stat-panel{max-width:940px;margin:0 auto;padding:15px 14px 13px;background:var(--table-2);border:1.5px dashed rgba(236,233,225,.32);border-radius:12px;position:relative;z-index:2;}
.stat-panel + .stat-panel,.stat-panel + .stat-trio,.stat-trio + .stat-panel{margin-top:22px;}
.fig-cap{font-family:var(--mono);font-size:9.5px;letter-spacing:.16em;text-transform:uppercase;color:var(--cream-dim);margin-bottom:10px;}
.fig-cap b{color:var(--hot);}
.stat-img{display:block;width:100%;height:auto;border-radius:8px;}
.snake-panel{max-width:880px;}
.snake-panel .stat-img{opacity:.92;}
.stat-fallback{display:none;font-family:var(--mono);font-size:10px;letter-spacing:.06em;color:var(--cream-faint);padding:8px 2px;}
.stat-panel.img-fail .stat-fallback{display:block;}
.stat-trio{display:grid;grid-template-columns:repeat(3,1fr);gap:18px;max-width:940px;margin:22px auto 0;position:relative;z-index:2;}
.stat-trio .stat-panel{margin:0;}

/* ---------- contact ---------- */
.contact-grid{display:grid;grid-template-columns:1fr 320px;gap:clamp(22px,3.4vw,32px);align-items:start;position:relative;z-index:2;}
.contact-links{display:grid;grid-template-columns:1fr 1fr;gap:14px;}
.c-link{display:flex;flex-direction:column;align-items:flex-start;gap:6px;padding:18px 20px;text-decoration:none;color:var(--ink);}
.c-link .icobox{flex:none;display:grid;place-items:center;color:var(--accent);}
.c-link .icobox svg{width:34px;height:34px;}
.c-link > span:not(.icobox){margin-top:auto;}
.c-link .c-kind{font-family:var(--mono);font-size:9px;letter-spacing:.2em;text-transform:uppercase;color:var(--ink-faint);display:block;}
.c-link .c-val{font-weight:700;font-size:clamp(.95rem,1.9vw,1.1rem);letter-spacing:-.02em;word-break:break-all;display:block;margin-top:3px;}
.c-link .go{align-self:flex-end;margin-top:10px;width:16px;height:16px;color:var(--ink-faint);flex:none;transition:.25s ease;}
.c-link:hover{transform:translateX(6px) rotate(-.4deg);}
.c-link:hover .go{color:var(--accent);}
.contact-side{padding:22px 20px 18px;text-align:center;}
.scatter{width:100%;height:auto;margin-bottom:6px;}
.contact-note{font-family:var(--serif);font-style:italic;font-size:1.15rem;line-height:1.35;color:var(--ink-dim);}

/* ---------- footer ---------- */
footer{padding:26px 0 38px;border-top:1.5px dashed var(--line);position:relative;z-index:2;}
.foot-row{display:flex;align-items:center;justify-content:space-between;gap:14px 24px;flex-wrap:wrap;font-family:var(--mono);font-size:10.5px;color:var(--cream-faint);}
.foot-row a{color:var(--cream-dim);display:inline-flex;align-items:center;gap:7px;}
.foot-row a:hover{color:var(--green);}
.foot-row svg{width:13px;height:13px;}
.foot-eq{font-style:italic;opacity:.7;}

/* ---------- toast + burst ---------- */
.link-toast{position:fixed;left:50%;bottom:22px;transform:translateX(-50%);z-index:70;background:var(--cream);color:var(--ink);border:2px solid var(--ink);
  border-radius:9px;font-family:var(--mono);font-size:11px;padding:11px 17px;opacity:0;pointer-events:none;transition:opacity .3s ease;
  max-width:min(90vw,520px);text-align:center;box-shadow:var(--shadow);}
.link-toast.show{opacity:1;}
.burst-pip{position:fixed;width:13px;height:13px;z-index:80;pointer-events:none;transform:translate(-50%,-50%);}
.burst-pip svg{width:100%;height:100%;}

/* ---------- reveal ---------- */
html.js [data-reveal]{opacity:0;transform:translateY(26px) rotate(calc(var(--rot,0deg) - 1.5deg));transition:opacity .7s ease,transform .85s var(--ease);transition-delay:var(--d,0s);}
html.js [data-reveal].revealed{opacity:1;transform:translateY(0) rotate(var(--rot,0deg));}

/* ---------- responsive ---------- */
@media (max-width:1100px){
  .nav-cta{display:none;}
  .nav-links a{padding:9px 6px;font-size:9.5px;}
  .sound-btn{margin-left:4px;padding:7px 9px;}
  #soundLabel{display:none;}
  .sec-mark{opacity:.05;}
  .mini-grid{grid-template-columns:repeat(2,1fr);}
}
@media (max-width:1024px){
  .hero-grid{grid-template-columns:1fr;gap:34px;}
  .hero{min-height:0;padding-bottom:64px;}
  .deck{height:420px;max-width:560px;--cw:clamp(108px,14vw,142px);}
  .contact-grid{grid-template-columns:1fr;}
  .contact-side{max-width:340px;margin:0 auto;}
  .sec-mark{display:none;}
  .float-pip{opacity:.09;}
}
@media (max-width:900px){
  .nav-links{display:none;}
  .sound-btn{margin-left:auto;}
  .burger{display:block;}
  .stat-trio{grid-template-columns:1fr;max-width:560px;}
  .scroll-cue{display:none;}
}
@media (max-width:760px){
  .deck{display:flex;gap:12px;height:auto;max-width:none;overflow-x:auto;overflow-y:hidden;padding:8px 4px 16px;animation:none;
    scroll-snap-type:x mandatory;scrollbar-width:none;-webkit-overflow-scrolling:touch;}
  .deck::-webkit-scrollbar{display:none;}
  .cardback{display:none;}
  .pcard{position:relative;left:auto;top:auto;margin:0;flex:0 0 126px;width:126px;opacity:1;transform:none !important;
    scroll-snap-align:center;transition:transform .3s var(--ease),box-shadow .3s ease;}
  .pcard:hover,.pcard:focus-visible{transform:translateY(-8px) !important;}
  .pcard-label{font-size:7px;}
  #dealBtn{display:none;}
  .deck-hint{display:block;}
  .deck-ui{margin-top:0;}
  .deck-legend{display:none;}
  .hero h1{font-size:clamp(2.9rem,13vw,4.6rem);}
  .marquee-track span{padding:9px 20px;font-size:8.5px;}
}
@media (max-width:600px){
  :root{--uc-w:100%;}
  body{font-size:15.5px;}
  .ucard{padding:46px 16px 18px;border-radius:14px;}
  .ucard .slist li{font-size:13.5px;}
  .uc-head{gap:12px;}
  .eyebrow .rule{display:none;}
  .sec-count{display:none;}
  .status{font-size:9px;letter-spacing:.1em;}
  .mini-grid{grid-template-columns:1fr;}
  .brand .b-sub{display:none;}
  .sec-head h2{font-size:clamp(2.2rem,10vw,3rem);}
  .float-pip{display:none;}
  .td-sphere,.td-atom{opacity:.1;}
  .stamp{position:static;display:inline-block;margin:0 0 10px;transform:rotate(-2deg);}
}
@media (max-width:400px){
  .ucard .slist li{font-size:13px;}
  .ucard .tag{font-size:9px;padding:3px 8px;}
  .uc-head h3{font-size:1.08rem;}
}
/* ---------- uniform card scaling (container queries) ----------
   Every card is a 5:7 playing card; 1cqw = 1% of the card's own
   width, so each card composes identically on laptop and phone. */
.ucard > .ix:not(.br){top:2.5cqw;left:2.73cqw;}
.ucard .ix b{font-size:2.5cqw;}
.ucard .ix .suit{width:2.5cqw;height:2.5cqw;}
.ucard .uc-kicker{font-size:2.05cqw;gap:2.27cqw;}
.uc-head{margin:3.18cqw 0 .9cqw;gap:3.18cqw;}
.uc-head .uc-ic svg{width:6.8cqw;height:6.8cqw;}
.uc-head h3{font-size:3.75cqw;}
.uc-meta{font-size:2.16cqw;margin-top:1.14cqw;}
.ucard .slist{margin:auto 0;gap:1.82cqw;padding:1cqw 0;}
.ucard .slist li{font-size:3.18cqw;padding-left:5cqw;}
.ucard .tags{margin-top:3.18cqw;}
.tags{gap:1.6cqw;}
.tag{font-size:2.16cqw;padding:.9cqw 2.27cqw;}
.uc-foot{padding-top:3.18cqw;}
.paper-link{font-size:2.5cqw;}
.paper-link svg{width:2.73cqw;height:2.95cqw;}
.uc-quote{font-size:6.7cqw;padding-left:4.1cqw;border-left-width:.9cqw;}
.uc-quote .qmark{font-size:16.7cqw;top:-6.8cqw;right:-.9cqw;}
.uc-quote-note{font-size:2.16cqw;}
.uc-body p{font-size:3.18cqw;margin-bottom:2.73cqw;}
.uc-big{font-size:11.6cqw;}
.uc-degree h3{font-size:4.36cqw;margin-top:2.73cqw;}
.uc-school{font-size:3.07cqw;margin-top:1.36cqw;}
.uc-dates{font-size:2.27cqw;margin-top:2.27cqw;}
.uc-note{font-size:4cqw;padding-top:2.73cqw;}
.uc-mark{font-size:30.9cqw;bottom:-7.7cqw;right:-.9cqw;}
.copy-badge{font-size:2.16cqw;padding:2.27cqw 2.95cqw;border-radius:2.27cqw;}
.stamp{font-size:2.05cqw;padding:1.14cqw 2.5cqw;}
/* scoreboard minis */
.mini .ix{top:2.27cqw;left:2.55cqw;}
.mini .ix b{font-size:2.55cqw;}
.mini .ix .suit{width:2.27cqw;height:2.27cqw;}
.ring-wrap{width:24.4cqw;height:24.4cqw;margin:auto auto 2.27cqw;}
.ring-num{align-items:center;justify-content:center;padding-top:0;gap:.3cqw;font-size:5.4cqw;}
.ring-num i{font-size:2.55cqw;}
.mini h4{font-size:3.7cqw;margin-top:auto;}
.mini .stack{font-size:2.4cqw;margin-top:.85cqw;}
.mini .sub{font-size:2.55cqw;margin-top:1.7cqw;margin-bottom:auto;}
/* contact cards */
.c-link .icobox svg{width:9.4cqw;height:9.4cqw;}
.c-link .c-kind{font-size:2.48cqw;}
.c-link .c-val{font-size:4.85cqw;}
.c-link .go{width:4.4cqw;height:4.4cqw;}
.contact-note{font-size:5.75cqw;}
@media (max-width:480px){
  .contact-links{grid-template-columns:1fr;}
}
@media (prefers-reduced-motion:reduce){
  html{scroll-behavior:auto;}
  *,*::before,*::after{animation-duration:.001s !important;animation-iteration-count:1 !important;transition-duration:.001s !important;}
  html.js [data-reveal]{opacity:1;transform:translateY(0) rotate(var(--rot,0deg));}
  html.js [data-reveal]:not(.revealed) .carddeck .ucard{transform:none;}
  .marquee-track{animation:none;}
  .deck{animation:none;}
  .float-pip svg{animation:none;}
  .caret{animation:none;}
}
</style>
</head>
<body>

<!-- shared defs: suits + line icons -->
<svg class="defs" aria-hidden="true" style="position:absolute;width:0;height:0;overflow:hidden">
  <defs>
    <symbol id="s-spade" viewBox="0 0 24 24"><path d="M12 2C8.6 6.4 5 8.4 5 12.1A3.9 3.9 0 0 0 11 15.4V18H8.4v2h7.2v-2H13v-2.6a3.9 3.9 0 0 0 6-3.3C19 8.4 15.4 6.4 12 2Z" fill="currentColor"/></symbol>
    <symbol id="s-heart" viewBox="0 0 24 24"><path d="M12 21C6 16.5 3 13.4 3 9.7 3 7 5 5 7.6 5c1.8 0 3.4 1 4.4 2.6C13 6 14.6 5 16.4 5 19 5 21 7 21 9.7c0 3.7-3 6.8-9 11.3Z" fill="currentColor"/></symbol>
    <symbol id="s-diamond" viewBox="0 0 24 24"><path d="M12 2 21 12 12 22 3 12Z" fill="currentColor"/></symbol>
    <symbol id="s-club" viewBox="0 0 24 24"><circle cx="12" cy="6.6" r="4.1" fill="currentColor"/><circle cx="7.1" cy="13.2" r="4.1" fill="currentColor"/><circle cx="16.9" cy="13.2" r="4.1" fill="currentColor"/><path d="M10.6 13.6h2.8l1.2 8.4H9.4Z" fill="currentColor"/></symbol>
    <symbol id="d-pin" viewBox="0 0 40 48"><path d="M20 4C11 4 5 11 5 19c0 10 15 25 15 25s15-15 15-25C35 11 29 4 20 4Z" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linejoin="round"/><circle cx="20" cy="19" r="5" fill="none" stroke="currentColor" stroke-width="2.2"/></symbol>
    <symbol id="d-cap" viewBox="0 0 48 40"><path d="M4 16 24 8l20 8-20 8Z" fill="none" stroke="currentColor" stroke-width="2.3" stroke-linejoin="round"/><path d="M12 21v9c0 4 24 4 24 0v-9M44 16v11" fill="none" stroke="currentColor" stroke-width="2.3" stroke-linecap="round"/></symbol>
    <symbol id="d-mail" viewBox="0 0 48 40"><rect x="4" y="7" width="40" height="27" rx="4" fill="none" stroke="currentColor" stroke-width="2.3"/><path d="M6 10l18 14L42 10" fill="none" stroke="currentColor" stroke-width="2.3" stroke-linecap="round" stroke-linejoin="round"/></symbol>
    <symbol id="d-git" viewBox="0 0 48 48"><g transform="scale(3)"><path d="M8 0C3.58 0 0 3.58 0 8c0 3.54 2.29 6.53 5.47 7.59.4.07.55-.17.55-.38 0-.19-.01-.82-.01-1.49-2.01.37-2.53-.49-2.69-.94-.09-.23-.48-.94-.82-1.13-.28-.15-.68-.52-.01-.53.63-.01 1.08.58 1.23.82.72 1.21 1.87.87 2.33.66.07-.52.28-.87.51-1.07-1.78-.2-3.64-.89-3.64-3.95 0-.87.31-1.59.82-2.15-.08-.2-.36-1.02.08-2.12 0 0 .67-.21 2.2.82.64-.18 1.32-.27 2-.27s1.36.09 2 .27c1.53-1.04 2.2-.82 2.2-.82.44 1.1.16 1.92.08 2.12.51.56.82 1.27.82 2.15 0 3.07-1.87 3.75-3.65 3.95.29.25.54.73.54 1.48 0 1.07-.01 1.93-.01 2.2 0 .21.15.46.55.38A8.01 8.01 0 0 0 16 8c0-4.42-3.58-8-8-8Z" fill="currentColor"/></g></symbol>
    <symbol id="d-in" viewBox="0 0 48 48"><rect x="5" y="5" width="38" height="38" rx="7" fill="none" stroke="currentColor" stroke-width="2.3"/><path d="M15 21v13M15 14.5v.5M23 34V21m0 5c0-6 10-6 10 0v8" fill="none" stroke="currentColor" stroke-width="2.6" stroke-linecap="round"/></symbol>
    <symbol id="d-ext" viewBox="0 0 32 32"><path d="M9 23 23 9M13 9h10v10" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round"/></symbol>
    <symbol id="d-down" viewBox="0 0 24 30"><path d="M12 3v22M4 17l8 8 8-8" fill="none" stroke="currentColor" stroke-width="2.3" stroke-linecap="round" stroke-linejoin="round"/></symbol>
    <symbol id="d-up" viewBox="0 0 24 30"><path d="M12 27V5M4 13l8-8 8 8" fill="none" stroke="currentColor" stroke-width="2.3" stroke-linecap="round" stroke-linejoin="round"/></symbol>
    <symbol id="d-chev-l" viewBox="0 0 24 24"><path d="M15 4 7 12l8 8" fill="none" stroke="currentColor" stroke-width="2.6" stroke-linecap="round" stroke-linejoin="round"/></symbol>
    <symbol id="d-chev-r" viewBox="0 0 24 24"><path d="M9 4l8 8-8 8" fill="none" stroke="currentColor" stroke-width="2.6" stroke-linecap="round" stroke-linejoin="round"/></symbol>
    <symbol id="d-replay" viewBox="0 0 22 22"><path d="M4 11a7 7 0 1 1 2 5M4 11V5.5M4 11h5.5" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/></symbol>
    <symbol id="d-flask" viewBox="0 0 48 52"><path d="M19 5h10M21 5v14L8 42c-2 4 1 7 5 7h22c4 0 7-3 5-7L27 19V5" fill="none" stroke="currentColor" stroke-width="2.3" stroke-linecap="round" stroke-linejoin="round"/><path d="M14 34h20" fill="none" stroke="currentColor" stroke-width="2.1" stroke-linecap="round"/><circle cx="21" cy="40" r="1.8" fill="currentColor"/><circle cx="28" cy="43" r="1.4" fill="currentColor"/></symbol>
    <symbol id="d-shield" viewBox="0 0 60 76"><path d="M30 5 54 13v21c0 18-10 28-24 36C16 62 6 52 6 34V13Z" fill="none" stroke="currentColor" stroke-width="2.6" stroke-linejoin="round"/><path d="M19 37l8 8 15-18" fill="none" stroke="currentColor" stroke-width="2.6" stroke-linecap="round" stroke-linejoin="round"/></symbol>
    <symbol id="d-news" viewBox="0 0 52 44"><path d="M5 6h28v30H9a4 4 0 0 1-4-4Z" fill="none" stroke="currentColor" stroke-width="2.3" stroke-linejoin="round"/><path d="M33 12h9a3 3 0 0 1 3 3v15a6 6 0 0 1-6 6h-6" fill="none" stroke="currentColor" stroke-width="2.3" stroke-linecap="round"/><path d="M11 13h16M11 19h16M11 25h11M11 30h8" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" opacity=".8"/></symbol>
    <symbol id="d-sprout" viewBox="0 0 68 76"><path d="M16 52h36l-5 18H21Z" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linejoin="round"/><path d="M13 45h42v7H13Z" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linejoin="round"/><path d="M34 45C34 33 34 25 34 16" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round"/><path d="M34 28C24 26 17 18 17 8c10 2 17 9 17 20Z" fill="none" stroke="currentColor" stroke-width="2.3" stroke-linejoin="round"/><path d="M34 23c10-2 17-10 17-20-10 2-17 9-17 20Z" fill="none" stroke="currentColor" stroke-width="2.3" stroke-linejoin="round"/></symbol>
    <symbol id="d-book" viewBox="0 0 92 72"><path d="M46 14C36 6 18 6 8 10v50c10-4 28-4 38 4 10-8 28-8 38-4V10c-10-4-28-4-38 4Z" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linejoin="round"/><path d="M46 14v50M16 22c8-2 16-2 22 2M16 32c8-2 16-2 22 2M16 42c8-2 16-2 22 2M54 24c6-4 14-4 22-2M54 34c6-4 14-4 22-2M54 44c6-4 14-4 22-2" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" opacity=".75"/></symbol>
    <symbol id="d-brain" viewBox="0 0 48 48"><path d="M22 6C17 3 11 5 10 10c-5 1-7 7-3 10-4 4-2 10 2 11 0 5 5 9 10 7 2 4 8 4 11 1 5 2 10-1 10-6 4-3 5-10 1-13 3-5 0-11-5-11-3-5-10-6-14-3Z" fill="none" stroke="currentColor" stroke-width="2.3" stroke-linejoin="round"/><path d="M23 6.5c-1.6 7-1.6 22 .4 30.5" fill="none" stroke="currentColor" stroke-width="1.9" stroke-linecap="round"/><path d="M11 17c4-1.5 6.5 1 5.5 5m-5.5 3c3.5-1 6.5 1.5 5.5 5.5M30 15c4-1 7 1.5 6 5.5m-5 4.5c3.5-.5 6 2 5 5.5" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" opacity=".85"/></symbol>
    <symbol id="d-rosette" viewBox="0 0 44 56"><circle cx="22" cy="20" r="15" fill="none" stroke="currentColor" stroke-width="2.2"/><circle cx="22" cy="20" r="18.5" fill="none" stroke="currentColor" stroke-width="1.6" stroke-dasharray="3 4"/><circle cx="22" cy="20" r="7" fill="none" stroke="currentColor" stroke-width="1.8"/><path d="M14 33 8 52l9-5 5 8 6-19" fill="none" stroke="currentColor" stroke-width="2.1" stroke-linejoin="round"/></symbol>
    <symbol id="d-target" viewBox="0 0 100 100"><circle cx="50" cy="50" r="42" fill="none" stroke="currentColor" stroke-width="2.4"/><circle cx="50" cy="50" r="29" fill="none" stroke="currentColor" stroke-width="2"/><circle cx="50" cy="50" r="16" fill="none" stroke="currentColor" stroke-width="2"/><circle cx="50" cy="50" r="4.5" fill="currentColor"/><path d="M14 32a42 42 0 0 1 14-16M86 68a42 42 0 0 1-14 16" fill="none" stroke="currentColor" stroke-width="1.4" opacity=".6"/></symbol>
    <symbol id="d-code" viewBox="0 0 48 40"><path d="M15 8 4 20l11 12M33 8l11 12-11 12M27.5 5l-7 30" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"/></symbol>
    <symbol id="d-face" viewBox="0 0 80 60"><circle cx="52" cy="30" r="20" fill="none" stroke="currentColor" stroke-width="2.4"/><circle cx="45" cy="25" r="1.8" fill="currentColor"/><circle cx="59" cy="25" r="1.8" fill="currentColor"/><path d="M44 36c4 5 12 5 16 0" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round"/><path d="M4 18h16M4 30h12M4 42h16" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round"/></symbol>
  </defs>
</svg>

<!-- the table -->
<div class="table-decor" aria-hidden="true">
  <div class="td-grid"></div>
  <div class="td-checker"></div>
  <div class="td-stripes"></div>
  <svg class="td-sphere" viewBox="0 0 320 320" fill="none" stroke="currentColor" stroke-width="1">
    <circle cx="160" cy="160" r="120"/><circle cx="160" cy="160" r="120" stroke-dasharray="3 7"/>
    <ellipse cx="160" cy="160" rx="120" ry="44"/><ellipse cx="160" cy="160" rx="120" ry="44" transform="rotate(60 160 160)"/>
    <ellipse cx="160" cy="160" rx="120" ry="44" transform="rotate(120 160 160)"/>
    <ellipse cx="160" cy="160" rx="44" ry="120"/><ellipse cx="160" cy="160" rx="44" ry="120" transform="rotate(60 160 160)"/>
  </svg>
  <svg class="td-atom" viewBox="0 0 300 300" fill="none" stroke="currentColor" stroke-width="1.4">
    <ellipse cx="150" cy="150" rx="130" ry="48"/><ellipse cx="150" cy="150" rx="130" ry="48" transform="rotate(60 150 150)"/>
    <ellipse cx="150" cy="150" rx="130" ry="48" transform="rotate(120 150 150)"/>
    <circle cx="150" cy="150" r="5" fill="currentColor" stroke="none"/>
    <circle cx="276" cy="118" r="4" fill="currentColor" stroke="none"/><circle cx="62" cy="230" r="4" fill="currentColor" stroke="none"/>
  </svg>
  <div class="td-vignette"></div>
</div>

<!-- ================= NAV ================= -->
<header class="nav" id="navbar">
  <div class="wrap">
    <a class="brand" href="#top" aria-label="Shouvik Baidya — back to top">
      <span class="mini-card" aria-hidden="true">SB</span>
      <span><span class="b-name">Shouvik Baidya</span><span class="b-sub">readme · dealt as cards</span></span>
    </a>
    <nav class="nav-links" aria-label="Sections">
      <a href="#about" data-nav="about">About</a>
      <a href="#now" data-nav="now">Now</a>
      <a href="#exploring" data-nav="exploring">Exploring</a>
      <a href="#projects" data-nav="projects">Projects</a>
      <a href="#stats" data-nav="stats">Stats</a>
      <a href="#stack" data-nav="stack">Stack</a>
      <a href="#connect" data-nav="connect">Connect</a>
    </nav>
    <button class="sound-btn" id="soundBtn" aria-pressed="true" aria-label="Mute interface sounds" title="Interface sounds">
      <svg viewBox="0 0 24 24" aria-hidden="true" fill="none" stroke="currentColor" stroke-width="1.9" stroke-linecap="round" stroke-linejoin="round">
        <path d="M4 9.5v5h3.5L12 18V6L7.5 9.5Z"/>
        <g class="ic-on"><path d="M15.5 9.5c1.6 1.6 1.6 3.4 0 5M18 7.5c2.8 2.8 2.8 6.2 0 9"/></g>
        <g class="ic-off"><path d="M15.5 9.5l5 5M20.5 9.5l-5 5"/></g>
      </svg>
      <span id="soundLabel">sfx on</span>
    </button>
    <a class="nav-cta" href="mailto:ai.shouvik.baidya@gmail.com">Say hello</a>
    <button class="burger" id="burger" aria-expanded="false" aria-controls="menu" aria-label="Open menu"><span></span><span></span><span></span></button>
  </div>
  <div id="progress" aria-hidden="true"></div>
</header>

<div class="menu" id="menu" aria-hidden="true">
  <a class="m-link" href="#about" style="--accent:var(--suit-spade);transition-delay:.04s"><span class="mono">A</span>About<span class="m-suit"><svg class="suit" aria-hidden="true"><use href="#s-spade"/></svg></span></a>
  <a class="m-link" href="#now" style="--accent:var(--suit-heart);transition-delay:.08s"><span class="mono">K</span>What I'm up to<span class="m-suit"><svg class="suit" aria-hidden="true"><use href="#s-heart"/></svg></span></a>
  <a class="m-link" href="#exploring" style="--accent:var(--suit-diamond);transition-delay:.12s"><span class="mono">Q</span>Exploring<span class="m-suit"><svg class="suit" aria-hidden="true"><use href="#s-diamond"/></svg></span></a>
  <a class="m-link" href="#projects" style="--accent:var(--suit-club);transition-delay:.16s"><span class="mono">J</span>Projects<span class="m-suit"><svg class="suit" aria-hidden="true"><use href="#s-club"/></svg></span></a>
  <a class="m-link" href="#stats" style="--accent:var(--suit-spade);transition-delay:.2s"><span class="mono">10</span>Stats<span class="m-suit"><svg class="suit" aria-hidden="true"><use href="#s-spade"/></svg></span></a>
  <a class="m-link" href="#stack" style="--accent:var(--suit-heart);transition-delay:.24s"><span class="mono">9</span>Stack<span class="m-suit"><svg class="suit" aria-hidden="true"><use href="#s-heart"/></svg></span></a>
  <a class="m-link" href="#connect" style="--accent:var(--suit-diamond);transition-delay:.28s"><span class="mono">A</span>Connect<span class="m-suit"><svg class="suit" aria-hidden="true"><use href="#s-diamond"/></svg></span></a>
  <div class="m-social">
    <a href="https://www.linkedin.com/in/shouvik-baidya-388943243" target="_blank" rel="noopener">LinkedIn ↗</a>
    <a href="https://github.com/Baidya1483" target="_blank" rel="noopener">GitHub ↗</a>
    <a href="mailto:ai.shouvik.baidya@gmail.com">Email ↗</a>
  </div>
</div>

<main>
<!-- ================= HERO ================= -->
<section class="hero" id="top">
  <span class="float-pip" data-plx="0.09" data-r="-6" style="top:11%;left:3.5%;width:30px;height:30px;color:var(--blue);--fd:9s"><svg aria-hidden="true"><use href="#s-spade"/></svg></span>
  <span class="float-pip" data-plx="0.06" data-r="5" style="top:23%;right:5%;width:23px;height:23px;color:var(--magenta);--fd:11s;--fdel:.6s"><svg aria-hidden="true"><use href="#s-heart"/></svg></span>
  <span class="float-pip" data-plx="0.12" data-r="-4" style="bottom:26%;left:5%;width:26px;height:26px;color:var(--orange);--fd:8s;--fdel:1.1s"><svg aria-hidden="true"><use href="#s-diamond"/></svg></span>
  <span class="float-pip" data-plx="0.07" data-r="7" style="bottom:13%;right:9%;width:21px;height:21px;color:var(--green);--fd:10s;--fdel:.3s"><svg aria-hidden="true"><use href="#s-club"/></svg></span>

  <div class="wrap">
    <div class="hero-grid">
      <div class="hero-copy">
        <p class="eyebrow" data-reveal><span class="ix-tab"><b>SB</b><svg class="suit" aria-hidden="true"><use href="#s-spade"/></svg></span><span class="rule"></span>github profile · kolkata, india</p>
        <h1 data-reveal style="--d:.05s"><span class="l1">Shouvik</span><span class="l2">Baidya<span class="dot" aria-hidden="true"><svg class="suit"><use href="#s-club"/></svg></span></span></h1>
        <p class="role" data-reveal style="--d:.11s"><span id="typer">Aspiring Data Scientist</span><span class="caret" aria-hidden="true"></span></p>
        <p class="hero-sum" data-reveal style="--d:.17s">Turning coffee into models and data into decisions — one gradient descent at a time. I live where <strong>machine learning meets real-world impact</strong>, from fine-tuning LLMs to making black-box models <strong>explainable</strong>.</p>
        <div class="status-row" data-reveal style="--d:.23s">
          <span class="status"><i></i>open to research &amp; collaborations</span>
          <span class="status alt"><i></i>focus · GenAI · NLP · XAI</span>
        </div>
        <div class="cta-row" data-reveal style="--d:.29s">
          <a class="btn primary" href="#projects">Featured projects <svg aria-hidden="true"><use href="#d-down"/></svg></a>
          <a class="btn" href="#connect">Let's connect</a>
        </div>
        <div class="social-row" data-reveal style="--d:.35s">
          <a href="https://github.com/Baidya1483" target="_blank" rel="noopener"><svg aria-hidden="true"><use href="#d-git"/></svg>GitHub · Baidya1483</a>
          <a href="https://www.linkedin.com/in/shouvik-baidya-388943243" target="_blank" rel="noopener"><svg aria-hidden="true"><use href="#d-in"/></svg>LinkedIn</a>
          <a href="mailto:ai.shouvik.baidya@gmail.com"><svg aria-hidden="true"><use href="#d-mail"/></svg>Email</a>
        </div>
      </div>

      <div class="deck-wrap" data-reveal style="--d:.2s">
        <div class="deck" id="deck" aria-label="Profile deck — choose a card to jump to a section">
          <div class="cardback s2" aria-hidden="true"><span class="cb-mono">SB</span></div>
          <div class="cardback s1" aria-hidden="true"><span class="cb-mono">SB</span></div>
        </div>
        <noscript><p class="deck-hint" style="text-align:center">enable JavaScript to deal the deck</p></noscript>
        <div class="deck-ui">
          <button id="dealBtn" type="button"><svg aria-hidden="true"><use href="#d-replay"/></svg>shuffle &amp; deal</button>
          <span class="deck-hint">tap a card to jump</span>
        </div>
        <p class="deck-legend" aria-hidden="true">
          <b class="l-spade">A♠</b> about · <b class="l-heart">K♥</b> now · <b class="l-diamond">Q♦</b> exploring · <b class="l-club">J♣</b> projects<br>
          <b class="l-spade">10♠</b> stats · <b class="l-heart">9♥</b> stack · <b class="l-diamond">A♦</b> connect
        </p>
      </div>
    </div>
  </div>
  <a class="scroll-cue" href="#about">scroll<svg aria-hidden="true"><use href="#d-down"/></svg></a>
</section>

<div class="marquee" aria-hidden="true">
  <div class="marquee-track">
    <span><svg class="suit" style="color:var(--blue)"><use href="#s-spade"/></svg>brew</span>
    <span><svg class="suit" style="color:var(--magenta)"><use href="#s-heart"/></svg>train</span>
    <span><svg class="suit" style="color:var(--orange)"><use href="#s-diamond"/></svg>explain</span>
    <span><svg class="suit" style="color:var(--green)"><use href="#s-club"/></svg>ship</span>
    <span><svg class="suit" style="color:var(--blue)"><use href="#s-spade"/></svg>brew</span>
    <span><svg class="suit" style="color:var(--magenta)"><use href="#s-heart"/></svg>train</span>
    <span><svg class="suit" style="color:var(--orange)"><use href="#s-diamond"/></svg>explain</span>
    <span><svg class="suit" style="color:var(--green)"><use href="#s-club"/></svg>ship</span>
  </div>
</div>

<!-- ================= ABOUT — hey there ================= -->
<section id="about">
  <svg class="sec-mark" viewBox="0 0 24 24" aria-hidden="true"><use href="#s-spade"/></svg>
  <div class="wrap">
    <div class="sec-head" data-reveal>
      <p class="eyebrow"><span class="ix-tab"><b>A</b><svg class="suit" style="color:var(--suit-spade)" aria-hidden="true"><use href="#s-spade"/></svg></span><span class="rule"></span>01 · hey there</p>
      <h2>Hey there! <em>the working principle.</em></h2>
      <p class="lede">One player, one deck — four cards, dealt one by one.</p>
      <span class="sec-count">01 / 07</span>
    </div>
    <div class="about-grid">
      <div class="carddeck" data-deck data-reveal aria-label="About deck — principle, education, focus and 2026 goals" style="--d:.08s">
        <div class="cd-stack" tabindex="0" role="group" aria-roledescription="card deck">
          <article class="ucard framed" aria-label="Card 1 — the working principle">
            <span class="ix"><b>A</b><svg class="suit" style="color:var(--suit-spade)" aria-hidden="true"><use href="#s-spade"/></svg></span>
            <p class="uc-kicker">01 · hey there</p>
            <blockquote class="uc-quote">Turning coffee into models and data into decisions — <em>one gradient descent at a time.</em><span class="qmark" aria-hidden="true">"</span></blockquote>
            <p class="uc-quote-note">the working principle, kept on the top card ♠</p>
          </article>
          <article class="ucard framed" aria-label="Card 2 — education">
            <span class="ix"><b>2</b><svg class="suit" style="color:var(--suit-spade)" aria-hidden="true"><use href="#s-spade"/></svg></span>
            <p class="uc-kicker">02 · education</p>
            <div class="uc-degree">
              <p class="uc-big">B.Tech</p>
              <h3>Computer Science &amp; Business Systems</h3>
              <p class="uc-school">Techno International New Town, Kolkata, India</p>
              <p class="uc-dates">the home table</p>
            </div>
            <p class="uc-note">where code met economics and strategy.</p>
            <span class="uc-mark" aria-hidden="true">2</span>
          </article>
          <article class="ucard framed" aria-label="Card 3 — where I live">
            <span class="ix"><b>3</b><svg class="suit" style="color:var(--suit-spade)" aria-hidden="true"><use href="#s-spade"/></svg></span>
            <p class="uc-kicker">03 · where I live</p>
            <div class="uc-body">
              <p>I live where <strong>machine learning meets real-world impact</strong> — from fine-tuning LLMs to making black-box models <em>explainable</em>.</p>
              <p>Not just accuracy — <strong>models you can interrogate</strong>, decisions you can defend, and pipelines that survive the real world.</p>
            </div>
            <p class="uc-note">accuracy is the entry fee — trust is the prize.</p>
            <span class="uc-mark" aria-hidden="true">3</span>
          </article>
          <article class="ucard framed" aria-label="Card 4 — 2026 goals">
            <span class="ix"><b>4</b><svg class="suit" style="color:var(--suit-spade)" aria-hidden="true"><use href="#s-spade"/></svg></span>
            <p class="uc-kicker">04 · 2026 goals</p>
            <ul class="slist">
              <li>Publish <strong>more research</strong> — the second paper is already drafting itself.</li>
              <li>Contribute to <strong>open source</strong> — give back to the repos that taught me.</li>
              <li>Master <strong>multimodal AI</strong> — text, audio and video in one model.</li>
            </ul>
            <span class="uc-mark" aria-hidden="true">4</span>
          </article>
        </div>
        <div class="cd-ui">
          <button class="cd-btn cd-prev" type="button" aria-label="Previous card"><svg aria-hidden="true"><use href="#d-chev-l"/></svg></button>
          <span class="cd-count">01 / 04</span>
          <button class="cd-btn cd-next" type="button" aria-label="Next card"><svg aria-hidden="true"><use href="#d-chev-r"/></svg></button>
        </div>
        <p class="cd-hint">tap the top card — or the arrows — to deal through the deck</p>
      </div>
    </div>
  </div>
</section>

<div class="cutline" aria-hidden="true"><span><svg class="suit" style="color:var(--blue)"><use href="#s-spade"/></svg></span><span><svg class="suit" style="color:var(--magenta)"><use href="#s-heart"/></svg></span><span><svg class="suit" style="color:var(--orange)"><use href="#s-diamond"/></svg></span><span><svg class="suit" style="color:var(--green)"><use href="#s-club"/></svg></span></div>

<!-- ================= NOW — what I'm up to ================= -->
<section id="now">
  <svg class="sec-mark" viewBox="0 0 24 24" aria-hidden="true"><use href="#s-heart"/></svg>
  <div class="wrap">
    <div class="sec-head" data-reveal>
      <p class="eyebrow"><span class="ix-tab"><b>K</b><svg class="suit" style="color:var(--suit-heart)" aria-hidden="true"><use href="#s-heart"/></svg></span><span class="rule"></span>02 · what I'm up to</p>
      <h2>What I'm up to, <em>on the table.</em></h2>
      <p class="lede">Five live threads — a card each, dealt in order.</p>
      <span class="sec-count">02 / 07</span>
    </div>
    <div class="carddeck" data-deck data-reveal aria-label="Now deck — five live threads">
      <div class="cd-stack" tabindex="0" role="group" aria-roledescription="card deck">
        <article class="ucard framed" aria-label="Card 1 — building">
          <span class="ix"><b>A</b><svg class="suit" style="color:var(--suit-heart)" aria-hidden="true"><use href="#s-heart"/></svg></span>
          <p class="uc-kicker">card 01 · building</p>
          <div class="uc-head">
            <span class="uc-ic"><svg aria-hidden="true"><use href="#d-news"/></svg></span>
            <div>
              <h3>Fake News Detection</h3>
              <p class="uc-meta">end-to-end NLP pipeline · in progress</p>
            </div>
          </div>
          <ul class="slist">
            <li>An end-to-end <strong>NLP pipeline with LightGBM</strong> — raw text in, a tuned classifier out.</li>
            <li>Preprocessing, TF-IDF vectorization and model training, <strong>built for real-world deployment</strong>.</li>
          </ul>
          <span class="uc-mark" aria-hidden="true">01</span>
        </article>
        <article class="ucard framed" aria-label="Card 2 — researching">
          <span class="ix"><b>2</b><svg class="suit" style="color:var(--suit-heart)" aria-hidden="true"><use href="#s-heart"/></svg></span>
          <p class="uc-kicker">card 02 · researching</p>
          <div class="uc-head">
            <span class="uc-ic"><svg aria-hidden="true"><use href="#d-face"/></svg></span>
            <div>
              <h3>Multimodal Emotion Recognition</h3>
              <p class="uc-meta">speech + text fusion · research</p>
            </div>
          </div>
          <ul class="slist">
            <li>Fusing <strong>speech and text representations</strong> for deeper, fairer emotion understanding.</li>
            <li>Stack: <strong>Whisper · Wav2Vec 2.0 · RoBERTa</strong>.</li>
          </ul>
          <span class="uc-mark" aria-hidden="true">02</span>
        </article>
        <article class="ucard framed" aria-label="Card 3 — former role">
          <span class="ix"><b>3</b><svg class="suit" style="color:var(--suit-heart)" aria-hidden="true"><use href="#s-heart"/></svg></span>
          <p class="uc-kicker">card 03 · experience</p>
          <div class="uc-head">
            <span class="uc-ic"><svg aria-hidden="true"><use href="#d-flask"/></svg></span>
            <div>
              <h3>AI &amp; ML Intern</h3>
              <p class="uc-meta">Pitangent Analytics · former</p>
            </div>
          </div>
          <ul class="slist">
            <li>Fine-tuned <strong>TinyLlama</strong> on a domain-specific corpus.</li>
            <li>Built <strong>time-series forecasting models</strong> for real business data.</li>
          </ul>
          <span class="uc-mark" aria-hidden="true">03</span>
        </article>
        <article class="ucard framed" aria-label="Card 4 — published">
          <span class="ix"><b>4</b><svg class="suit" style="color:var(--suit-heart)" aria-hidden="true"><use href="#s-heart"/></svg></span>
          <span class="stamp">published · 2025</span>
          <p class="uc-kicker">card 04 · on the record</p>
          <div class="uc-head">
            <span class="uc-ic"><svg aria-hidden="true"><use href="#d-book"/></svg></span>
            <div>
              <h3>Explainable AI-based Crop Recommendation Systems</h3>
              <p class="uc-meta">for improving yield predictions · springer</p>
            </div>
          </div>
          <div class="uc-foot">
            <a class="paper-link" href="https://doi.org/10.1007/978-981-96-9650-5_42" target="_blank" rel="noopener">Read the paper <svg aria-hidden="true"><use href="#d-ext"/></svg></a>
          </div>
          <span class="uc-mark" aria-hidden="true">04</span>
        </article>
        <article class="ucard framed" aria-label="Card 5 — certified">
          <span class="ix"><b>5</b><svg class="suit" style="color:var(--suit-heart)" aria-hidden="true"><use href="#s-heart"/></svg></span>
          <p class="uc-kicker">card 05 · certified</p>
          <div class="uc-head">
            <span class="uc-ic"><svg aria-hidden="true"><use href="#d-rosette"/></svg></span>
            <div>
              <h3>Oracle certified</h3>
              <p class="uc-meta">two professional credentials</p>
            </div>
          </div>
          <ul class="slist">
            <li><strong>Oracle Generative AI Professional</strong>.</li>
            <li><strong>Oracle Cloud Infrastructure Data Science</strong>.</li>
          </ul>
          <span class="uc-mark" aria-hidden="true">05</span>
        </article>
      </div>
      <div class="cd-ui">
        <button class="cd-btn cd-prev" type="button" aria-label="Previous card"><svg aria-hidden="true"><use href="#d-chev-l"/></svg></button>
        <span class="cd-count">01 / 05</span>
        <button class="cd-btn cd-next" type="button" aria-label="Next card"><svg aria-hidden="true"><use href="#d-chev-r"/></svg></button>
      </div>
      <p class="cd-hint">tap the top card — or the arrows — to deal through the deck</p>
    </div>
  </div>
</section>

<div class="cutline" aria-hidden="true"><span><svg class="suit" style="color:var(--magenta)"><use href="#s-heart"/></svg></span><span><svg class="suit" style="color:var(--orange)"><use href="#s-diamond"/></svg></span><span><svg class="suit" style="color:var(--green)"><use href="#s-club"/></svg></span><span><svg class="suit" style="color:var(--blue)"><use href="#s-spade"/></svg></span></div>

<!-- ================= EXPLORING ================= -->
<section id="exploring">
  <svg class="sec-mark" viewBox="0 0 24 24" aria-hidden="true"><use href="#s-diamond"/></svg>
  <div class="wrap">
    <div class="sec-head" data-reveal>
      <p class="eyebrow"><span class="ix-tab"><b>Q</b><svg class="suit" style="color:var(--suit-diamond)" aria-hidden="true"><use href="#s-diamond"/></svg></span><span class="rule"></span>03 · currently exploring</p>
      <h2>Currently <em>exploring.</em></h2>
      <p class="lede">Four open lanes, each with an honest meter — what I'm exploring, and what I'm diving into.</p>
      <span class="sec-count">03 / 07</span>
    </div>
    <div class="mini-grid">
      <div class="mini" data-reveal style="--rot:-2.2deg">
        <span class="ix"><b>A</b><svg class="suit" style="color:var(--suit-diamond)" aria-hidden="true"><use href="#s-diamond"/></svg></span>
        <div class="ring-wrap">
          <svg class="ring" viewBox="0 0 84 84" aria-hidden="true"><circle class="ring-track" cx="42" cy="42" r="36"/><circle class="ring-fill" cx="42" cy="42" r="36" data-ring="72"/></svg>
          <span class="ring-num"><span data-count="72">72</span><i>%</i></span>
        </div>
        <h4>Explainable AI</h4>
        <p class="stack">SHAP · LIME · model transparency</p>
        <p class="sub">diving into</p>
      </div>
      <div class="mini" data-reveal style="--d:.08s;--rot:1.4deg">
        <span class="ix"><b>2</b><svg class="suit" style="color:var(--suit-diamond)" aria-hidden="true"><use href="#s-diamond"/></svg></span>
        <div class="ring-wrap">
          <svg class="ring" viewBox="0 0 84 84" aria-hidden="true"><circle class="ring-track" cx="42" cy="42" r="36"/><circle class="ring-fill" cx="42" cy="42" r="36" data-ring="65"/></svg>
          <span class="ring-num"><span data-count="65">65</span><i>%</i></span>
        </div>
        <h4>Multimodal AI</h4>
        <p class="stack">Whisper · Wav2Vec 2.0 · RoBERTa fusion</p>
        <p class="sub">diving into</p>
      </div>
      <div class="mini" data-reveal style="--d:.16s;--rot:-1.2deg">
        <span class="ix"><b>3</b><svg class="suit" style="color:var(--suit-diamond)" aria-hidden="true"><use href="#s-diamond"/></svg></span>
        <div class="ring-wrap">
          <svg class="ring" viewBox="0 0 84 84" aria-hidden="true"><circle class="ring-track" cx="42" cy="42" r="36"/><circle class="ring-fill" cx="42" cy="42" r="36" data-ring="75"/></svg>
          <span class="ring-num"><span data-count="75">75</span><i>%</i></span>
        </div>
        <h4>LLM Fine-tuning</h4>
        <p class="stack">TinyLlama · PEFT · LoRA</p>
        <p class="sub">diving into</p>
      </div>
      <div class="mini" data-reveal style="--d:.24s;--rot:2deg">
        <span class="ix"><b>4</b><svg class="suit" style="color:var(--suit-diamond)" aria-hidden="true"><use href="#s-diamond"/></svg></span>
        <div class="ring-wrap">
          <svg class="ring" viewBox="0 0 84 84" aria-hidden="true"><circle class="ring-track" cx="42" cy="42" r="36"/><circle class="ring-fill" cx="42" cy="42" r="36" data-ring="70"/></svg>
          <span class="ring-num"><span data-count="70">70</span><i>%</i></span>
        </div>
        <h4>Advanced NLP</h4>
        <p class="stack">Transformers · attention · embeddings</p>
        <p class="sub">diving into</p>
      </div>
    </div>
  </div>
</section>

<div class="cutline" aria-hidden="true"><span><svg class="suit" style="color:var(--orange)"><use href="#s-diamond"/></svg></span><span><svg class="suit" style="color:var(--green)"><use href="#s-club"/></svg></span><span><svg class="suit" style="color:var(--blue)"><use href="#s-spade"/></svg></span><span><svg class="suit" style="color:var(--magenta)"><use href="#s-heart"/></svg></span></div>

<!-- ================= PROJECTS ================= -->
<section id="projects">
  <svg class="sec-mark" viewBox="0 0 24 24" aria-hidden="true"><use href="#s-club"/></svg>
  <div class="wrap">
    <div class="sec-head" data-reveal>
      <p class="eyebrow"><span class="ix-tab"><b>J</b><svg class="suit" style="color:var(--suit-club)" aria-hidden="true"><use href="#s-club"/></svg></span><span class="rule"></span>04 · featured projects</p>
      <h2>Featured projects, <em>face up.</em></h2>
      <p class="lede">Three builds I'm proud of — deal through the deck, one project per card.</p>
      <span class="sec-count">04 / 07</span>
    </div>
    <div class="carddeck" data-deck data-reveal aria-label="Projects deck — three featured projects" style="--uc-w:min(490px,100%)">
      <div class="cd-stack" tabindex="0" role="group" aria-roledescription="card deck">
        <article class="ucard framed" aria-label="Card 1 — Fake News Detection">
          <span class="ix"><b>A</b><svg class="suit" style="color:var(--suit-club)" aria-hidden="true"><use href="#s-club"/></svg></span>
          <p class="uc-kicker">card 01 · nlp · text classification</p>
          <div class="uc-head">
            <span class="uc-ic"><svg aria-hidden="true"><use href="#d-news"/></svg></span>
            <div>
              <h3>Fake News Detection</h3>
              <p class="uc-meta">end-to-end NLP pipeline</p>
            </div>
          </div>
          <ul class="slist">
            <li>Raw text → features → <strong>tuned classifier</strong> — a full pipeline, built for <strong>real-world deployment</strong>.</li>
            <li>Nine classifiers evaluated head-to-head; <strong>LightGBM</strong> takes the crown at <strong>99%+ accuracy</strong> on the ISOT dataset.</li>
          </ul>
          <div class="tags"><span class="tag">Python</span><span class="tag">LightGBM</span><span class="tag">scikit-learn</span></div>
          <span class="uc-mark" aria-hidden="true">01</span>
        </article>

        <article class="ucard framed" aria-label="Card 2 — Multimodal Emotion Recognition">
          <span class="ix"><b>2</b><svg class="suit" style="color:var(--suit-club)" aria-hidden="true"><use href="#s-club"/></svg></span>
          <p class="uc-kicker">card 02 · multimodal · deep learning</p>
          <div class="uc-head">
            <span class="uc-ic"><svg aria-hidden="true"><use href="#d-face"/></svg></span>
            <div>
              <h3>Multimodal Emotion Recognition</h3>
              <p class="uc-meta">speech + text fusion</p>
            </div>
          </div>
          <ul class="slist">
            <li>Fusing <strong>speech and text representations</strong> for deeper, fairer emotion understanding.</li>
            <li>Three streams, one verdict — and <strong>Explainable AI</strong> showing which modality drove the call.</li>
          </ul>
          <div class="tags"><span class="tag">Whisper</span><span class="tag">Wav2Vec 2.0</span><span class="tag">RoBERTa</span></div>
          <span class="uc-mark" aria-hidden="true">02</span>
        </article>

        <article class="ucard framed" aria-label="Card 3 — XAI Crop Recommendation">
          <span class="ix"><b>3</b><svg class="suit" style="color:var(--suit-club)" aria-hidden="true"><use href="#s-club"/></svg></span>
          <span class="stamp">published · 2025</span>
          <p class="uc-kicker">card 03 · explainable ml · agriculture</p>
          <div class="uc-head">
            <span class="uc-ic"><svg aria-hidden="true"><use href="#d-sprout"/></svg></span>
            <div>
              <h3>XAI Crop Recommendation</h3>
              <p class="uc-meta">optimal crops · better yield</p>
            </div>
          </div>
          <ul class="slist">
            <li>Explainable ML that <strong>recommends optimal crops</strong> and improves yield predictions.</li>
            <li>Every suggestion ships with its <strong>reasons</strong> — no black boxes on the farm.</li>
          </ul>
          <div class="tags"><span class="tag">scikit-learn</span><span class="tag">SHAP</span><span class="tag">LIME</span></div>
          <div class="uc-foot">
            <a class="paper-link" href="https://doi.org/10.1007/978-981-96-9650-5_42" target="_blank" rel="noopener">Read the paper <svg aria-hidden="true"><use href="#d-ext"/></svg></a>
          </div>
          <span class="uc-mark" aria-hidden="true">03</span>
        </article>
      </div>
      <div class="cd-ui">
        <button class="cd-btn cd-prev" type="button" aria-label="Previous card"><svg aria-hidden="true"><use href="#d-chev-l"/></svg></button>
        <span class="cd-count">01 / 03</span>
        <button class="cd-btn cd-next" type="button" aria-label="Next card"><svg aria-hidden="true"><use href="#d-chev-r"/></svg></button>
      </div>
      <p class="cd-hint">tap the top card — or the arrows — to deal through the deck</p>
    </div>
  </div>
</section>

<div class="cutline" aria-hidden="true"><span><svg class="suit" style="color:var(--green)"><use href="#s-club"/></svg></span><span><svg class="suit" style="color:var(--blue)"><use href="#s-spade"/></svg></span><span><svg class="suit" style="color:var(--magenta)"><use href="#s-heart"/></svg></span><span><svg class="suit" style="color:var(--orange)"><use href="#s-diamond"/></svg></span></div>

<!-- ================= STATS ================= -->
<section id="stats">
  <svg class="sec-mark" viewBox="0 0 24 24" aria-hidden="true"><use href="#s-spade"/></svg>
  <div class="wrap">
    <div class="sec-head" data-reveal>
      <p class="eyebrow"><span class="ix-tab"><b>10</b><svg class="suit" style="color:var(--suit-spade)" aria-hidden="true"><use href="#s-spade"/></svg></span><span class="rule"></span>05 · the scoreboard</p>
      <h2>The scoreboard, <em>straight from GitHub.</em></h2>
      <p class="lede">Live figures pulled from the profile — summary, stats, streak and the contribution snake.</p>
      <span class="sec-count">05 / 07</span>
    </div>

    <div class="stat-panel" data-reveal>
      <div class="fig-cap"><b>fig. 1</b> — profile details · @Baidya1483</div>
      <img class="stat-img" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=Baidya1483&theme=material_palenight" alt="GitHub profile details card for Baidya1483" loading="lazy"
        onerror="this.onerror=null;this.style.display='none';this.parentNode.classList.add('img-fail');">
      <p class="stat-fallback">live image unreachable offline — visible once this page is opened in a connected browser.</p>
    </div>

    <div class="stat-trio">
      <div class="stat-panel" data-reveal style="--d:.06s">
        <div class="fig-cap"><b>fig. 2</b> — repos per language</div>
        <img class="stat-img" src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=Baidya1483&theme=material_palenight" alt="Repos per language card for Baidya1483" loading="lazy"
          onerror="this.onerror=null;this.style.display='none';this.parentNode.classList.add('img-fail');">
        <p class="stat-fallback">live image — needs a connected browser.</p>
      </div>
      <div class="stat-panel" data-reveal style="--d:.12s">
        <div class="fig-cap"><b>fig. 3</b> — github stats</div>
        <img class="stat-img" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=Baidya1483&theme=material_palenight" alt="GitHub stats card for Baidya1483" loading="lazy"
          onerror="this.onerror=null;this.style.display='none';this.parentNode.classList.add('img-fail');">
        <p class="stat-fallback">live image — needs a connected browser.</p>
      </div>
      <div class="stat-panel" data-reveal style="--d:.18s">
        <div class="fig-cap"><b>fig. 4</b> — productive time</div>
        <img class="stat-img" src="https://github-profile-summary-cards.vercel.app/api/cards/productive-time?username=Baidya1483&theme=material_palenight" alt="Productive time card for Baidya1483" loading="lazy"
          onerror="this.onerror=null;this.style.display='none';this.parentNode.classList.add('img-fail');">
        <p class="stat-fallback">live image — needs a connected browser.</p>
      </div>
    </div>

    <div class="stat-panel" data-reveal>
      <div class="fig-cap"><b>fig. 5</b> — stats &amp; streak</div>
      <img class="stat-img" src="https://streak-stats.demolab.com?user=Baidya1483&hide_border=true&background=0D1117&border=3D2F5E&stroke=A78BFA&ring=F472B6&fire=F9A8D4&currStreakNum=FFFFFF&sideNums=A5A3C1&currStreakLabel=C4B5FD&sideLabels=A5A3C1&dates=8B93B8" alt="GitHub streak stats for Baidya1483" loading="lazy"
        onerror="this.onerror=null;this.style.display='none';this.parentNode.classList.add('img-fail');">
      <p class="stat-fallback">live image — needs a connected browser.</p>
    </div>

    <div class="stat-panel snake-panel" data-reveal>
      <div class="fig-cap"><b>fig. 6</b> — contribution graph · the snake</div>
      <img class="stat-img" src="https://raw.githubusercontent.com/Baidya1483/Baidya1483/output/github-contribution-grid-snake-dark.svg" alt="GitHub contribution grid snake animation for Baidya1483" loading="lazy"
        onerror="this.onerror=null;this.style.display='none';this.parentNode.classList.add('img-fail');">
      <p class="stat-fallback">live image — needs a connected browser.</p>
    </div>
  </div>
</section>

<div class="cutline" aria-hidden="true"><span><svg class="suit" style="color:var(--blue)"><use href="#s-spade"/></svg></span><span><svg class="suit" style="color:var(--magenta)"><use href="#s-heart"/></svg></span><span><svg class="suit" style="color:var(--orange)"><use href="#s-diamond"/></svg></span><span><svg class="suit" style="color:var(--green)"><use href="#s-club"/></svg></span></div>

<!-- ================= STACK ================= -->
<section id="stack">
  <svg class="sec-mark" viewBox="0 0 24 24" aria-hidden="true"><use href="#s-heart"/></svg>
  <div class="wrap">
    <div class="sec-head" data-reveal>
      <p class="eyebrow"><span class="ix-tab"><b>9</b><svg class="suit" style="color:var(--suit-heart)" aria-hidden="true"><use href="#s-heart"/></svg></span><span class="rule"></span>06 · tech stack</p>
      <h2>The toolbox, <em>suit by suit.</em></h2>
      <p class="lede">Languages, tools and the day-to-day data core — four cards, dealt in order.</p>
      <span class="sec-count">06 / 07</span>
    </div>
    <div class="carddeck" data-deck data-reveal aria-label="Tech stack deck — languages, tools, data core and AI extras">
      <div class="cd-stack" tabindex="0" role="group" aria-roledescription="card deck">
        <article class="ucard framed" aria-label="Card 1 — Languages and ML">
          <span class="ix"><b>A</b><svg class="suit" style="color:var(--suit-heart)" aria-hidden="true"><use href="#s-heart"/></svg></span>
          <p class="uc-kicker">suit 01 · languages &amp; ml</p>
          <div class="uc-head">
            <span class="uc-ic"><svg aria-hidden="true"><use href="#d-code"/></svg></span>
            <div>
              <h3>Languages &amp; ML</h3>
              <p class="uc-meta">the daily drivers</p>
            </div>
          </div>
          <img class="skillicons" src="https://skillicons.dev/icons?i=python,c,sklearn,tensorflow,pytorch,mysql&theme=dark&perline=6" alt="Python, C, scikit-learn, TensorFlow, PyTorch and MySQL icons" loading="lazy"
            onerror="this.onerror=null;this.style.display='none';">
          <p class="uc-note">python first — the rest follow it into battle.</p>
          <span class="uc-mark" aria-hidden="true">A</span>
        </article>

        <article class="ucard framed" aria-label="Card 2 — Tools and platforms">
          <span class="ix"><b>2</b><svg class="suit" style="color:var(--suit-heart)" aria-hidden="true"><use href="#s-heart"/></svg></span>
          <p class="uc-kicker">suit 02 · tools &amp; platforms</p>
          <div class="uc-head">
            <span class="uc-ic"><svg aria-hidden="true"><use href="#d-target"/></svg></span>
            <div>
              <h3>Tools &amp; Platforms</h3>
              <p class="uc-meta">the workbench</p>
            </div>
          </div>
          <img class="skillicons" src="https://skillicons.dev/icons?i=git,github,vscode,linux,bash,md&theme=dark&perline=6" alt="Git, GitHub, VS Code, Linux, Bash and Markdown icons" loading="lazy"
            onerror="this.onerror=null;this.style.display='none';">
          <p class="uc-note">commit early, commit often.</p>
          <span class="uc-mark" aria-hidden="true">2</span>
        </article>

        <article class="ucard framed" aria-label="Card 3 — Day-to-day data core">
          <span class="ix"><b>3</b><svg class="suit" style="color:var(--suit-heart)" aria-hidden="true"><use href="#s-heart"/></svg></span>
          <p class="uc-kicker">suit 03 · day-to-day data core</p>
          <div class="uc-head">
            <span class="uc-ic"><svg aria-hidden="true"><use href="#d-brain"/></svg></span>
            <div>
              <h3>Data Core</h3>
              <p class="uc-meta">in every notebook, every day</p>
            </div>
          </div>
          <div class="shield-row">
            <img src="https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white" alt="Pandas badge" loading="lazy" onerror="this.onerror=null;this.style.display='none';">
            <img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" alt="NumPy badge" loading="lazy" onerror="this.onerror=null;this.style.display='none';">
            <img src="https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white" alt="Jupyter badge" loading="lazy" onerror="this.onerror=null;this.style.display='none';">
            <img src="https://img.shields.io/badge/LightGBM-88C715?style=flat-square&labelColor=0D1117" alt="LightGBM badge" loading="lazy" onerror="this.onerror=null;this.style.display='none';">
          </div>
          <p class="uc-note">the four tools that never leave the table.</p>
          <span class="uc-mark" aria-hidden="true">3</span>
        </article>

        <article class="ucard framed" aria-label="Card 4 — AI extras">
          <span class="ix"><b>4</b><svg class="suit" style="color:var(--suit-heart)" aria-hidden="true"><use href="#s-heart"/></svg></span>
          <p class="uc-kicker">suit 04 · ai extras</p>
          <div class="uc-head">
            <span class="uc-ic"><svg aria-hidden="true"><use href="#d-rosette"/></svg></span>
            <div>
              <h3>AI Extras</h3>
              <p class="uc-meta">the multiplier stack</p>
            </div>
          </div>
          <div class="shield-row">
            <img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=0D1117" alt="Hugging Face badge" loading="lazy" onerror="this.onerror=null;this.style.display='none';">
            <img src="https://img.shields.io/badge/Oracle%20Cloud-F80000?style=flat-square&logo=oracle&logoColor=white" alt="Oracle Cloud badge" loading="lazy" onerror="this.onerror=null;this.style.display='none';">
            <img src="https://img.shields.io/badge/Whisper-8B5CF6?style=flat-square&labelColor=0D1117" alt="Whisper badge" loading="lazy" onerror="this.onerror=null;this.style.display='none';">
            <img src="https://img.shields.io/badge/SHAP-F472B6" alt="SHAP badge" loading="lazy" onerror="this.onerror=null;this.style.display='none';">
            <img src="https://img.shields.io/badge/LIME-A78BFA" alt="LIME badge" loading="lazy" onerror="this.onerror=null;this.style.display='none';">
          </div>
          <p class="uc-note">transformers, cloud and a lot of explaining.</p>
          <span class="uc-mark" aria-hidden="true">4</span>
        </article>
      </div>
      <div class="cd-ui">
        <button class="cd-btn cd-prev" type="button" aria-label="Previous card"><svg aria-hidden="true"><use href="#d-chev-l"/></svg></button>
        <span class="cd-count">01 / 04</span>
        <button class="cd-btn cd-next" type="button" aria-label="Next card"><svg aria-hidden="true"><use href="#d-chev-r"/></svg></button>
      </div>
      <p class="cd-hint">tap the top card — or the arrows — to deal through the deck</p>
    </div>
  </div>
</section>

<div class="cutline" aria-hidden="true"><span><svg class="suit" style="color:var(--magenta)"><use href="#s-heart"/></svg></span><span><svg class="suit" style="color:var(--orange)"><use href="#s-diamond"/></svg></span><span><svg class="suit" style="color:var(--green)"><use href="#s-club"/></svg></span><span><svg class="suit" style="color:var(--blue)"><use href="#s-spade"/></svg></span></div>

<!-- ================= CONNECT ================= -->
<section id="connect">
  <svg class="sec-mark" viewBox="0 0 24 24" aria-hidden="true"><use href="#s-diamond"/></svg>
  <div class="wrap">
    <div class="sec-head" data-reveal>
      <p class="eyebrow"><span class="ix-tab"><b>A</b><svg class="suit" style="color:var(--suit-diamond)" aria-hidden="true"><use href="#s-diamond"/></svg></span><span class="rule"></span>07 · let's connect</p>
      <h2>Got a hypothesis? <em>Let's test it.</em></h2>
      <p class="lede">Open to research, collaborations and data problems worth solving. The table is clear — bring a question.</p>
      <span class="sec-count">07 / 07</span>
    </div>
    <div class="contact-grid">
      <div class="contact-links">
        <a class="card c-link lift" href="https://www.linkedin.com/in/shouvik-baidya-388943243" target="_blank" rel="noopener" data-reveal>
          <span class="icobox"><svg aria-hidden="true"><use href="#d-in"/></svg></span>
          <span><span class="c-kind">linkedin</span><span class="c-val">in/shouvik-baidya-388943243</span></span>
          <svg class="go" aria-hidden="true"><use href="#d-ext"/></svg>
        </a>
        <a class="card c-link lift" href="mailto:ai.shouvik.baidya@gmail.com" data-reveal style="--d:.06s">
          <span class="icobox"><svg aria-hidden="true"><use href="#d-mail"/></svg></span>
          <span><span class="c-kind">gmail</span><span class="c-val">ai.shouvik.baidya@gmail.com</span></span>
          <svg class="go" aria-hidden="true"><use href="#d-ext"/></svg>
        </a>
        <a class="card c-link lift" href="https://github.com/Baidya1483" target="_blank" rel="noopener" data-reveal style="--d:.12s">
          <span class="icobox"><svg aria-hidden="true"><use href="#d-git"/></svg></span>
          <span><span class="c-kind">github</span><span class="c-val">github.com/Baidya1483</span></span>
          <svg class="go" aria-hidden="true"><use href="#d-ext"/></svg>
        </a>
      </div>
      <div class="card contact-side framed" data-reveal style="--d:.1s">
        <span class="ix"><b>A</b><svg class="suit" style="color:var(--suit-diamond)" aria-hidden="true"><use href="#s-diamond"/></svg></span>
        <svg class="scatter" viewBox="0 0 200 160" aria-hidden="true">
          <g fill="none" stroke="var(--ink)" stroke-width="1.6" stroke-linecap="round">
            <path d="M22 140h162M184 140l-8-4m8 4-8 4"/>
            <path d="M22 148V16M22 16l-4 8m4-8 4 8"/>
            <path d="M34 122L176 40" stroke="var(--accent)" stroke-width="2"/>
          </g>
          <g fill="var(--ink)">
            <circle cx="44" cy="118" r="3"/><circle cx="62" cy="104" r="3"/><circle cx="78" cy="112" r="3"/>
            <circle cx="96" cy="86" r="3"/><circle cx="112" cy="92" r="3"/><circle cx="130" cy="66" r="3"/>
            <circle cx="150" cy="72" r="3"/><circle cx="166" cy="48" r="3"/>
          </g>
          <g font-family="Space Mono, monospace" font-style="italic" font-size="10" fill="var(--ink-dim)">
            <text x="30" y="24">y</text><text x="186" y="154">x</text>
            <text x="88" y="32" fill="var(--accent-ink)">y = a + bx</text>
          </g>
        </svg>
        <p class="contact-note">if you like what you see,<br>drop a star on my repos.</p>
      </div>
    </div>
  </div>
</section>
</main>

<!-- ================= FOOTER ================= -->
<footer>
  <div class="wrap">
    <div class="foot-row">
      <span>© 2026 Shouvik Baidya · thanks for visiting!</span>
      <a href="https://github.com/Baidya1483" target="_blank" rel="noopener" aria-label="Shouvik Baidya on GitHub"><svg aria-hidden="true"><use href="#d-git"/></svg>github.com/Baidya1483</a>
      <span class="foot-eq">designed with ♥ &amp; ☕ — one gradient descent at a time</span>
      <a href="#top">top of the deck <svg aria-hidden="true"><use href="#d-up"/></svg></a>
    </div>
  </div>
</footer>
<script>
(function(){
"use strict";
document.documentElement.classList.add('js');
var $=function(s,c){return (c||document).querySelector(s);};
var $$=function(s,c){return Array.prototype.slice.call((c||document).querySelectorAll(s));};
var reduced=window.matchMedia('(prefers-reduced-motion: reduce)').matches;
if(!('IntersectionObserver' in window)){
  window.IntersectionObserver=function(cb){
    var self=this;
    this.observe=function(el){setTimeout(function(){try{cb([{isIntersecting:true,target:el}],self);}catch(e){}},60);};
    this.unobserve=function(){};this.disconnect=function(){};this.takeRecords=function(){return[];};
  };
}

/* ============================================================
   CARD AUDIO — flicks, snaps, shuffles, soft taps
   ============================================================ */
var soundOn=true,actx=null,master=null,noiseBuf=null,activeSfx=0;
function ensureAudio(){
  if(actx){if(actx.state==='suspended')actx.resume().catch(function(){});return;}
  try{
    var AC=window.AudioContext||window.webkitAudioContext;if(!AC)return;
    actx=new AC();master=actx.createGain();master.gain.value=.8;master.connect(actx.destination);
    noiseBuf=actx.createBuffer(1,actx.sampleRate,actx.sampleRate);
    var d=noiseBuf.getChannelData(0);for(var i=0;i<d.length;i++)d[i]=Math.random()*2-1;
  }catch(e){}
}
function audioReady(){return soundOn&&actx&&actx.state==='running'&&!document.hidden&&activeSfx<8;}
function gesture(){ensureAudio();if(actx&&actx.state==='running'){document.removeEventListener('pointerdown',gesture);document.removeEventListener('keydown',gesture);}}
document.addEventListener('pointerdown',gesture);
document.addEventListener('keydown',gesture);
function track(src){activeSfx++;src.onended=function(){activeSfx=Math.max(0,activeSfx-1);};}
function sfxFlick(vol,hi){
  if(!audioReady())return;
  var t=actx.currentTime;
  var src=actx.createBufferSource();src.buffer=noiseBuf;src.loop=true;
  var bp=actx.createBiquadFilter();bp.type='bandpass';bp.Q.value=1.2;
  bp.frequency.setValueAtTime(hi?2400:1500,t);
  bp.frequency.exponentialRampToValueAtTime(hi?700:340,t+.13);
  var g=actx.createGain();
  g.gain.setValueAtTime(0,t);g.gain.linearRampToValueAtTime(vol,t+.008);g.gain.exponentialRampToValueAtTime(.0001,t+.15);
  src.connect(bp);bp.connect(g);g.connect(master);src.start(t,Math.random()*.7);src.stop(t+.17);track(src);
  var o=actx.createOscillator();o.type='triangle';o.frequency.setValueAtTime(190,t);o.frequency.exponentialRampToValueAtTime(85,t+.06);
  var og=actx.createGain();og.gain.setValueAtTime(vol*.45,t);og.gain.exponentialRampToValueAtTime(.0001,t+.075);
  o.connect(og);og.connect(master);o.start(t);o.stop(t+.09);track(o);
}
function sfxFlip(){sfxFlick(.07,true);}
/* a real riffle: two halves flex and spring, cards interleave with a
   quickening clatter, then the deck squares up with two soft taps */
function riffleTick(t,vol,f){
  var src=actx.createBufferSource();src.buffer=noiseBuf;
  var bp=actx.createBiquadFilter();bp.type='bandpass';bp.Q.value=2.2;
  bp.frequency.setValueAtTime(f,t);bp.frequency.exponentialRampToValueAtTime(f*.7,t+.03);
  var g=actx.createGain();g.gain.setValueAtTime(0,t);g.gain.linearRampToValueAtTime(vol,t+.003);g.gain.exponentialRampToValueAtTime(.0001,t+.038);
  src.connect(bp);bp.connect(g);g.connect(master);src.start(t,Math.random()*.85);src.stop(t+.05);track(src);
}
function riffleSwish(t,vol,f0,f1,dur){
  var src=actx.createBufferSource();src.buffer=noiseBuf;src.loop=true;
  var bp=actx.createBiquadFilter();bp.type='bandpass';bp.Q.value=.9;
  bp.frequency.setValueAtTime(f0,t);bp.frequency.exponentialRampToValueAtTime(f1,t+dur);
  var g=actx.createGain();g.gain.setValueAtTime(0,t);g.gain.linearRampToValueAtTime(vol,t+dur*.35);g.gain.exponentialRampToValueAtTime(.0001,t+dur);
  src.connect(bp);bp.connect(g);g.connect(master);src.start(t,Math.random()*.6);src.stop(t+dur+.05);track(src);
}
function sfxShuffle(){
  if(!audioReady())return;
  var t=actx.currentTime;
  riffleSwish(t,.045,700,2400,.16);
  var n=14;
  for(var i=0;i<n;i++){
    var p=i/(n-1);
    var env=Math.sin(Math.PI*Math.pow(p,.75));
    riffleTick(t+.06+p*.34+(Math.random()*.022-.011),.02+.05*env,2400+Math.random()*2200);
  }
  riffleSwish(t+.44,.028,2000,800,.12);
  riffleTick(t+.53,.05,1500);riffleTick(t+.6,.035,1200);
}
function sfxTap(vol){
  if(!audioReady())return;
  var t=actx.currentTime;
  var src=actx.createBufferSource();src.buffer=noiseBuf;
  var bp=actx.createBiquadFilter();bp.type='bandpass';bp.Q.value=1;
  var f0=1600+Math.random()*700;
  bp.frequency.setValueAtTime(f0,t);bp.frequency.exponentialRampToValueAtTime(f0*.65,t+.04);
  var g=actx.createGain();g.gain.setValueAtTime(0,t);g.gain.linearRampToValueAtTime(vol,t+.004);g.gain.exponentialRampToValueAtTime(.0001,t+.045);
  src.connect(bp);bp.connect(g);g.connect(master);src.start(t,Math.random()*.8);src.stop(t+.06);track(src);
}
function sfxChime(){
  if(!audioReady())return;
  var t=actx.currentTime;
  [523.25,783.99].forEach(function(f,i){
    var o=actx.createOscillator();o.type='sine';o.frequency.value=f;
    var g=actx.createGain();
    g.gain.setValueAtTime(0,t+i*.07);g.gain.linearRampToValueAtTime(.022,t+i*.07+.02);g.gain.exponentialRampToValueAtTime(.0001,t+i*.07+.6);
    o.connect(g);g.connect(master);o.start(t+i*.07);o.stop(t+i*.07+.65);track(o);
  });
}
(function(){
  var btn=$('#soundBtn'),lbl=$('#soundLabel');
  if(!btn)return;
  btn.addEventListener('click',function(){
    soundOn=!soundOn;
    btn.classList.toggle('muted',!soundOn);
    btn.setAttribute('aria-pressed',soundOn?'true':'false');
    btn.setAttribute('aria-label',soundOn?'Mute interface sounds':'Unmute interface sounds');
    if(lbl)lbl.textContent=soundOn?'sfx on':'sfx off';
    if(soundOn){ensureAudio();setTimeout(function(){sfxTap(.05);},60);}
  });
})();

/* ---------- suit burst on click ---------- */
function suitBurst(x,y){
  if(reduced)return;
  var suits=['spade','heart','diamond','club'];
  for(var i=0;i<6;i++)(function(i){
    var s=document.createElement('span');
    s.className='burst-pip';
    s.style.left=x+'px';s.style.top=y+'px';
    s.style.color='var(--suit-'+suits[i%4]+')';
    s.innerHTML='<svg viewBox="0 0 24 24" aria-hidden="true"><use href="#s-'+suits[i%4]+'"/></svg>';
    document.body.appendChild(s);
    var a=(Math.random()*2-1)*70,b=-40-Math.random()*80,sc=.5+Math.random()*.8,rot=(Math.random()*2-1)*200;
    var anim=s.animate([
      {transform:'translate(-50%,-50%) scale(.4) rotate(0deg)',opacity:1},
      {transform:'translate(calc(-50% + '+a+'px),calc(-50% + '+b+'px)) scale('+sc+') rotate('+rot+'deg)',opacity:0}
    ],{duration:650+Math.random()*350,easing:'cubic-bezier(.2,.7,.3,1)'});
    anim.onfinish=function(){s.remove();};
  })(i);
}
document.addEventListener('click',function(e){
  var t=e.target&&e.target.closest?e.target.closest('a,button'):null;
  if(!t||t.id==='soundBtn'||t.classList.contains('pcard'))return;
  var r=t.getBoundingClientRect();
  suitBurst(e.clientX||r.left+r.width/2,e.clientY||r.top+r.height/2);
  sfxTap(.03);
});

/* ---------- keep every real link working, everywhere ---------- */
var framed=(function(){try{return window.top!==window;}catch(e){return true;}})();
function linkToast(msg){
  var el=$('.link-toast');
  if(!el){el=document.createElement('div');el.className='link-toast';el.setAttribute('role','status');document.body.appendChild(el);}
  el.textContent=msg;el.classList.add('show');
  clearTimeout(linkToast.t);
  linkToast.t=setTimeout(function(){el.classList.remove('show');},5200);
}
document.addEventListener('click',function(e){
  if(e.defaultPrevented)return;
  var a=e.target&&e.target.closest?e.target.closest('a[href]'):null;
  if(!a)return;
  var href=a.getAttribute('href')||'';
  if(!href||href.charAt(0)==='#')return;
  if(/^mailto:/i.test(href)){
    if(!framed)return;
    e.preventDefault();
    try{window.location.href='https://mail.google.com/mail/?view=cm&fs=1&to='+encodeURIComponent(href.slice(7).split(/[?&]/)[0]);}catch(x){}
    return;
  }
  if(!/^https?:/i.test(href))return;
  e.preventDefault();
  var w=null;
  try{w=window.open(href,'_blank');if(w)w.opener=null;}catch(x){w=null;}
  if(!w){
    try{window.location.href=href;}catch(x2){}
    if(framed)linkToast('pop-ups look blocked in this preview — download the HTML and open it in a normal browser tab.');
  }
});

/* ---------- nav ---------- */
(function(){
  var nav=$('#navbar'),bar=$('#progress'),burger=$('#burger'),menu=$('#menu'),ticking=false;
  function onScroll(){
    if(ticking)return;ticking=true;
    requestAnimationFrame(function(){
      var y=window.scrollY,max=document.documentElement.scrollHeight-window.innerHeight;
      bar.style.transform='scaleX('+(max>0?Math.min(1,y/max):0)+')';
      nav.classList.toggle('scrolled',y>10);
      parallax(y);
      ticking=false;
    });
  }
  window.addEventListener('scroll',onScroll,{passive:true});onScroll();
  function setMenu(open){
    burger.setAttribute('aria-expanded',open?'true':'false');
    burger.setAttribute('aria-label',open?'Close menu':'Open menu');
    menu.classList.toggle('open',open);
    menu.setAttribute('aria-hidden',open?'false':'true');
    document.body.classList.toggle('menu-open',open);
    if(open){sfxChime();var f=$('.m-link',menu);if(f)f.focus();}
  }
  burger.addEventListener('click',function(){setMenu(burger.getAttribute('aria-expanded')!=='true');});
  $$('.m-link, .m-social a',menu).forEach(function(a){a.addEventListener('click',function(){setMenu(false);});});
  document.addEventListener('keydown',function(e){if(e.key==='Escape'&&menu.classList.contains('open'))setMenu(false);});
  var links=$$('.nav-links a');
  var secObs=new IntersectionObserver(function(es){
    es.forEach(function(en){
      if(en.isIntersecting){
        links.forEach(function(a){a.classList.toggle('active',a.dataset.nav===en.target.id);});
      }
    });
  },{rootMargin:'-40% 0px -55% 0px'});
  ['about','now','exploring','projects','stats','stack','connect'].forEach(function(id){var s=document.getElementById(id);if(s)secObs.observe(s);});
})();

/* ---------- parallax pips ---------- */
var plxEls=[];
function parallax(y){
  if(reduced)return;
  for(var i=0;i<plxEls.length;i++){var o=plxEls[i];
    var ty=(y+window.innerHeight/2-o.base)*o.speed;
    ty=Math.max(-46,Math.min(46,ty));
    o.el.style.transform='translate3d(0,'+ty.toFixed(1)+'px,0) rotate('+o.r+'deg)';
  }
}
(function(){
  if(reduced)return;
  function measure(){
    plxEls=$$('[data-plx]').map(function(el){
      el.style.transform='none';
      var r=el.getBoundingClientRect();
      return {el:el,base:r.top+window.scrollY+r.height/2,speed:parseFloat(el.dataset.plx)||.08,r:parseFloat(el.dataset.r)||0};
    });
    parallax(window.scrollY);
  }
  measure();window.addEventListener('resize',measure);
})();

/* ---------- reveals, counters, rings ---------- */
(function(){
  function runCounter(el){
    if(el.dataset.done)return;el.dataset.done='1';
    var target=parseFloat(el.dataset.count),dec=parseInt(el.dataset.dec||'0',10),comma=el.hasAttribute('data-comma');
    function fmt(v){var s=v.toFixed(dec);if(comma)s=Number(s).toLocaleString('en-US');return s;}
    if(reduced){el.textContent=fmt(target);return;}
    var t0=performance.now(),dur=1300;
    function step(ts){
      var p=Math.min(1,(ts-t0)/dur),e=1-Math.pow(1-p,3);
      el.textContent=fmt(target*e);
      if(p<1)requestAnimationFrame(step);else el.textContent=fmt(target);
    }
    requestAnimationFrame(step);
  }
  function runRing(el){
    if(el.dataset.done)return;el.dataset.done='1';
    var p=Math.min(100,Math.max(0,parseFloat(el.dataset.ring)||0));
    el.style.strokeDashoffset=(226.2*(1-p/100)).toFixed(1);
  }
  var obs=new IntersectionObserver(function(es){
    es.forEach(function(en){
      if(!en.isIntersecting)return;
      en.target.classList.add('revealed');
      $$('[data-count]',en.target).forEach(runCounter);
      $$('[data-ring]',en.target).forEach(runRing);
      if(en.target.hasAttribute('data-count'))runCounter(en.target);
      if(en.target.hasAttribute('data-ring'))runRing(en.target);
      obs.unobserve(en.target);
    });
  },{threshold:.12});
  $$('[data-reveal]').forEach(function(el){obs.observe(el);});
  $$('[data-count]').forEach(function(el){if(!el.closest('[data-reveal]'))obs.observe(el);});
  $$('[data-ring]').forEach(function(el){if(!el.closest('[data-reveal]'))obs.observe(el);});
})();

/* ---------- pointer glow on cards ---------- */
$$('.lift').forEach(function(el){
  el.addEventListener('pointermove',function(e){
    var r=el.getBoundingClientRect();
    el.style.setProperty('--mx',(e.clientX-r.left)+'px');
    el.style.setProperty('--my',(e.clientY-r.top)+'px');
  });
});

/* ============================================================
   CARD DECKS — uniform cards, dealt one by one
   ============================================================ */
$$('[data-deck]').forEach(function(root){
  var stack=$('.cd-stack',root),cards=$$('.ucard',stack),
      count=$('.cd-count',root),prev=$('.cd-prev',root),next=$('.cd-next',root);
  if(!stack||!cards.length)return;
  var cur=0,busy=false;
  function paint(){
    cards.forEach(function(c){
      var i=cards.indexOf(c);
      var d=(i-cur+cards.length)%cards.length;
      c.style.setProperty('--d',String(Math.min(d,3)));
      if(!c.classList.contains('leave'))c.style.zIndex=String(30-d);
      var top=d===0;
      c.classList.toggle('is-top',top);
      c.setAttribute('aria-hidden',top?'false':'true');
      $$('a,button',c).forEach(function(el){el.tabIndex=top?0:-1;});
    });
    if(count)count.textContent=String(cur+1).padStart(2,'0')+' / '+String(cards.length).padStart(2,'0');
  }
  function step(dir){
    if(busy||cards.length<2)return;busy=true;
    if(dir>0){
      var top=cards[cur];
      cur=(cur+1)%cards.length;
      paint();
      top.classList.add('leave');
      sfxFlick(.09,false);
      setTimeout(function(){
        top.classList.add('snap');top.classList.remove('leave');
        requestAnimationFrame(function(){requestAnimationFrame(function(){top.classList.remove('snap');});});
        setTimeout(function(){busy=false;},400);
      },430);
    }else{
      cur=(cur-1+cards.length)%cards.length;
      paint();sfxFlick(.07,true);
      setTimeout(function(){busy=false;},430);
    }
  }
  if(next)next.addEventListener('click',function(){step(1);});
  if(prev)prev.addEventListener('click',function(){step(-1);});
  cards.forEach(function(c){
    c.addEventListener('click',function(e){
      if(!c.classList.contains('is-top'))return;
      if(e.target.closest('a,button'))return;
      step(1);
    });
  });
  stack.addEventListener('keydown',function(e){
    if(e.key==='ArrowRight'){e.preventDefault();step(1);}
    if(e.key==='ArrowLeft'){e.preventDefault();step(-1);}
  });
  paint();
  if(!reduced){
    var dio=new IntersectionObserver(function(es){
      es.forEach(function(en){
        if(en.isIntersecting){root.classList.add('revealed');dio.disconnect();}
      });
    },{threshold:.2});
    dio.observe(stack);
  }else{root.classList.add('revealed');}
});

/* ============================================================
   THE DECK — seven cards, one per section
   ============================================================ */
var DECK=[
  {rank:'A',suit:'spade',label:'About',href:'#about'},
  {rank:'K',suit:'heart',label:'Now',href:'#now'},
  {rank:'Q',suit:'diamond',label:'Exploring',href:'#exploring'},
  {rank:'J',suit:'club',label:'Projects',href:'#projects'},
  {rank:'10',suit:'spade',label:'Stats',href:'#stats'},
  {rank:'9',suit:'heart',label:'Stack',href:'#stack'},
  {rank:'A',suit:'diamond',label:'Connect',href:'#connect'}
];
(function(){
  var deck=$('#deck');if(!deck)return;
  function ixHTML(c,br){
    return '<span class="ix'+(br?' br':'')+'"><b>'+c.rank+'</b><svg class="suit" aria-hidden="true"><use href="#s-'+c.suit+'"/></svg></span>';
  }
  function pipHTML(rank,suit){
    var pos=null;
    if(rank==='A')pos=[[50,50,2.5]];
    else if(rank==='9')pos=[[28,18],[72,18],[28,38],[72,38],[50,50],[28,62],[72,62],[28,82],[72,82]];
    else if(rank==='10')pos=[[28,16],[72,16],[28,33],[72,33],[50,44],[50,56],[28,67],[72,67],[28,84],[72,84]];
    if(!pos)return '';
    return pos.map(function(p){
      var flip=p[1]>50?180:0,s=p[2]||1;
      return '<span class="pip" style="--x:'+p[0]+'%;--y:'+p[1]+'%;--s:'+s+';--r:'+flip+'deg"><svg aria-hidden="true"><use href="#s-'+suit+'"/></svg></span>';
    }).join('');
  }
  function courtHTML(c){
    var word=c.rank==='K'?'KING':(c.rank==='Q'?'QUEEN':'JACK');
    return '<span class="court"><span class="cword"><span>'+word+'</span><span>'+word+'</span><span>'+word+'</span></span>'+
      '<svg class="corbit" viewBox="0 0 120 120" fill="none" stroke="currentColor" stroke-width="1.1" aria-hidden="true">'+
      '<ellipse cx="60" cy="60" rx="50" ry="20"/><ellipse cx="60" cy="60" rx="20" ry="50"/>'+
      '<ellipse cx="60" cy="60" rx="50" ry="20" transform="rotate(60 60 60)"/></svg>'+
      '<b>'+c.rank+'</b><svg class="csuit" aria-hidden="true"><use href="#s-'+c.suit+'"/></svg></span>';
  }
  function faceHTML(c){
    if(c.rank==='K'||c.rank==='Q'||c.rank==='J')return courtHTML(c);
    var out='';
    if(c.rank==='A'){
      out+='<span class="orbit-art" aria-hidden="true"><svg viewBox="0 0 120 120" fill="none" stroke="currentColor" stroke-width="1.1">'+
        '<ellipse cx="60" cy="60" rx="52" ry="20"/><ellipse cx="60" cy="60" rx="20" ry="52"/>'+
        '<ellipse cx="60" cy="60" rx="52" ry="20" transform="rotate(60 60 60)"/></svg></span>';
    }
    out+=pipHTML(c.rank,c.suit);
    return out;
  }
  var cards=[];
  DECK.forEach(function(c){
    var a=document.createElement('a');
    a.className='pcard';a.href=c.href;a.dataset.suit=c.suit;
    a.style.setProperty('--suit','var(--suit-'+c.suit+')');
    a.setAttribute('aria-label',c.label+' — '+c.rank+' of '+c.suit+'s');
    a.innerHTML=ixHTML(c,false)+'<span class="face">'+faceHTML(c)+'</span><span class="pcard-label">'+c.label+'</span>'+ixHTML(c,true);
    deck.appendChild(a);cards.push(a);
    a.addEventListener('click',function(){
      sfxFlip();
      var r=a.getBoundingClientRect();
      suitBurst(r.left+r.width/2,r.top+r.height/2);
    });
  });
  function applyFan(i,k){
    var mid=(DECK.length-1)/2;
    var rot=(i-mid)*8,tx=(i-mid)*0.435,ty=Math.abs(i-mid)*0.14+0.02;
    cards[i].style.setProperty('--rot',rot+'deg');
    cards[i].style.setProperty('--tx',tx.toFixed(3));
    cards[i].style.setProperty('--ty',ty.toFixed(3));
    cards[i].style.setProperty('--z',String(10-Math.abs(i-mid)));
    cards[i].style.transitionDelay=((k==null?i:k)*55)+'ms';
  }
  function deal(){
    deck.classList.remove('dealt');
    void deck.offsetWidth;
    requestAnimationFrame(function(){deck.classList.add('dealt');});
  }
  cards.forEach(function(c,i){applyFan(i);});
  setTimeout(deal,420);
  var dealBtn=$('#dealBtn');
  if(dealBtn)dealBtn.addEventListener('click',function(){
    var order=cards.map(function(_,i){return i;});
    for(var i=order.length-1;i>0;i--){
      var j=Math.floor(Math.random()*(i+1)),t=order[i];order[i]=order[j];order[j]=t;
    }
    order.forEach(function(oi,k){applyFan(oi,k);});
    sfxShuffle();deal();
  });
})();

/* ============================================================
   TYPEWRITER — the readme-typing-svg, reborn as a caret
   ============================================================ */
(function(){
  var el=$('#typer');if(!el)return;
  var LINES=['Aspiring Data Scientist','Fine-Tuning LLMs & NLP','Exploring Explainable AI (XAI)','Turning Coffee into Models ☕'];
  if(reduced){el.textContent=LINES[0];return;}
  var li=0,ci=0,del=false;
  function tick(){
    var s=LINES[li];
    if(!del){
      ci++;
      el.textContent=s.slice(0,ci);
      if(ci>=s.length){del=true;setTimeout(tick,1600);return;}
      setTimeout(tick,52);
    }else{
      ci--;
      el.textContent=s.slice(0,ci);
      if(ci<=0){del=false;li=(li+1)%LINES.length;setTimeout(tick,320);return;}
      setTimeout(tick,26);
    }
  }
  setTimeout(tick,900);
})();
})();
</script>
</body>
</html>
