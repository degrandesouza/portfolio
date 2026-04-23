# portfolio
design portfolio
[Portfolio.html](https://github.com/user-attachments/files/26992526/Portfolio.html)
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<meta name="description" content="Degrande Souza — Designer, Estrategista de Conteúdo, Copywriter e Especialista em IA. Uberlândia, MG." />
<meta property="og:title" content="Degrande Souza — Portfólio" />
<title>Degrande Souza — Designer & Estrategista</title>
<link rel="icon" href='data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 40 40"><rect width="40" height="40" rx="10" fill="%23FF6B2B"/><text x="50%25" y="55%25" font-family="Georgia,serif" font-style="italic" font-weight="700" font-size="24" fill="white" text-anchor="middle" dominant-baseline="middle">D</text></svg>' />
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,600;0,700;1,600;1,700&family=Preahvihear&family=DM+Sans:wght@400;500;600&display=swap" rel="stylesheet">
<style>
/* ========== RESET & BASE ========== */
*,*::before,*::after{box-sizing:border-box;margin:0;padding:0}
html{scroll-behavior:smooth}
body{
  font-family:'DM Sans',system-ui,sans-serif;
  font-size:16px;
  line-height:1.6;
  color:#1A1410;
  background:#FFFFFF;
  overflow-x:hidden;
  cursor:none;
}
img{max-width:100%;display:block}
a{color:inherit;text-decoration:none}
button{font-family:inherit;cursor:none;border:none;background:none}
::selection{background:#FF6B2B;color:#fff}

/* ========== TOKENS ========== */
:root{
  --orange:#FF6B2B;
  --orange-light:#FF9A5C;
  --orange-glow:#FF6B2B15;
  --orange-soft:#FF6B2B08;
  --white:#FFFFFF;
  --off-white:#FFF8F4;
  --dark:#0F0A07;
  --text-main:#1A1410;
  --text-muted:#6B6560;
  --text-soft:#999;
}

/* ========== TYPE UTILITIES ========== */
.serif{font-family:'Cormorant Garamond',Georgia,serif;font-style:italic;letter-spacing:-0.02em}
.display{font-family:'Preahvihear',sans-serif;letter-spacing:0.05em}
.section-label{
  font-family:'Preahvihear',sans-serif;
  font-size:12px;
  letter-spacing:0.22em;
  text-transform:uppercase;
  color:var(--orange);
  margin-bottom:20px;
  display:inline-block;
}
.section-label::before{content:"— ";}
.section-label::after{content:" —";}
.h2{
  font-family:'Cormorant Garamond',Georgia,serif;
  font-style:italic;
  font-weight:700;
  font-size:clamp(36px,5vw,56px);
  color:var(--text-main);
  letter-spacing:-0.02em;
  line-height:1.05;
  margin-bottom:16px;
}
.section-sub{
  font-family:'DM Sans',sans-serif;
  font-size:16px;
  color:var(--text-muted);
  max-width:560px;
  margin-bottom:56px;
}

/* ========== CUSTOM CURSOR ========== */
.cursor-ring,.cursor-dot{
  position:fixed;top:0;left:0;pointer-events:none;z-index:9999;
  border-radius:50%;
  transform:translate(-50%,-50%);
  will-change:transform;
  mix-blend-mode:normal;
}
.cursor-ring{
  width:36px;height:36px;
  border:1.5px solid var(--orange);
  transition:width .2s ease,height .2s ease,background .2s ease,opacity .2s ease;
}
.cursor-dot{
  width:6px;height:6px;background:var(--orange);
}
.cursor-ring.hovering{width:58px;height:58px;background:var(--orange-glow);}

/* ========== HEADER ========== */
.header{
  position:fixed;top:0;left:0;right:0;z-index:100;
  padding:18px 48px;
  display:flex;align-items:center;justify-content:space-between;
  background:transparent;
  transition:background .3s ease,box-shadow .3s ease,padding .3s ease,border-color .3s ease;
  border-bottom:1px solid transparent;
}
.header.scrolled{
  background:rgba(255,255,255,0.88);
  backdrop-filter:saturate(160%) blur(14px);
  -webkit-backdrop-filter:saturate(160%) blur(14px);
  box-shadow:0 2px 20px #FF6B2B10;
  padding:14px 48px;
  border-bottom-color:#FF6B2B14;
}
.logo{display:flex;align-items:center;gap:10px}
.logo-mark{
  font-family:'Cormorant Garamond',serif;
  font-style:italic;font-weight:700;
  font-size:30px;color:var(--orange);
  line-height:1;
}
.logo-name{
  font-family:'DM Sans',sans-serif;
  font-size:13px;color:#555;
  letter-spacing:0.02em;
}
.nav{display:flex;align-items:center;gap:6px}
.nav a{
  font-size:14px;color:#3d3631;
  padding:8px 14px;border-radius:999px;
  transition:color .2s ease,background .2s ease;
}
.nav a:hover{color:var(--orange);background:var(--orange-glow)}
.header-right{display:flex;align-items:center;gap:18px}
.lang-switch{
  display:flex;gap:4px;
  padding:4px;
  border:1px solid #FF6B2B20;
  border-radius:999px;
  background:rgba(255,255,255,0.6);
}
.lang-btn{
  font-family:'Preahvihear',sans-serif;
  font-size:11px;letter-spacing:0.08em;
  padding:6px 10px;border-radius:999px;
  color:#6B6560;
  transition:all .2s ease;
}
.lang-btn.active{background:var(--orange-glow);color:var(--orange)}
.btn-hire{
  font-family:'DM Sans',sans-serif;
  font-size:14px;font-weight:500;
  color:#fff;background:var(--orange);
  padding:11px 22px;border-radius:999px;
  transition:transform .25s ease,background .25s ease,box-shadow .25s ease;
}
.btn-hire:hover{transform:translateY(-2px);background:#E85A1F;box-shadow:0 10px 24px #FF6B2B40}
.burger{display:none;flex-direction:column;gap:4px;padding:8px}
.burger span{width:22px;height:2px;background:var(--text-main);border-radius:2px;transition:.3s}
.burger.open span:nth-child(1){transform:translateY(6px) rotate(45deg)}
.burger.open span:nth-child(2){opacity:0}
.burger.open span:nth-child(3){transform:translateY(-6px) rotate(-45deg)}

/* ========== HERO ========== */
.hero{
  position:relative;
  min-height:100vh;
  padding:140px 48px 80px;
  display:flex;align-items:center;
  overflow:hidden;
  background:#fff;
}
.hero::before{
  content:"";position:absolute;top:-10%;right:-10%;
  width:70vw;height:70vw;max-width:900px;max-height:900px;
  background:radial-gradient(circle at center, #FF6B2B22 0%, #FF6B2B0D 35%, transparent 65%);
  pointer-events:none;z-index:0;
}
.hero::after{
  content:"";position:absolute;bottom:-20%;left:-10%;
  width:45vw;height:45vw;max-width:600px;max-height:600px;
  background:radial-gradient(circle at center, #FF9A5C18 0%, transparent 70%);
  pointer-events:none;z-index:0;
}
.hero-grid{
  position:relative;z-index:1;
  max-width:1280px;margin:0 auto;
  display:grid;grid-template-columns:1.1fr 1fr;
  gap:60px;align-items:center;width:100%;
}
.hero-hello{
  font-size:15px;color:var(--text-soft);
  margin-bottom:14px;letter-spacing:0.01em;
}
.hero-name{
  font-family:'Cormorant Garamond',serif;
  font-style:italic;font-weight:700;
  font-size:clamp(64px,9vw,112px);
  line-height:0.95;letter-spacing:-0.035em;
  color:var(--text-main);
}
.hero-name .last{color:var(--orange);display:block}
.hero-accent{
  display:block;width:64px;height:3px;
  background:var(--orange);margin:20px 0;
  border-radius:2px;
}
.typewriter-wrap{
  font-family:'Preahvihear',sans-serif;
  font-size:22px;color:var(--orange);
  letter-spacing:0.04em;
  height:30px;display:flex;align-items:center;
  margin-bottom:24px;
}
.typewriter::after{
  content:"|";color:var(--orange);
  animation:blink 1s steps(1) infinite;
  margin-left:2px;font-weight:100;
}
@keyframes blink{50%{opacity:0}}
.hero-tagline{
  font-family:'Cormorant Garamond',serif;
  font-style:italic;font-weight:600;
  font-size:26px;color:var(--text-muted);
  line-height:1.35;max-width:480px;
  margin-bottom:36px;
}
.hero-ctas{display:flex;gap:14px;flex-wrap:wrap}
.btn{
  font-family:'DM Sans',sans-serif;
  font-size:15px;font-weight:500;
  padding:14px 30px;border-radius:999px;
  transition:transform .25s ease,background .25s ease,box-shadow .25s ease,border-color .25s ease,color .25s ease;
  display:inline-flex;align-items:center;gap:8px;
}
.btn-primary{background:var(--orange);color:#fff;box-shadow:0 8px 24px #FF6B2B30}
.btn-primary:hover{background:#E85A1F;transform:translateY(-2px);box-shadow:0 14px 32px #FF6B2B40}
.btn-outline{background:transparent;color:var(--orange);border:1.5px solid var(--orange)}
.btn-outline:hover{background:var(--orange-glow);transform:translateY(-2px)}

/* avatar stage */
.avatar-stage{
  position:relative;
  width:min(480px,90%);aspect-ratio:1;
  margin:0 auto;
  perspective:1200px;
  will-change:transform;
}
.avatar-core{
  position:absolute;inset:0;
  display:flex;align-items:center;justify-content:center;
  z-index:3;
  will-change:transform;
}
.avatar-circle{
  width:78%;height:78%;
  border-radius:50%;
  background:radial-gradient(circle at 30% 30%, #FFF8F4 0%, #FFE6D6 60%, #FFD1B3 100%);
  box-shadow:
    0 0 0 1px #FF6B2B22,
    0 30px 80px #FF6B2B30,
    inset 0 -20px 40px #FF6B2B10;
  overflow:hidden;
  position:relative;
  display:flex;align-items:flex-end;justify-content:center;
}
.avatar-circle img{
  width:96%;height:auto;
  object-fit:contain;
  filter:drop-shadow(0 18px 30px rgba(255,107,43,0.25));
  transform:translateY(3%);
}
/* orbital rings (CSS 3D) */
.orbit{
  position:absolute;top:50%;left:50%;
  border-radius:50%;
  border:1.5px solid #FF6B2B40;
  transform-style:preserve-3d;
  pointer-events:none;
}
.orbit::before{
  content:"";position:absolute;
  width:10px;height:10px;border-radius:50%;
  background:var(--orange);
  box-shadow:0 0 16px var(--orange);
}
.orbit-1{
  width:105%;height:105%;
  transform:translate(-50%,-50%) rotateX(72deg);
  animation:spin 14s linear infinite;
}
.orbit-1::before{top:-5px;left:50%;margin-left:-5px}
.orbit-2{
  width:118%;height:118%;
  transform:translate(-50%,-50%) rotateX(72deg) rotateY(50deg);
  animation:spin 20s linear infinite reverse;
  border-color:#FF6B2B2E;
}
.orbit-2::before{top:50%;right:-4px;width:8px;height:8px;background:var(--orange-light);box-shadow:0 0 12px var(--orange-light)}
.orbit-3{
  width:130%;height:130%;
  transform:translate(-50%,-50%) rotateX(82deg) rotateZ(20deg);
  animation:spin 28s linear infinite;
  border-color:#FF6B2B22;
  border-style:dashed;
}
.orbit-3::before{bottom:-5px;left:30%;width:6px;height:6px}
@keyframes spin{to{transform:translate(-50%,-50%) rotateX(72deg) rotateZ(360deg)}}
@keyframes spin2{to{transform:translate(-50%,-50%) rotateX(72deg) rotateY(50deg) rotateZ(-360deg)}}
@keyframes spin3{to{transform:translate(-50%,-50%) rotateX(82deg) rotateZ(380deg)}}
.orbit-1{animation-name:spin}
.orbit-2{animation-name:spin2}
.orbit-3{animation-name:spin3}

/* floating spheres */
.sphere{
  position:absolute;border-radius:50%;
  background:radial-gradient(circle at 30% 30%, var(--orange-light), var(--orange));
  box-shadow:0 8px 20px #FF6B2B40;
  z-index:4;
  will-change:transform;
}
.sphere.hollow{background:transparent;border:1.5px solid var(--orange);box-shadow:none}
.sphere.s1{width:14px;height:14px;top:10%;left:-4%;animation:float 6s ease-in-out infinite}
.sphere.s2{width:10px;height:10px;top:28%;right:-2%;animation:float 7.5s ease-in-out infinite .8s}
.sphere.s3{width:8px;height:8px;bottom:20%;left:4%;animation:float 5s ease-in-out infinite .4s}
.sphere.s4{width:18px;height:18px;bottom:6%;right:8%;animation:float 8s ease-in-out infinite 1.2s}
.sphere.s5{width:12px;height:12px;top:50%;left:-6%;animation:float 6.5s ease-in-out infinite .6s}
@keyframes float{
  0%,100%{transform:translate(0,0)}
  50%{transform:translate(6px,-18px)}
}

/* scroll hint */
.scroll-hint{
  position:absolute;bottom:24px;left:50%;transform:translateX(-50%);
  display:flex;flex-direction:column;align-items:center;gap:8px;
  font-family:'Preahvihear',sans-serif;font-size:10px;letter-spacing:0.25em;
  color:var(--text-muted);z-index:2;
}
.scroll-hint .line{
  width:1px;height:36px;background:linear-gradient(to bottom,transparent,var(--orange));
  animation:scrolldown 2s ease-in-out infinite;
}
@keyframes scrolldown{0%,100%{opacity:.3;transform:scaleY(.6);transform-origin:top}50%{opacity:1;transform:scaleY(1)}}

/* ========== SECTION SHELL ========== */
section.block{padding:120px 48px;position:relative}
.container{max-width:1200px;margin:0 auto}
.bg-off{background:var(--off-white)}
.bg-white{background:#fff}
.bg-dark{background:var(--dark);color:#fff}
.bg-dark .h2{color:#fff}
.bg-dark .section-sub{color:#aaa}

/* ========== ABOUT ========== */
.about-grid{display:grid;grid-template-columns:0.9fr 1.1fr;gap:80px;align-items:center}
.about-photo{
  position:relative;aspect-ratio:4/5;
  border-radius:28px;overflow:hidden;
  border:2px solid #FF6B2B30;
  box-shadow:0 25px 70px #FF6B2B1A, 0 2px 0 #fff inset;
}
.about-photo img{width:100%;height:100%;object-fit:cover}
.about-photo::after{
  content:"";position:absolute;inset:0;
  background:linear-gradient(180deg,transparent 60%,#FF6B2B12);
  pointer-events:none;
}
.avail-badge{
  position:absolute;bottom:18px;right:18px;
  background:var(--orange);color:#fff;
  font-family:'DM Sans',sans-serif;font-size:12px;font-weight:500;
  padding:10px 18px;border-radius:999px;
  display:flex;align-items:center;gap:8px;
  box-shadow:0 10px 28px #FF6B2B55;
}
.avail-dot{
  width:8px;height:8px;border-radius:50%;background:#fff;
  animation:pulse 1.8s ease-in-out infinite;
}
@keyframes pulse{0%,100%{opacity:1;transform:scale(1)}50%{opacity:.5;transform:scale(1.4)}}

.about-copy p{
  font-size:16px;line-height:1.8;color:var(--text-main);
  margin-bottom:18px;max-width:560px;
}
.about-copy p + p{color:var(--text-muted)}
.lang-tags{display:flex;flex-wrap:wrap;gap:10px;margin-top:28px}
.lang-chip{
  display:inline-flex;align-items:center;gap:8px;
  border:1px solid #FF6B2B40;border-radius:999px;
  padding:8px 16px;font-size:13px;color:var(--text-main);
  background:#fff;
}
.lang-chip .flag{font-size:14px}
.lang-chip strong{font-weight:500}
.lang-chip em{font-style:normal;color:var(--orange);font-family:'Preahvihear',sans-serif;font-size:11px;letter-spacing:0.08em}

/* ========== SECTORS ========== */
.sectors-grid{
  display:grid;grid-template-columns:repeat(3,1fr);gap:20px;
}
.sector-card{
  background:#fff;border:1px solid #FF6B2B20;border-radius:22px;
  padding:36px 28px;text-align:center;
  transition:transform .3s ease,box-shadow .3s ease,background .3s ease,border-color .3s ease;
  position:relative;overflow:hidden;
}
.sector-card::before{
  content:"";position:absolute;inset:0;
  background:radial-gradient(circle at 50% 0%, #FF6B2B10, transparent 60%);
  opacity:0;transition:opacity .3s ease;
}
.sector-card:hover{
  transform:translateY(-6px);
  box-shadow:0 18px 48px #FF6B2B1F;
  border-color:var(--orange);
  background:#fff;
}
.sector-card:hover::before{opacity:1}
.sector-icon{
  width:56px;height:56px;margin:0 auto 18px;
  display:flex;align-items:center;justify-content:center;
  border-radius:16px;
  background:var(--orange-glow);
  color:var(--orange);
  position:relative;z-index:1;
}
.sector-name{
  font-family:'Cormorant Garamond',serif;font-style:italic;font-weight:700;
  font-size:22px;color:var(--text-main);
  position:relative;z-index:1;line-height:1.2;
}

/* ========== SKILLS ========== */
.skills-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:18px}
.skill-card{
  position:relative;overflow:hidden;
  background:rgba(255,255,255,0.7);
  backdrop-filter:blur(12px);
  -webkit-backdrop-filter:blur(12px);
  border:1px solid rgba(255,107,43,0.15);
  border-radius:22px;padding:32px 28px 28px;
  transition:transform .3s ease,box-shadow .3s ease,border-color .3s ease;
}
.skill-card:hover{
  transform:translateY(-6px);
  box-shadow:0 18px 48px #FF6B2B1F;
  border-color:#FF6B2B50;
}
.skill-num{
  position:absolute;top:6px;right:18px;
  font-family:'Cormorant Garamond',serif;font-style:italic;font-weight:700;
  font-size:72px;color:#FF6B2B14;
  line-height:1;pointer-events:none;
}
.skill-name{
  font-family:'Cormorant Garamond',serif;font-style:italic;font-weight:700;
  font-size:22px;color:var(--text-main);margin-bottom:8px;position:relative;
}
.skill-desc{font-size:13.5px;color:var(--text-muted);line-height:1.6;position:relative}

/* ========== TOOLS ========== */
.tools-grid{
  display:grid;grid-template-columns:repeat(4,1fr);gap:18px;
}
.tool-card{
  border:1px solid #FF6B2B20;border-radius:18px;
  padding:28px 16px;text-align:center;
  background:#fff;
  transition:transform .3s ease,box-shadow .3s ease,background .3s ease;
}
.tool-card:hover{
  transform:translateY(-4px);
  box-shadow:0 14px 36px #FF6B2B1C;
  background:linear-gradient(180deg,#fff, #FFF8F4);
}
.tool-initials{
  font-family:'Cormorant Garamond',serif;font-style:italic;font-weight:700;
  font-size:52px;color:var(--orange);line-height:1;margin-bottom:6px;
}
.tool-name{font-size:13px;color:var(--text-main);letter-spacing:0.02em}

/* ========== EXPERIENCE ========== */
.bg-dark .section-label{color:var(--orange)}
.bg-dark .h2{color:#fff}
.timeline{position:relative;padding-left:36px;margin-top:40px}
.timeline::before{
  content:"";position:absolute;left:6px;top:4px;bottom:4px;
  width:2px;background:linear-gradient(to bottom,var(--orange),#FF6B2B20);
  border-radius:2px;
}
.tl-item{position:relative;padding:0 0 48px 28px}
.tl-item:last-child{padding-bottom:0}
.tl-item::before{
  content:"";position:absolute;left:-36px;top:4px;
  width:14px;height:14px;border-radius:50%;
  background:var(--orange);
  box-shadow:0 0 0 4px rgba(255,107,43,0.15), 0 0 16px rgba(255,107,43,0.6);
}
.tl-item.edu::before{
  background:#fff;border:2px solid var(--orange);
  box-shadow:0 0 0 4px rgba(255,154,92,0.15);
}
.tl-period{font-size:12px;letter-spacing:0.08em;color:var(--orange);text-transform:uppercase;margin-bottom:6px}
.tl-company{
  font-family:'Cormorant Garamond',serif;font-style:italic;font-weight:700;
  font-size:28px;color:#fff;margin-bottom:4px;line-height:1.2;
  display:flex;align-items:center;gap:12px;flex-wrap:wrap;
}
.tl-company .edu-icon{
  width:26px;height:26px;color:var(--orange-light);
  display:inline-flex;align-items:center;justify-content:center;
}
.tl-role{
  font-family:'Preahvihear',sans-serif;font-size:14px;letter-spacing:0.04em;
  color:var(--orange-light);margin-bottom:10px;
}
.tl-detail{font-size:14px;color:#9a9590;line-height:1.65;max-width:560px}

/* ========== CTA ========== */
.cta{
  background:var(--dark);position:relative;overflow:hidden;
  padding:140px 48px 60px;text-align:center;
}
.cta::before{
  content:"";position:absolute;inset:0;
  background:radial-gradient(ellipse 60% 50% at 50% 40%, #FF6B2B22 0%, transparent 70%);
  pointer-events:none;
}
.cta-inner{position:relative;z-index:1;max-width:900px;margin:0 auto}
.cta-title{
  font-family:'Cormorant Garamond',serif;font-style:italic;font-weight:700;
  font-size:clamp(44px,7vw,76px);line-height:1.05;letter-spacing:-0.02em;
  color:#fff;margin-bottom:20px;
}
.cta-title .accent{color:var(--orange);display:block}
.cta-sub{font-size:18px;color:#aaa;max-width:540px;margin:0 auto 48px}
.cta-btns{display:flex;gap:14px;justify-content:center;flex-wrap:wrap}
.btn-white{
  background:transparent;color:#fff;border:2px solid #fff;
}
.btn-white:hover{background:#fff;color:var(--dark)}
.cta-icon{width:18px;height:18px}

.footer{
  margin-top:80px;padding-top:32px;
  border-top:1px solid #ffffff10;
  font-size:13px;color:#555;letter-spacing:0.02em;
  position:relative;z-index:1;
}

/* ========== SCROLL FADE IN ========== */
.reveal{
  opacity:0;transform:translateY(40px);
  transition:opacity .7s cubic-bezier(0.22,1,0.36,1), transform .7s cubic-bezier(0.22,1,0.36,1);
}
.reveal.visible{opacity:1;transform:translateY(0)}

/* ========== RESPONSIVE ========== */
@media (max-width:1199px){
  .header{padding:16px 28px}
  .header.scrolled{padding:12px 28px}
  .hero{padding:130px 28px 80px}
  section.block{padding:100px 28px}
  .hero-grid{grid-template-columns:1fr;gap:40px;text-align:left}
  .avatar-stage{width:min(380px,80%);margin:0 auto}
  .about-grid{grid-template-columns:1fr;gap:48px}
  .about-photo{max-width:420px;margin:0 auto}
  .sectors-grid{grid-template-columns:repeat(3,1fr)}
  .skills-grid{grid-template-columns:repeat(2,1fr)}
  .tools-grid{grid-template-columns:repeat(4,1fr)}
}
@media (max-width:820px){
  .nav,.lang-switch,.btn-hire{display:none}
  .burger{display:flex}
  .hero-grid{gap:32px}
  .sectors-grid{grid-template-columns:repeat(2,1fr)}
  .skills-grid{grid-template-columns:1fr}
  .tools-grid{grid-template-columns:repeat(3,1fr)}
  .cta{padding:100px 24px 40px}
}
@media (max-width:520px){
  body{cursor:auto}
  button{cursor:pointer}
  a{cursor:pointer}
  .cursor-ring,.cursor-dot{display:none}
  .hero{padding:120px 20px 60px}
  section.block{padding:80px 20px}
  .hero-name{font-size:56px}
  .hero-tagline{font-size:22px}
  .sectors-grid{grid-template-columns:1fr}
  .tools-grid{grid-template-columns:repeat(2,1fr)}
  .btn{width:100%;justify-content:center}
  .hero-ctas{flex-direction:column;width:100%}
  .timeline{padding-left:28px}
  .tl-item::before{left:-28px}
}

/* mobile nav drawer */
.mobile-menu{
  position:fixed;inset:0;z-index:90;
  background:rgba(255,255,255,0.98);
  backdrop-filter:blur(20px);
  transform:translateY(-100%);
  transition:transform .4s cubic-bezier(0.22,1,0.36,1);
  padding:100px 32px 32px;
  display:flex;flex-direction:column;gap:8px;
}
.mobile-menu.open{transform:translateY(0)}
.mobile-menu a{
  font-family:'Cormorant Garamond',serif;font-style:italic;font-weight:700;
  font-size:38px;color:var(--text-main);
  padding:10px 0;border-bottom:1px solid #FF6B2B20;
}
.mobile-menu a:hover{color:var(--orange)}
.mobile-menu .mm-lang{display:flex;gap:8px;margin-top:24px}
.mobile-menu .mm-lang .lang-btn{border:1px solid #FF6B2B30}

</style>
</head>
<body>

<div class="cursor-ring"></div>
<div class="cursor-dot"></div>

<!-- ========== HEADER ========== -->
<header class="header" id="header">
  <div class="logo">
    <span class="logo-mark">DS</span>
    <span class="logo-name">Degrande Souza</span>
  </div>
  <nav class="nav">
    <a href="#home" data-i18n="nav_home">Home</a>
    <a href="#about" data-i18n="nav_about">Sobre</a>
    <a href="#skills" data-i18n="nav_skills">Skills</a>
    <a href="#experience" data-i18n="nav_experience">Projetos</a>
    <a href="#contact" data-i18n="nav_contact">Contato</a>
  </nav>
  <div class="header-right">
    <div class="lang-switch">
      <button class="lang-btn active" data-lang="pt">PT</button>
      <button class="lang-btn" data-lang="en">EN</button>
      <button class="lang-btn" data-lang="es">ES</button>
    </div>
    <a href="#contact" class="btn-hire" data-i18n="nav_hire">Contratar</a>
    <button class="burger" id="burger" aria-label="Menu">
      <span></span><span></span><span></span>
    </button>
  </div>
</header>

<div class="mobile-menu" id="mobileMenu">
  <a href="#home" data-i18n="nav_home">Home</a>
  <a href="#about" data-i18n="nav_about">Sobre</a>
  <a href="#skills" data-i18n="nav_skills">Skills</a>
  <a href="#experience" data-i18n="nav_experience">Projetos</a>
  <a href="#contact" data-i18n="nav_contact">Contato</a>
  <div class="mm-lang">
    <button class="lang-btn active" data-lang="pt">PT</button>
    <button class="lang-btn" data-lang="en">EN</button>
    <button class="lang-btn" data-lang="es">ES</button>
  </div>
</div>

<!-- ========== HERO ========== -->
<section class="hero" id="home">
  <div class="hero-grid">
    <div class="hero-text">
      <div class="hero-hello reveal" data-i18n="hero_hello">Olá, eu sou</div>
      <h1 class="hero-name reveal">Degrande<span class="last">Souza.</span></h1>
      <span class="hero-accent reveal"></span>
      <div class="typewriter-wrap reveal"><span class="typewriter" id="typewriter"></span></div>
      <p class="hero-tagline reveal" data-i18n="hero_tagline">Designer desde os 16. Marcas que ficam na memória.</p>
      <div class="hero-ctas reveal">
        <a href="#experience" class="btn btn-primary" data-i18n="hero_cta1">Ver projetos →</a>
        <a href="#contact" class="btn btn-outline" data-i18n="hero_cta2">Falar comigo</a>
      </div>
    </div>
    <div class="hero-visual">
      <div class="avatar-stage" id="avatarStage">
        <div class="orbit orbit-3"></div>
        <div class="orbit orbit-2"></div>
        <div class="orbit orbit-1"></div>
        <div class="avatar-core" id="avatarCore">
          <div class="avatar-circle">
            <img src="assets/avatar-3d.png" alt="Avatar 3D de Degrande" />
          </div>
        </div>
        <div class="sphere s1"></div>
        <div class="sphere s2 hollow"></div>
        <div class="sphere s3"></div>
        <div class="sphere s4 hollow"></div>
        <div class="sphere s5"></div>
      </div>
    </div>
  </div>
  <div class="scroll-hint">
    <span data-i18n="scroll">SCROLL</span>
    <span class="line"></span>
  </div>
</section>

<!-- ========== ABOUT ========== -->
<section class="block bg-off" id="about">
  <div class="container">
    <div class="about-grid">
      <div class="about-photo reveal">
        <img src="assets/photo.jpg" alt="Foto de Degrande Souza" />
        <div class="avail-badge">
          <span class="avail-dot"></span>
          <span data-i18n="available">Disponível para projetos</span>
        </div>
      </div>
      <div class="about-copy reveal">
        <span class="section-label" data-i18n="about_label">SOBRE MIM</span>
        <h2 class="h2" data-i18n="about_title">Minha História</h2>
        <p data-i18n="about_p1">Designer desde os 16 anos, sempre apaixonado pelo universo digital. Construí minha carreira criando estratégias visuais e de conteúdo para grandes empresas em setores como agronegócio, imobiliário, marketing digital, telecom e agências de publicidade — sempre com foco em resultado e impacto real.</p>
        <p data-i18n="about_p2">Sou entusiasta e acadêmico em Inteligência Artificial aplicada à publicidade pela UFU. Integrei IA nos meus processos desde o surgimento do LLaMA e ChatGPT, mantendo-me sempre na vanguarda das ferramentas generativas para potencializar cada projeto.</p>
        <div class="lang-tags">
          <span class="lang-chip"><span class="flag">🇧🇷</span><strong>PT</strong><em data-i18n="lang_native">Nativo</em></span>
          <span class="lang-chip"><span class="flag">🇺🇸</span><strong>EN</strong><em data-i18n="lang_fluent">Fluente</em></span>
          <span class="lang-chip"><span class="flag">🇪🇸</span><strong>ES</strong><em data-i18n="lang_fluent">Fluente</em></span>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- ========== SECTORS ========== -->
<section class="block bg-white">
  <div class="container">
    <div class="reveal">
      <span class="section-label" data-i18n="sectors_label">ONDE JÁ ATUEI</span>
      <h2 class="h2" data-i18n="sectors_title">Setores de Experiência</h2>
      <p class="section-sub" data-i18n="sectors_sub">Marcas e projetos em mercados diversos.</p>
    </div>
    <div class="sectors-grid">
      <!-- 6 cards -->
      <div class="sector-card reveal">
        <div class="sector-icon">
          <svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><rect x="8" y="3" width="8" height="4" rx="1"/><path d="M8 7h8v12a2 2 0 0 1-2 2h-4a2 2 0 0 1-2-2V7z"/><path d="M10 11h4M10 15h4"/></svg>
        </div>
        <div class="sector-name" data-i18n="sector_1">Direct Response Marketing</div>
      </div>
      <div class="sector-card reveal">
        <div class="sector-icon">
          <svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M12 21c-5 0-8-4-8-9 4 0 8 2 8 9z"/><path d="M12 21c5 0 8-4 8-9-4 0-8 2-8 9z"/><path d="M12 21V8"/></svg>
        </div>
        <div class="sector-name" data-i18n="sector_2">Agronegócio</div>
      </div>
      <div class="sector-card reveal">
        <div class="sector-icon">
          <svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M3 11l9-7 9 7v9a1 1 0 0 1-1 1h-5v-6h-6v6H4a1 1 0 0 1-1-1z"/></svg>
        </div>
        <div class="sector-name" data-i18n="sector_3">Imobiliário</div>
      </div>
      <div class="sector-card reveal">
        <div class="sector-icon">
          <svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M3 11v2a1 1 0 0 0 1 1h3l7 5V5L7 10H4a1 1 0 0 0-1 1z"/><path d="M17 8a5 5 0 0 1 0 8"/></svg>
        </div>
        <div class="sector-name" data-i18n="sector_4">Marketing Digital</div>
      </div>
      <div class="sector-card reveal">
        <div class="sector-icon">
          <svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M4 12a8 8 0 0 1 16 0"/><path d="M7 12a5 5 0 0 1 10 0"/><circle cx="12" cy="12" r="1.5" fill="currentColor"/></svg>
        </div>
        <div class="sector-name" data-i18n="sector_5">Telecom</div>
      </div>
      <div class="sector-card reveal">
        <div class="sector-icon">
          <svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M9 18a3 3 0 0 0 6 0v-2h-6v2z"/><path d="M8 14h8a5 5 0 1 0-8 0z"/><path d="M12 2v2M4 6l1.5 1.5M20 6l-1.5 1.5"/></svg>
        </div>
        <div class="sector-name" data-i18n="sector_6">Agências de Publicidade</div>
      </div>
    </div>
  </div>
</section>

<!-- ========== SKILLS ========== -->
<section class="block bg-off" id="skills">
  <div class="container">
    <div class="reveal">
      <span class="section-label" data-i18n="skills_label">O QUE EU FAÇO</span>
      <h2 class="h2" data-i18n="skills_title">Minhas Habilidades</h2>
      <p class="section-sub" data-i18n="skills_sub">Nove disciplinas interligadas — um único sistema de entrega.</p>
    </div>
    <div class="skills-grid" id="skillsGrid"></div>
  </div>
</section>

<!-- ========== TOOLS ========== -->
<section class="block bg-white">
  <div class="container">
    <div class="reveal">
      <span class="section-label" data-i18n="tools_label">COM MAESTRIA EM</span>
      <h2 class="h2" data-i18n="tools_title">Minhas Ferramentas</h2>
      <p class="section-sub" data-i18n="tools_sub">Stack diária — design, vídeo e IA generativa.</p>
    </div>
    <div class="tools-grid" id="toolsGrid"></div>
  </div>
</section>

<!-- ========== EXPERIENCE ========== -->
<section class="block bg-dark" id="experience">
  <div class="container">
    <div class="reveal">
      <span class="section-label" data-i18n="exp_label">TRAJETÓRIA</span>
      <h2 class="h2" data-i18n="exp_title">Experiência</h2>
      <p class="section-sub" data-i18n="exp_sub">Uma década construindo marcas que conversam com o público certo.</p>
    </div>
    <div class="timeline" id="timeline"></div>
  </div>
</section>

<!-- ========== CTA ========== -->
<section class="cta" id="contact">
  <div class="cta-inner">
    <span class="section-label reveal" data-i18n="cta_label">BORA CRIAR</span>
    <h2 class="cta-title reveal">
      <span data-i18n="cta_t1">Vamos criar algo</span>
      <span class="accent" data-i18n="cta_t2">incrível juntos?</span>
    </h2>
    <p class="cta-sub reveal" data-i18n="cta_sub">Aberto a projetos, freelas e parcerias criativas.</p>
    <div class="cta-btns reveal">
      <a href="https://wa.me/SEUNUMERO" class="btn btn-primary" target="_blank" rel="noopener">
        <svg class="cta-icon" viewBox="0 0 24 24" fill="currentColor"><path d="M20.5 3.5A11 11 0 0 0 3.2 17l-1.2 4.5 4.6-1.2A11 11 0 1 0 20.5 3.5zM12 20.3a8.3 8.3 0 0 1-4.2-1.2l-.3-.2-2.7.7.7-2.6-.2-.3A8.3 8.3 0 1 1 12 20.3zm4.7-6.2c-.3-.1-1.5-.7-1.8-.8s-.4-.1-.6.1-.7.8-.8 1-.3.2-.5 0a6.7 6.7 0 0 1-2-1.2 7.4 7.4 0 0 1-1.4-1.7c-.1-.3 0-.4.1-.5l.4-.5.3-.4a.4.4 0 0 0 0-.4l-.7-1.7c-.2-.4-.4-.4-.6-.4h-.5a1 1 0 0 0-.7.3 3 3 0 0 0-.9 2.2 5.2 5.2 0 0 0 1.1 2.7 11.7 11.7 0 0 0 4.5 4 15.1 15.1 0 0 0 1.5.6 3.6 3.6 0 0 0 1.6.1 2.6 2.6 0 0 0 1.7-1.2 2.1 2.1 0 0 0 .1-1.2c-.1-.1-.3-.2-.6-.3z"/></svg>
        <span data-i18n="cta_btn1">Falar no WhatsApp</span>
      </a>
      <a href="mailto:SEU@EMAIL.com" class="btn btn-white">
        <svg class="cta-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><rect x="3" y="5" width="18" height="14" rx="2"/><path d="M3 7l9 6 9-6"/></svg>
        <span data-i18n="cta_btn2">Enviar um e-mail</span>
      </a>
    </div>
    <div class="footer">
      © 2025 Degrande Souza — Uberlândia, MG — <span data-i18n="footer_rights">Todos os direitos reservados</span>
    </div>
  </div>
</section>

<script>
/* ==================== I18N ==================== */
const i18n={
  pt:{
    nav_home:"Home",nav_about:"Sobre",nav_skills:"Skills",nav_experience:"Projetos",nav_contact:"Contato",nav_hire:"Contratar",
    hero_hello:"Olá, eu sou",
    hero_tagline:"Designer desde os 16. Marcas que ficam na memória.",
    hero_cta1:"Ver projetos →",hero_cta2:"Falar comigo",
    scroll:"SCROLL",
    about_label:"SOBRE MIM",about_title:"Minha História",
    about_p1:"Designer desde os 16 anos, sempre apaixonado pelo universo digital. Construí minha carreira criando estratégias visuais e de conteúdo para grandes empresas em setores como agronegócio, imobiliário, marketing digital, telecom e agências de publicidade — sempre com foco em resultado e impacto real.",
    about_p2:"Sou entusiasta e acadêmico em Inteligência Artificial aplicada à publicidade pela UFU. Integrei IA nos meus processos desde o surgimento do LLaMA e ChatGPT, mantendo-me sempre na vanguarda das ferramentas generativas para potencializar cada projeto.",
    lang_native:"Nativo",lang_fluent:"Fluente",
    available:"Disponível para projetos",
    sectors_label:"ONDE JÁ ATUEI",sectors_title:"Setores de Experiência",sectors_sub:"Marcas e projetos em mercados diversos.",
    sector_1:"Direct Response Marketing",sector_2:"Agronegócio",sector_3:"Imobiliário",sector_4:"Marketing Digital",sector_5:"Telecom",sector_6:"Agências de Publicidade",
    skills_label:"O QUE EU FAÇO",skills_title:"Minhas Habilidades",skills_sub:"Nove disciplinas interligadas — um único sistema de entrega.",
    tools_label:"COM MAESTRIA EM",tools_title:"Minhas Ferramentas",tools_sub:"Stack diária — design, vídeo e IA generativa.",
    exp_label:"TRAJETÓRIA",exp_title:"Experiência",exp_sub:"Uma década construindo marcas que conversam com o público certo.",
    cta_label:"BORA CRIAR",cta_t1:"Vamos criar algo",cta_t2:"incrível juntos?",
    cta_sub:"Aberto a projetos, freelas e parcerias criativas.",
    cta_btn1:"Falar no WhatsApp",cta_btn2:"Enviar um e-mail",
    footer_rights:"Todos os direitos reservados",
    typewriter:["Designer","Estrategista de Conteúdo","Copywriter","Editor de Vídeo","Especialista em IA"],
    skills:[
      ["Design para Social Media","Posts, stories e peças que param o scroll"],
      ["Design de Landing Pages","Páginas que convertem visitantes em clientes"],
      ["Design de Carrosséis","Sequências visuais que educam e engajam"],
      ["Edição de Vídeo para Creators","Reels, cortes e edições dinâmicas"],
      ["Estratégia de Conteúdo","Planejamento de conteúdo orientado a resultado"],
      ["Copywriting","Textos que vendem sem parecer que estão vendendo"],
      ["UI Design","Interfaces intuitivas e visualmente memoráveis"],
      ["Design de Embalagem","Identidade visual tátil e presença de prateleira"],
      ["IA Generativa aplicada","Fluxos de trabalho potencializados por IA"]
    ],
    exp_items:[
      {period:"fev/2025 — presente",company:"Black Shark Digital",role:"Diretor de Arte · UI Design & Design de Embalagem",detail:"Autônomo · Liderança criativa, sistema visual e execução de peças para e-commerce e produto."},
      {period:"ago/2022 — presente",company:"Sic Works",role:"Diretor de Arte · Design & Edição de Vídeo",detail:"Remoto · Adobe Illustrator, Espanhol e mais 17 competências aplicadas em campanhas."},
      {period:"mar/2024 — jul/2025",company:"Flashed",role:"Diretor de Arte · Design & Edição de Vídeo",detail:"Autônomo · Direção de conteúdo para creators e marcas em ritmo acelerado."},
      {period:"jan/2022 — set/2022",company:"AVALON",role:"Estagiário de Design",detail:"Uberlândia, MG · Primeira experiência formal em agência — fundamentos de branding e peças."},
      {period:"Em andamento",company:"Universidade Federal de Uberlândia",role:"IA Aplicada à Publicidade",detail:"Formação acadêmica · Pesquisa sobre IA generativa aplicada à comunicação e criação de conteúdo.",edu:true}
    ]
  },
  en:{
    nav_home:"Home",nav_about:"About",nav_skills:"Skills",nav_experience:"Projects",nav_contact:"Contact",nav_hire:"Hire me",
    hero_hello:"Hi, I'm",
    hero_tagline:"Designing since 16. Brands that stick with people.",
    hero_cta1:"See projects →",hero_cta2:"Let's talk",
    scroll:"SCROLL",
    about_label:"ABOUT ME",about_title:"My Story",
    about_p1:"A designer since the age of 16, I've always been passionate about the digital world. I built my career crafting visual and content strategies for companies in agribusiness, real estate, digital marketing, telecom and advertising agencies — always with a sharp focus on measurable impact.",
    about_p2:"I'm both an enthusiast and academic researcher in AI applied to advertising at UFU. I've been integrating AI into my workflow since the first LLaMA and ChatGPT releases — staying at the forefront of generative tools to elevate every project.",
    lang_native:"Native",lang_fluent:"Fluent",
    available:"Available for projects",
    sectors_label:"WHERE I'VE WORKED",sectors_title:"Industry Experience",sectors_sub:"Brands and projects across diverse markets.",
    sector_1:"Direct Response Marketing",sector_2:"Agribusiness",sector_3:"Real Estate",sector_4:"Digital Marketing",sector_5:"Telecom",sector_6:"Advertising Agencies",
    skills_label:"WHAT I DO",skills_title:"My Skillset",skills_sub:"Nine connected disciplines — one delivery system.",
    tools_label:"MASTERY IN",tools_title:"My Toolkit",tools_sub:"Daily stack — design, video and generative AI.",
    exp_label:"JOURNEY",exp_title:"Experience",exp_sub:"A decade building brands that speak to the right audience.",
    cta_label:"LET'S CREATE",cta_t1:"Let's build something",cta_t2:"incredible together?",
    cta_sub:"Open to projects, freelance work and creative partnerships.",
    cta_btn1:"Chat on WhatsApp",cta_btn2:"Send an email",
    footer_rights:"All rights reserved",
    typewriter:["Designer","Content Strategist","Copywriter","Video Editor","AI Specialist"],
    skills:[
      ["Social Media Design","Posts, stories and pieces that stop the scroll"],
      ["Landing Page Design","Pages that turn visitors into customers"],
      ["Carousel Design","Visual sequences that educate and engage"],
      ["Video Editing for Creators","Reels, cuts and dynamic edits"],
      ["Content Strategy","Results-oriented content planning"],
      ["Copywriting","Words that sell without looking like selling"],
      ["UI Design","Intuitive, memorable interfaces"],
      ["Packaging Design","Tactile identity and shelf presence"],
      ["Applied Generative AI","Workflows supercharged by AI"]
    ],
    exp_items:[
      {period:"Feb/2025 — present",company:"Black Shark Digital",role:"Art Director · UI & Packaging Design",detail:"Freelance · Creative leadership, visual system and production for e-commerce and product."},
      {period:"Aug/2022 — present",company:"Sic Works",role:"Art Director · Design & Video Editing",detail:"Remote · Adobe Illustrator, Spanish and 17+ other skills applied across campaigns."},
      {period:"Mar/2024 — Jul/2025",company:"Flashed",role:"Art Director · Design & Video Editing",detail:"Freelance · Content direction for creators and brands at high cadence."},
      {period:"Jan/2022 — Sep/2022",company:"AVALON",role:"Design Intern",detail:"Uberlândia, BR · First agency role — branding fundamentals and production."},
      {period:"Ongoing",company:"Federal University of Uberlândia",role:"AI Applied to Advertising",detail:"Academic program · Research on generative AI applied to communication and content.",edu:true}
    ]
  },
  es:{
    nav_home:"Inicio",nav_about:"Sobre mí",nav_skills:"Skills",nav_experience:"Proyectos",nav_contact:"Contacto",nav_hire:"Contratar",
    hero_hello:"Hola, soy",
    hero_tagline:"Diseñador desde los 16. Marcas que permanecen en la memoria.",
    hero_cta1:"Ver proyectos →",hero_cta2:"Hablemos",
    scroll:"SCROLL",
    about_label:"SOBRE MÍ",about_title:"Mi Historia",
    about_p1:"Diseñador desde los 16 años, apasionado por el universo digital. He construido mi carrera creando estrategias visuales y de contenido para empresas en agronegocio, inmobiliario, marketing digital, telecom y agencias de publicidad — siempre con foco en resultado e impacto real.",
    about_p2:"Soy entusiasta y académico en Inteligencia Artificial aplicada a la publicidad en la UFU. Integré IA en mis procesos desde la llegada de LLaMA y ChatGPT, manteniéndome en la vanguardia de las herramientas generativas para potenciar cada proyecto.",
    lang_native:"Nativo",lang_fluent:"Fluido",
    available:"Disponible para proyectos",
    sectors_label:"DÓNDE HE ACTUADO",sectors_title:"Sectores de Experiencia",sectors_sub:"Marcas y proyectos en mercados diversos.",
    sector_1:"Direct Response Marketing",sector_2:"Agronegocio",sector_3:"Inmobiliario",sector_4:"Marketing Digital",sector_5:"Telecom",sector_6:"Agencias de Publicidad",
    skills_label:"LO QUE HAGO",skills_title:"Mis Habilidades",skills_sub:"Nueve disciplinas conectadas — un sistema único de entrega.",
    tools_label:"MAESTRÍA EN",tools_title:"Mis Herramientas",tools_sub:"Stack diario — diseño, video e IA generativa.",
    exp_label:"TRAYECTORIA",exp_title:"Experiencia",exp_sub:"Una década construyendo marcas que hablan con la audiencia correcta.",
    cta_label:"A CREAR",cta_t1:"Vamos a crear algo",cta_t2:"increíble juntos?",
    cta_sub:"Abierto a proyectos, freelances y colaboraciones creativas.",
    cta_btn1:"Hablar por WhatsApp",cta_btn2:"Enviar un email",
    footer_rights:"Todos los derechos reservados",
    typewriter:["Diseñador","Estratega de Contenido","Copywriter","Editor de Video","Especialista en IA"],
    skills:[
      ["Diseño para Social Media","Posts, stories y piezas que paran el scroll"],
      ["Diseño de Landing Pages","Páginas que convierten visitantes en clientes"],
      ["Diseño de Carruseles","Secuencias visuales que educan y enganchan"],
      ["Edición de Video para Creadores","Reels, cortes y ediciones dinámicas"],
      ["Estrategia de Contenido","Planificación orientada a resultados"],
      ["Copywriting","Textos que venden sin parecer que venden"],
      ["UI Design","Interfaces intuitivas y memorables"],
      ["Diseño de Packaging","Identidad táctil y presencia en estante"],
      ["IA Generativa aplicada","Flujos de trabajo potenciados por IA"]
    ],
    exp_items:[
      {period:"feb/2025 — presente",company:"Black Shark Digital",role:"Director de Arte · UI & Packaging",detail:"Autónomo · Liderazgo creativo, sistema visual y ejecución para e-commerce y producto."},
      {period:"ago/2022 — presente",company:"Sic Works",role:"Director de Arte · Diseño & Edición de Video",detail:"Remoto · Adobe Illustrator, Español y más de 17 competencias aplicadas en campañas."},
      {period:"mar/2024 — jul/2025",company:"Flashed",role:"Director de Arte · Diseño & Edición de Video",detail:"Autónomo · Dirección de contenido para creadores y marcas a ritmo acelerado."},
      {period:"ene/2022 — sep/2022",company:"AVALON",role:"Pasante de Diseño",detail:"Uberlândia, BR · Primera experiencia en agencia — fundamentos de branding."},
      {period:"En curso",company:"Universidad Federal de Uberlândia",role:"IA Aplicada a la Publicidad",detail:"Formación académica · Investigación sobre IA generativa aplicada a comunicación y contenido.",edu:true}
    ]
  }
};

let currentLang="pt";

/* ==================== BUILD DYNAMIC LISTS ==================== */
function buildSkills(){
  const el=document.getElementById("skillsGrid");
  const arr=i18n[currentLang].skills;
  el.innerHTML=arr.map((s,i)=>`
    <div class="skill-card reveal">
      <span class="skill-num">${String(i+1).padStart(2,"0")}</span>
      <div class="skill-name">${s[0]}</div>
      <div class="skill-desc">${s[1]}</div>
    </div>`).join("");
}

function buildTools(){
  const tools=[
    ["Fg","Figma"],["Ps","Photoshop"],["Ai","Illustrator"],["Cc","CapCut"],
    ["11","ElevenLabs"],["Cl","Claude"],["GP","ChatGPT"],["Gm","Gemini"]
  ];
  document.getElementById("toolsGrid").innerHTML=tools.map(t=>`
    <div class="tool-card reveal">
      <div class="tool-initials">${t[0]}</div>
      <div class="tool-name">${t[1]}</div>
    </div>`).join("");
}

function buildTimeline(){
  const arr=i18n[currentLang].exp_items;
  document.getElementById("timeline").innerHTML=arr.map(it=>`
    <div class="tl-item reveal ${it.edu?"edu":""}">
      <div class="tl-period">${it.period}</div>
      <div class="tl-company">
        ${it.edu?'<span class="edu-icon"><svg width="26" height="26" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M2 9l10-5 10 5-10 5z"/><path d="M6 11v4c0 2 3 3 6 3s6-1 6-3v-4"/><path d="M22 9v5"/></svg></span>':""}
        ${it.company}
      </div>
      <div class="tl-role">${it.role}</div>
      <div class="tl-detail">${it.detail}</div>
    </div>`).join("");
  reobserveReveals();
}

/* ==================== LANG SWITCH ==================== */
function setLang(lang){
  currentLang=lang;
  document.querySelectorAll("[data-i18n]").forEach(el=>{
    const key=el.dataset.i18n;
    if(i18n[lang][key]!==undefined) el.textContent=i18n[lang][key];
  });
  document.querySelectorAll(".lang-btn").forEach(b=>{
    b.classList.toggle("active",b.dataset.lang===lang);
  });
  buildSkills();
  buildTimeline();
  // restart typewriter with new words
  if(typewriterInstance) typewriterInstance.restart(i18n[lang].typewriter);
  document.documentElement.lang={pt:"pt-BR",en:"en",es:"es"}[lang];
}

document.querySelectorAll(".lang-btn").forEach(b=>{
  b.addEventListener("click",()=>setLang(b.dataset.lang));
});

/* ==================== TYPEWRITER ==================== */
class Typewriter{
  constructor(el,words){
    this.el=el;this.words=words;this.i=0;this.txt="";this.del=false;
    this.tick();
  }
  restart(words){this.words=words;this.i=0;this.txt="";this.del=false;}
  tick(){
    const word=this.words[this.i%this.words.length];
    if(this.del){
      this.txt=word.substring(0,this.txt.length-1);
    }else{
      this.txt=word.substring(0,this.txt.length+1);
    }
    this.el.textContent=this.txt;
    let delay=this.del?40:80;
    if(!this.del && this.txt===word){delay=1500;this.del=true;}
    else if(this.del && this.txt===""){this.del=false;this.i++;delay=400;}
    setTimeout(()=>this.tick(),delay);
  }
}
let typewriterInstance=null;
window.addEventListener("load",()=>{
  typewriterInstance=new Typewriter(document.getElementById("typewriter"),i18n[currentLang].typewriter);
});

/* ==================== HEADER SCROLL ==================== */
const header=document.getElementById("header");
window.addEventListener("scroll",()=>{
  header.classList.toggle("scrolled",window.scrollY>80);
});

/* ==================== REVEAL ON SCROLL ==================== */
let revealObs=null;
function reobserveReveals(){
  if(revealObs) revealObs.disconnect();
  revealObs=new IntersectionObserver((entries)=>{
    entries.forEach((e,idx)=>{
      if(e.isIntersecting){
        // stagger within a grid
        const parent=e.target.parentElement;
        const siblings=Array.from(parent.querySelectorAll(":scope > .reveal"));
        const idxInParent=siblings.indexOf(e.target);
        e.target.style.transitionDelay=`${Math.max(0,idxInParent)*0.08}s`;
        e.target.classList.add("visible");
        revealObs.unobserve(e.target);
      }
    });
  },{threshold:0.12});
  document.querySelectorAll(".reveal").forEach(el=>revealObs.observe(el));
}

/* ==================== CUSTOM CURSOR (LERP) ==================== */
const ring=document.querySelector(".cursor-ring");
const dot=document.querySelector(".cursor-dot");
let mx=window.innerWidth/2,my=window.innerHeight/2;
let rx=mx,ry=my,dx=mx,dy=my;
document.addEventListener("mousemove",(e)=>{mx=e.clientX;my=e.clientY});
function animCursor(){
  dx+=(mx-dx)*0.5;
  dy+=(my-dy)*0.5;
  rx+=(mx-rx)*0.12;
  ry+=(my-ry)*0.12;
  dot.style.transform=`translate(${dx}px,${dy}px) translate(-50%,-50%)`;
  ring.style.transform=`translate(${rx}px,${ry}px) translate(-50%,-50%)`;
  requestAnimationFrame(animCursor);
}
animCursor();
document.querySelectorAll("a,button,.sector-card,.skill-card,.tool-card").forEach(el=>{
  el.addEventListener("mouseenter",()=>ring.classList.add("hovering"));
  el.addEventListener("mouseleave",()=>ring.classList.remove("hovering"));
});

/* ==================== HERO MOUSE PARALLAX ==================== */
const stage=document.getElementById("avatarStage");
const core=document.getElementById("avatarCore");
const spheres=document.querySelectorAll(".sphere");
let pmx=0,pmy=0,cmx=0,cmy=0;
document.addEventListener("mousemove",(e)=>{
  pmx=(e.clientX/window.innerWidth-0.5)*2;
  pmy=(e.clientY/window.innerHeight-0.5)*2;
});
function animParallax(){
  cmx+=(pmx-cmx)*0.08;
  cmy+=(pmy-cmy)*0.08;
  if(core){
    core.style.transform=`translate(${-cmx*18}px,${-cmy*18}px)`;
  }
  spheres.forEach((s,i)=>{
    const depth=(i%2===0?32:22);
    s.style.setProperty("--px",`${-cmx*depth}px`);
    s.style.setProperty("--py",`${-cmy*depth}px`);
  });
  requestAnimationFrame(animParallax);
}
animParallax();
/* apply parallax offset via translate via animationName trick -- override float anim */
const styleSheet=document.createElement("style");
styleSheet.textContent=`
.sphere{transform:translate(var(--px,0),var(--py,0))}
.sphere.s1,.sphere.s2,.sphere.s3,.sphere.s4,.sphere.s5{animation-name:none}
@keyframes floatP{0%,100%{filter:brightness(1)}50%{filter:brightness(1.1)}}
`;
// Keep floats for y-bob via inner wrapper -- simpler: just apply parallax translate + subtle Y via sin
document.head.appendChild(styleSheet);
let t0=performance.now();
function bobSpheres(){
  const t=(performance.now()-t0)/1000;
  spheres.forEach((s,i)=>{
    const phase=i*0.7;
    const y=Math.sin(t*0.9+phase)*8;
    const x=Math.cos(t*0.6+phase)*3;
    s.style.transform=`translate(calc(var(--px,0px) + ${x}px), calc(var(--py,0px) + ${y}px))`;
  });
  requestAnimationFrame(bobSpheres);
}
bobSpheres();

/* ==================== MOBILE MENU ==================== */
const burger=document.getElementById("burger");
const mmenu=document.getElementById("mobileMenu");
burger.addEventListener("click",()=>{
  burger.classList.toggle("open");
  mmenu.classList.toggle("open");
});
mmenu.querySelectorAll("a").forEach(a=>a.addEventListener("click",()=>{
  burger.classList.remove("open");mmenu.classList.remove("open");
}));

/* ==================== SMOOTH ANCHOR ==================== */
document.querySelectorAll('a[href^="#"]').forEach(a=>{
  a.addEventListener("click",(e)=>{
    const href=a.getAttribute("href");
    if(href.length>1){
      const tgt=document.querySelector(href);
      if(tgt){e.preventDefault();tgt.scrollIntoView({behavior:"smooth",block:"start"});}
    }
  });
});

/* ==================== INIT ==================== */
buildSkills();
buildTools();
buildTimeline();
reobserveReveals();
setLang("pt");
</script>
</body>
</html>
