<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<meta name="theme-color" content="#f7c6e0">
<title>For Maryam 💖</title>
</head>
<body>



<!-- Fonts: if offline, the fallbacks below (cursive / sans-serif) take over gracefully -->
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Dancing+Script:wght@500;600;700&family=Quicksand:wght@400;500;600;700&display=swap" rel="stylesheet">

<style>
/* =====================================================================
   FOUNDATIONS
   ===================================================================== */
:root{
  --ease:cubic-bezier(.65,.05,.36,1);
  --script:'Dancing Script','Brush Script MT','Segoe Script','Apple Chancery',cursive;
  --body:'Quicksand','Nunito','Segoe UI',system-ui,-apple-system,sans-serif;
  --plum:#6b3f78;
  --rose:#ff6fae;
  --lilac:#b87cff;
}
*{box-sizing:border-box;margin:0;padding:0;-webkit-tap-highlight-color:transparent}
html,body{
  height:100%;overflow:hidden;background:#2b1b4a;color:var(--plum);
  font-family:var(--body);touch-action:manipulation;
  -webkit-user-select:none;user-select:none;
  -webkit-text-size-adjust:100%;
}
#stage{position:fixed;top:0;left:0;width:100%;height:100vh;height:100dvh;overflow:hidden}

/* ---------- Slides: 800ms cinematic cross-fade ---------- */
.slide{
  position:absolute;top:0;left:0;width:100%;height:100%;overflow:hidden;
  opacity:0;visibility:hidden;pointer-events:none;transform:scale(1.035);
  transition:opacity .8s var(--ease),transform .8s var(--ease),visibility 0s linear .8s;
  background-size:260% 260%;animation:drift 26s ease-in-out infinite;
}
.slide.active{
  opacity:1;visibility:visible;pointer-events:auto;transform:none;
  transition:opacity .8s var(--ease),transform .8s var(--ease),visibility 0s;
}
@keyframes drift{0%{background-position:0% 30%}50%{background-position:100% 70%}100%{background-position:0% 30%}}

/* Unique palette per slide */
#s1{background-image:linear-gradient(135deg,#ffe0cf 0%,#ffd1e3 30%,#d9e8ff 62%,#fff3df 100%)}
#s2{background-image:linear-gradient(150deg,#ffe0ec 0%,#e4d7ff 40%,#d6ecff 75%,#fde6f3 100%)}
#s3{background-image:linear-gradient(160deg,#b9dcf3 0%,#d6c6f7 45%,#ffd0dd 100%)}
#s4{background-image:radial-gradient(60% 45% at 18% 12%,rgba(255,236,190,.85),transparent 70%),radial-gradient(55% 45% at 85% 20%,rgba(214,190,255,.8),transparent 70%),radial-gradient(70% 55% at 50% 100%,rgba(255,170,190,.85),transparent 70%),linear-gradient(170deg,#ffe3d4 0%,#f6c9e6 45%,#cdbdf5 100%)}
#s5{background-image:linear-gradient(180deg,#120d3a 0%,#2b1b63 42%,#6a3a8f 74%,#c76b9e 100%);color:#fde9f4}

canvas.bg{position:absolute;top:0;left:0;width:100%;height:100%;pointer-events:none;z-index:0}

.content{
  position:relative;z-index:2;width:100%;height:100%;
  display:flex;flex-direction:column;align-items:center;justify-content:center;text-align:center;
  padding:max(58px,calc(env(safe-area-inset-top) + 52px)) 22px 76px;
}

/* Scrolling container (slides 4 & 5) — safe on tiny screens */
.scroll{
  position:relative;z-index:2;width:100%;height:100%;overflow-y:auto;overflow-x:hidden;
  display:flex;-webkit-overflow-scrolling:touch;scrollbar-width:none;
}
.scroll::-webkit-scrollbar{display:none}
.scroll .inner{
  margin:auto;width:min(100%,700px);text-align:center;
  padding:max(64px,calc(env(safe-area-inset-top) + 56px)) 24px 96px;
}

.orn{font-family:var(--script);font-size:1.3rem;letter-spacing:.5em;color:#fff;
  text-shadow:0 0 14px rgba(255,255,255,.9),0 2px 8px rgba(130,70,150,.3);margin-bottom:1.4rem}

/* =====================================================================
   BUTTONS — glow, hover scale, ripple
   ===================================================================== */
.btn{
  position:relative;overflow:hidden;cursor:pointer;border:0;border-radius:999px;
  font-family:var(--body);font-weight:700;font-size:clamp(1rem,3.6vw,1.15rem);letter-spacing:.02em;
  padding:.95em 1.7em;max-width:100%;color:#fff;
  background:linear-gradient(135deg,#ff5fa2 0%,#b36cf5 100%);
  text-shadow:0 1px 6px rgba(120,30,90,.35);
  box-shadow:0 10px 28px rgba(255,111,174,.45),0 0 22px rgba(255,170,215,.6),inset 0 1px 0 rgba(255,255,255,.55);
  animation:glow 2.6s ease-in-out infinite;
  opacity:0;visibility:hidden;margin-top:2rem;
  transition:opacity 1.2s ease,transform .3s ease,filter .3s ease,visibility 0s linear 1.2s;
  -webkit-user-select:none;user-select:none;
}
.btn.show{opacity:1;visibility:visible;transition:opacity 1.2s ease,transform .3s ease,filter .3s ease,visibility 0s}
.btn.show:hover{transform:scale(1.06);filter:brightness(1.06)}
.btn.show:active{transform:scale(.97)}
.btn:focus-visible{outline:3px solid #fff;outline-offset:3px}
@keyframes glow{
  0%,100%{box-shadow:0 10px 28px rgba(255,111,174,.45),0 0 22px rgba(255,170,215,.6),inset 0 1px 0 rgba(255,255,255,.55)}
  50%{box-shadow:0 12px 36px rgba(184,124,255,.55),0 0 40px rgba(255,170,215,.98),inset 0 1px 0 rgba(255,255,255,.55)}
}
.ripple{position:absolute;border-radius:50%;background:rgba(255,255,255,.55);transform:scale(0);
  animation:ripple .65s ease-out forwards;pointer-events:none}
@keyframes ripple{to{transform:scale(1);opacity:0}}

/* =====================================================================
   GLOBAL UI — progress dots, mute toggle, confetti layer
   ===================================================================== */
#dots{position:fixed;left:50%;bottom:calc(24px + env(safe-area-inset-bottom));transform:translateX(-50%);
  display:flex;gap:9px;z-index:30;pointer-events:none}
.dot{display:block;width:7px;height:7px;border-radius:99px;background:rgba(107,63,120,.28);
  transition:all .8s var(--ease)}
.dot.on{width:26px;background:linear-gradient(90deg,#ff6fae,#b87cff);box-shadow:0 0 12px rgba(255,111,174,.7)}
#dots[data-theme="dark"] .dot{background:rgba(255,255,255,.32)}
#dots[data-theme="dark"] .dot.on{background:#fff;box-shadow:0 0 12px rgba(255,255,255,.9)}

#mute{
  position:fixed;top:max(12px,env(safe-area-inset-top));right:max(12px,env(safe-area-inset-right));
  width:46px;height:46px;border-radius:50%;z-index:40;cursor:pointer;font-size:20px;line-height:1;
  border:1px solid rgba(255,255,255,.75);background:rgba(255,255,255,.45);
  -webkit-backdrop-filter:blur(10px);backdrop-filter:blur(10px);
  box-shadow:0 6px 20px rgba(150,80,160,.25);transition:transform .25s,background .3s;
}
#mute:hover{transform:scale(1.1);background:rgba(255,255,255,.65)}
#mute:active{transform:scale(.94)}
#mute:focus-visible{outline:3px solid #fff;outline-offset:2px}

#fx{position:fixed;top:0;left:0;width:100%;height:100%;pointer-events:none;z-index:35}

/* =====================================================================
   SLIDE 1 — opening
   ===================================================================== */
.halo{position:absolute;width:min(86vw,560px);height:min(86vw,560px);border-radius:50%;
  background:radial-gradient(circle,rgba(255,255,255,.8) 0%,rgba(255,205,232,.38) 42%,transparent 70%);
  animation:haloPulse 5.5s ease-in-out infinite}
@keyframes haloPulse{0%,100%{transform:scale(.92);opacity:.8}50%{transform:scale(1.08);opacity:1}}
.tw{position:relative;z-index:1;font-family:var(--script);font-weight:600;
  font-size:clamp(2rem,7.4vw,3.9rem);line-height:1.28;color:#8a4b8f;max-width:15em;
  text-shadow:0 2px 18px rgba(255,255,255,.95),0 0 32px rgba(255,160,205,.55);
  transition:opacity 1.2s ease,transform 1.4s ease,filter 1.2s ease}
.tw .word{display:inline-block;white-space:nowrap}
.tw .ch{position:relative;display:inline-block;opacity:0;transform:translateY(6px);transition:opacity .35s ease,transform .35s ease}
.tw .ch.on{opacity:1;transform:none}
.tw .ch.last::after{content:"";position:absolute;right:-5px;top:.12em;width:2px;height:.95em;background:#c25a9a;
  animation:caret .8s steps(1) infinite}
@keyframes caret{50%{opacity:0}}
#s1.opening .tw{opacity:0;transform:translateY(-18px) scale(1.04);filter:blur(8px)}
#s1.opening .halo{animation:haloOpen 2.4s ease-out forwards}
@keyframes haloOpen{0%{transform:scale(1);opacity:1}100%{transform:scale(2.2);opacity:0}}
#b1{position:relative;z-index:1;margin-top:2.4rem}

/* =====================================================================
   SLIDE 2 — balloon pop game
   ===================================================================== */
#s2 .content{justify-content:flex-start;padding-top:max(58px,calc(env(safe-area-inset-top) + 50px))}
.title{font-family:var(--script);font-weight:700;font-size:clamp(1.9rem,6vw,3rem);color:#8a4b8f;
  text-shadow:0 2px 14px rgba(255,255,255,.95);line-height:1.15}
.hint{font-size:clamp(.88rem,2.4vw,1.05rem);font-weight:600;color:#8d6aa0;margin:.25rem 0 .9rem;min-height:1.4em;transition:opacity .5s}
.tray{display:grid;grid-template-columns:repeat(6,1fr);gap:6px;width:min(100%,420px);margin-bottom:.2rem}
@media (min-width:640px){.tray{gap:12px;width:min(100%,520px)}}
.slot{width:100%;max-width:62px;aspect-ratio:1/1;margin:0 auto;display:flex;align-items:center;justify-content:center;
  border-radius:50%;border:1.5px dashed rgba(138,75,143,.35);transition:all .5s ease}
.slot svg{display:block;width:80%;height:80%;overflow:visible}
.slot.filled{border:1.5px solid rgba(255,255,255,.95);background:rgba(255,255,255,.78);
  box-shadow:0 4px 16px var(--c,rgba(255,111,174,.35));animation:slotPop .6s cubic-bezier(.2,1.5,.4,1)}
@keyframes slotPop{0%{transform:scale(.5)}100%{transform:scale(1)}}
.tray.complete .slot.filled{animation:slotGlow 2.4s ease-in-out infinite}
@keyframes slotGlow{0%,100%{transform:translateY(0)}50%{transform:translateY(-4px);box-shadow:0 9px 22px var(--c)}}

.arena{position:relative;flex:1;width:100%;max-width:1100px;min-height:0}
.play,.endstack{position:absolute;top:0;left:0;width:100%;height:100%}
.balloon{position:absolute;top:0;left:0;cursor:pointer;will-change:transform;
  filter:drop-shadow(0 8px 12px rgba(214,90,160,.33));touch-action:manipulation}
.balloon .b-in{width:100%;height:100%;animation:bIn .9s cubic-bezier(.2,1.4,.4,1) both;animation-delay:calc(var(--k) * .12s)}
.balloon svg{display:block;width:100%;height:100%;overflow:visible}
.balloon .b-in.popping{animation:popAnim .18s ease-out forwards;pointer-events:none}
@keyframes bIn{0%{transform:scale(0);opacity:0}100%{transform:scale(1);opacity:1}}
@keyframes popAnim{0%{transform:scale(1);opacity:1}100%{transform:scale(1.45);opacity:0}}

.popword{position:absolute;z-index:6;white-space:nowrap;pointer-events:none;
  font-family:var(--script);font-weight:700;font-size:clamp(2.1rem,7.5vw,3.4rem);color:#8a3f8f;
  transform:translate(-50%,-50%) scale(.2);opacity:0;
  transition:transform .55s cubic-bezier(.2,1.5,.4,1),opacity .35s ease}
.popword.in{opacity:1;transform:translate(-50%,-50%) scale(1)}
.popword.fly{opacity:0;transform:translate(-50%,-50%) scale(.45);
  transition:left .9s var(--ease),top .9s var(--ease),transform .9s var(--ease),opacity .3s ease .6s}

.popword svg{display:block;width:clamp(84px,24vw,130px);height:auto;
  filter:drop-shadow(0 8px 14px var(--g,#ff6fa2)) drop-shadow(0 0 16px rgba(255,255,255,.9))}
.endstack{display:flex;flex-direction:column;align-items:center;justify-content:center;gap:.7rem;pointer-events:none}
.giftwrap{position:relative;isolation:isolate;width:clamp(96px,22vh,150px);aspect-ratio:160/170;
  opacity:0;transform:translateY(45vh) scale(.5);pointer-events:none}
.giftwrap::before{content:"";position:absolute;top:-35%;left:-35%;width:170%;height:170%;z-index:-1;border-radius:50%;pointer-events:none;
  background:radial-gradient(circle,rgba(255,232,170,.85) 0%,rgba(255,160,210,.36) 45%,transparent 70%);
  animation:haloPulse 2.8s ease-in-out infinite}
.giftwrap.rise{animation:giftRise 1.7s cubic-bezier(.2,.9,.25,1.12) forwards;pointer-events:auto}
@keyframes giftRise{
  0%{opacity:0;transform:translateY(45vh) scale(.5)}
  70%{opacity:1;transform:translateY(-14px) scale(1.06)}
  100%{opacity:1;transform:none}
}
.gift{position:relative;display:block;width:100%;height:100%;padding:0;border:0;background:none;cursor:pointer}
.gift svg{width:100%;height:100%;overflow:visible;filter:drop-shadow(0 10px 18px rgba(255,105,170,.45))}
.giftwrap.idle:not(.open) .gift{animation:bob 2.2s ease-in-out infinite}
@keyframes bob{0%,100%{transform:translateY(0) rotate(0)}30%{transform:translateY(-8px) rotate(-2deg)}60%{transform:translateY(-4px) rotate(2deg)}}
.lid{transform-box:fill-box;transform-origin:50% 100%;
  transition:transform .9s cubic-bezier(.2,.9,.25,1.2),opacity .9s ease}
.giftwrap.open .lid{transform:translate(18px,-58px) rotate(18deg);opacity:0}
.beam{position:absolute;left:50%;top:42%;width:170%;height:170%;margin:-85% 0 0 -85%;border-radius:50%;pointer-events:none;
  background:radial-gradient(circle,rgba(255,246,205,.95),rgba(255,170,215,.4) 42%,transparent 66%);transform:scale(0);opacity:0}
.giftwrap.open .beam{animation:beam 1.8s ease-out forwards}
@keyframes beam{0%{transform:scale(0);opacity:1}100%{transform:scale(1.4);opacity:0}}
.inheart{position:absolute;left:50%;top:30%;width:46%;z-index:2;pointer-events:none;
  transform:translate(-50%,0) scale(.3);opacity:0;
  filter:drop-shadow(0 0 12px #ff8cc6) drop-shadow(0 0 26px #ffd0e8);
  transition:transform 1.3s cubic-bezier(.2,1.2,.3,1) .25s,opacity .6s ease .25s}
.giftwrap.open .inheart{opacity:1;transform:translate(-50%,-75%) scale(1);animation:beat 1.6s ease-in-out 1.6s infinite}
@keyframes beat{0%,100%{transform:translate(-50%,-75%) scale(1)}50%{transform:translate(-50%,-78%) scale(1.12)}}

.stext{display:grid;justify-items:center;text-align:center;width:min(100%,640px)}
.stext>*{grid-area:1/1}
.ghint{align-self:center;font-weight:700;color:#8a4b8f;opacity:0;transition:opacity .8s ease}
.ghint.show{opacity:1;animation:pulseText 1.9s ease-in-out infinite}
@keyframes pulseText{0%,100%{opacity:.55}50%{opacity:1}}
.msg{font-family:var(--script);font-weight:700;font-size:clamp(1.6rem,5.6vw,2.7rem);line-height:1.25;color:#8a3f8f;
  text-shadow:0 2px 16px rgba(255,255,255,.95),0 0 26px rgba(255,150,205,.5);
  opacity:0;transform:translateY(12px);transition:opacity 1.4s ease,transform 1.4s ease}
.msg.show{opacity:1;transform:none}
#b2{margin-top:.8rem;pointer-events:auto}

/* =====================================================================
   SLIDE 3 — cycling quotes
   ===================================================================== */
.qstage{display:grid;width:min(94%,780px)}
.q{grid-area:1/1;align-self:center;font-family:var(--script);font-weight:600;
  font-size:clamp(1.65rem,5.3vw,2.9rem);line-height:1.38;color:#5a3374;
  text-shadow:0 2px 20px rgba(255,255,255,.75);
  opacity:0;transform:translateY(14px) scale(.985);filter:blur(6px);
  transition:opacity 1.1s ease,transform 1.1s var(--ease),filter 1.1s ease}
.q.in{opacity:1;transform:none;filter:none;transition:opacity 1.4s ease,transform 1.4s var(--ease),filter 1.4s ease}
.qdots{display:flex;gap:8px;margin-top:2rem}
.qd{display:block;width:6px;height:6px;border-radius:50%;background:rgba(90,51,116,.25);transition:all .8s ease}
.qd.on{background:#fff;box-shadow:0 0 10px #fff;transform:scale(1.3)}
#b3{margin-top:1.8rem}
/* flower bouquets in the four corners */
.corner{position:absolute;width:clamp(96px,25vw,260px);aspect-ratio:1/1;z-index:1;pointer-events:none}
.corner svg{display:block;width:100%;height:100%;overflow:visible;transform-origin:0 0;opacity:0;transform:scale(.7)}
.corner.tl{top:0;left:0}
.corner.tr{top:0;right:0;transform:scaleX(-1)}
.corner.bl{bottom:0;left:0;transform:scaleY(-1)}
.corner.br{bottom:0;right:0;transform:scale(-1,-1)}
#s3.active .corner svg{animation:bloom 1.9s var(--ease) .5s forwards,sway 7s ease-in-out 2.4s infinite}
#s3.active .corner.tr svg{animation-delay:.75s,2.7s}
#s3.active .corner.bl svg{animation-delay:1s,3s}
#s3.active .corner.br svg{animation-delay:1.25s,3.3s}
@keyframes bloom{to{opacity:1;transform:none}}
@keyframes sway{0%,100%{rotate:0deg}50%{rotate:2.6deg}}

/* =====================================================================
   SLIDE 4 — long poem
   ===================================================================== */
.sun{position:absolute;left:50%;bottom:-30%;width:min(140vw,1100px);height:min(140vw,1100px);transform:translateX(-50%);
  border-radius:50%;pointer-events:none;z-index:1;
  background:radial-gradient(circle,rgba(255,243,196,.85) 0%,rgba(255,200,150,.35) 38%,transparent 66%);
  animation:haloPulse 8s ease-in-out infinite}
.para p{margin-bottom:1.5em;font-family:var(--body);font-weight:600;color:#5b2a3c;
  font-size:clamp(1.05rem,2.7vw,1.45rem);line-height:1.9;text-shadow:0 1px 14px rgba(255,235,215,.8)}
.para .ln{opacity:0;transition:opacity 1.9s ease,transform 1.9s ease}
.para .ln.on{opacity:1}
.para .emph{margin-top:1.8em}
.para .emph .ln{display:block;margin:.25em 0;font-family:var(--script);font-weight:700;
  font-size:clamp(1.65rem,5.2vw,2.5rem);line-height:1.35;color:#b0326a;transform:translateY(10px);
  text-shadow:0 0 22px rgba(255,255,255,.85)}
.para .emph .ln.on{transform:none}
#b4{margin-top:.6rem}
#s4.active .corner svg{animation:bloom 1.9s var(--ease) .6s forwards,sway 7s ease-in-out 2.5s infinite}
#s4.active .corner.br svg{animation-delay:.9s,2.8s}

/* =====================================================================
   SLIDE 5 — birthday
   ===================================================================== */
.hb{font-family:var(--script);font-weight:700;font-size:clamp(2.7rem,10.5vw,6rem);line-height:1.12;color:#fff5fb;
  text-shadow:0 0 18px rgba(255,160,210,.95),0 0 44px rgba(190,120,255,.75);margin-bottom:1.6rem}
.hb .word{display:inline-block;white-space:nowrap}
.hb .l{display:inline-block;opacity:0;transform:translateY(40px) scale(.6) rotate(-6deg)}
.hb.go .l{animation:letterIn .9s cubic-bezier(.2,1.2,.3,1) forwards,wave 3.4s ease-in-out infinite;
  animation-delay:calc(var(--i) * 70ms),calc(1.6s + var(--i) * 110ms)}
@keyframes letterIn{to{opacity:1;transform:none}}
@keyframes wave{0%,100%{transform:translateY(0)}50%{transform:translateY(-8px)}}
.wish{font-weight:600;font-size:clamp(1.05rem,2.7vw,1.4rem);line-height:1.85;color:#fde9f4;max-width:34em;margin:0 auto;
  text-shadow:0 0 18px rgba(120,60,160,.6);opacity:0;transform:translateY(14px);transition:opacity 2.6s ease,transform 2.6s ease}
.wish.show{opacity:1;transform:none}
.bestie{display:block;margin-top:.7em;font-family:var(--script);font-weight:700;font-size:clamp(1.6rem,5vw,2.4rem);color:#ffd3ea;line-height:1.3}
.sign{margin-top:1.8rem;font-family:var(--script);font-weight:600;font-size:clamp(1.55rem,5vw,2.4rem);color:#ffd6ea;
  text-shadow:0 0 16px rgba(255,150,205,.8)}
.sign span{display:inline-block;clip-path:inset(-25% 100% -25% -5%)}
.sign .s2{font-weight:700;font-size:1.25em;color:#fff;margin-left:.2em}
.sign.show .s1{animation:write 2.3s ease-in-out forwards}
.sign.show .s2{animation:write 1.3s ease-in-out 2.2s forwards}
@keyframes write{to{clip-path:inset(-25% -8% -25% -5%)}}
#b5{margin-top:2.2rem}
.foot{position:absolute;left:0;right:0;bottom:calc(5px + env(safe-area-inset-bottom));z-index:5;text-align:center;
  font-size:.68rem;letter-spacing:.09em;color:rgba(255,255,255,.62);pointer-events:none}

/* =====================================================================
   SLIDE 4b — the day you were born (night turning to dawn)
   ===================================================================== */
#s4b{background-image:linear-gradient(180deg,#0e1838 0%,#27346b 38%,#7a5aa6 72%,#f0a98f 100%);color:#f3e9ff}
#s4b .orn{margin-bottom:1.3rem;font-size:1.5rem;letter-spacing:.18em;color:#ffe3f0}
#s4b .para p{color:#f1e7ff;text-shadow:0 1px 16px rgba(20,10,60,.55)}
#s4b .para .emph .ln{color:#ffd9ec;text-shadow:0 0 22px rgba(255,170,215,.8),0 0 40px rgba(255,200,150,.45)}
.hfig{width:min(54vw,230px);margin:0 auto 1rem;aspect-ratio:200/180;max-width:100%}
.hfig svg{display:block;width:100%;
