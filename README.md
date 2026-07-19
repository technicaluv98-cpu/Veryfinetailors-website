<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Very Fine Tailors — Bespoke Tailoring &amp; Custom Stitching in Sangaria</title>
<meta name="description" content="Very Fine Tailors, Sangaria — premium custom suit, shirt, pant &amp; ladies tailoring, alterations, wedding wear and uniform stitching. Book a fitting on WhatsApp today.">
<meta name="keywords" content="tailor sangaria, tailoring shop, custom suit stitching, ladies tailoring, alterations, wedding wear tailor, uniform stitching, Very Fine Tailors">
<meta property="og:title" content="Very Fine Tailors — Bespoke Tailoring &amp; Custom Stitching">
<meta property="og:description" content="Professional tailoring, custom stitching, alterations and fitting for men, women and children. Gurunanak Basti, Sangaria.">
<meta property="og:type" content="business.business">
<link rel="icon" href="data:image/svg+xml,<svg xmlns=%22http://www.w3.org/2000/svg%22 viewBox=%220 0 100 100%22><text y=%22.9em%22 font-size=%2290%22>✂️</text></svg>">

<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Fraunces:ital,opsz,wght@0,9..144,300;0,9..144,400;0,9..144,500;0,9..144,600;0,9..144,700;1,9..144,400;1,9..144,500&family=Manrope:wght@400;500;600;700;800&family=Space+Mono:wght@400;700&display=swap" rel="stylesheet">

<style>
  /* ============ TOKENS ============ */
  :root{
    --ink:#12141c;
    --ink-soft:#1b1e29;
    --ivory:#f6f1e8;
    --ivory-dim:#ece4d4;
    --wine:#7a2436;
    --wine-bright:#9c3247;
    --brass:#b28a4d;
    --brass-light:#d9b877;
    --charcoal:#2b2e36;
    --thread:#c9a86a;
    --line: rgba(246,241,232,0.14);
    --line-dark: rgba(18,20,28,0.1);

    --f-display: 'Fraunces', serif;
    --f-body: 'Manrope', sans-serif;
    --f-mono: 'Space Mono', monospace;

    --container: 1180px;
    --radius: 2px;
    --ease: cubic-bezier(.22,1,.36,1);
  }

  *,*::before,*::after{box-sizing:border-box;}
  html{scroll-behavior:smooth;}
  @media (prefers-reduced-motion: reduce){
    html{scroll-behavior:auto;}
    *,*::before,*::after{animation-duration:0.001ms !important; animation-iteration-count:1 !important; transition-duration:0.001ms !important;}
  }

  body{
    margin:0;
    font-family:var(--f-body);
    background:var(--ivory);
    color:var(--charcoal);
    -webkit-font-smoothing:antialiased;
    overflow-x:hidden;
  }

  img{max-width:100%; display:block;}
  a{color:inherit;text-decoration:none;}
  ul{list-style:none;margin:0;padding:0;}
  button{font-family:inherit;cursor:pointer;}
  h1,h2,h3,h4{margin:0; font-family:var(--f-display); font-weight:500; letter-spacing:-0.01em;}
  p{margin:0;}

  .container{max-width:var(--container); margin:0 auto; padding:0 28px;}
  .eyebrow{
    font-family:var(--f-mono); font-size:11.5px; letter-spacing:0.18em; text-transform:uppercase;
    color:var(--wine); display:flex; align-items:center; gap:10px; margin-bottom:18px; font-weight:700;
  }
  .eyebrow::before{content:""; width:26px; height:1px; background:var(--wine);}
  section{position:relative; padding:120px 0;}
  @media (max-width:768px){ section{padding:76px 0;} .container{padding:0 20px;} }

  /* ============ STITCH DIVIDER (signature element) ============ */
  .stitch-divider{
    width:100%; height:34px; overflow:hidden; position:relative;
  }
  .stitch-divider svg{width:100%; height:100%; display:block;}
  .stitch-divider path{
    fill:none; stroke:var(--brass); stroke-width:2; stroke-dasharray:9 9;
    stroke-linecap:round;
  }

  /* running stitch progress bar fixed at very top */
  #stitch-progress{
    position:fixed; top:0; left:0; width:100%; height:3px; z-index:9999; background:transparent;
  }
  #stitch-progress-fill{
    height:100%; width:0%; background:repeating-linear-gradient(90deg, var(--brass) 0 8px, transparent 8px 14px);
    transition: width 0.1s linear;
  }

  /* ============ NAVBAR ============ */
  header.nav{
    position:fixed; top:3px; left:0; right:0; z-index:1000;
    padding:20px 0; transition:all .4s var(--ease);
  }
  header.nav.scrolled{
    padding:12px 0;
    background:rgba(18,20,28,0.72);
    backdrop-filter: blur(18px) saturate(160%);
    -webkit-backdrop-filter: blur(18px) saturate(160%);
    border-bottom:1px solid var(--line);
  }
  .nav-inner{display:flex; align-items:center; justify-content:space-between; max-width:var(--container); margin:0 auto; padding:0 28px;}
  .logo{display:flex; align-items:center; gap:10px; font-family:var(--f-display); font-size:22px; color:var(--ivory); letter-spacing:0.01em;}
  .logo .mark{
    width:34px;height:34px;border:1px solid var(--brass); border-radius:50%; display:flex; align-items:center; justify-content:center;
    font-family:var(--f-mono); font-size:13px; color:var(--brass); flex-shrink:0;
  }
  .logo b{font-weight:600;}
  .logo span{color:var(--brass-light); font-style:italic; font-weight:400;}

  nav.links{display:flex; gap:34px; align-items:center;}
  nav.links a{
    font-size:13.5px; color:var(--ivory-dim); font-weight:500; letter-spacing:0.02em; position:relative; padding:4px 0;
  }
  nav.links a::after{
    content:""; position:absolute; left:0; bottom:0; width:0; height:1px; background:var(--brass-light); transition:width .3s var(--ease);
  }
  nav.links a:hover::after{width:100%;}
  nav.links a:hover{color:var(--ivory);}

  .nav-cta{
    display:flex; align-items:center; gap:10px; background:var(--wine); color:var(--ivory)!important; padding:11px 20px;
    font-size:13px; font-weight:600; border:1px solid var(--wine-bright); letter-spacing:0.02em; transition:all .3s var(--ease);
  }
  .nav-cta:hover{background:var(--wine-bright); transform:translateY(-1px);}
  .burger{display:none; flex-direction:column; gap:5px; background:none; border:none; padding:6px;}
  .burger span{width:24px;height:2px;background:var(--ivory);display:block;}
  @media (max-width:960px){
    nav.links{position:fixed; top:0; right:0; height:100vh; width:min(320px,84vw); background:var(--ink); flex-direction:column;
      justify-content:center; align-items:flex-start; padding:40px; gap:28px; transform:translateX(100%); transition:transform .45s var(--ease); border-left:1px solid var(--line);}
    nav.links.open{transform:translateX(0);}
    nav.links a{font-size:18px;}
    .burger{display:flex;}
    .nav-cta{display:none;}
  }

  /* ============ HERO ============ */
  .hero{
    min-height:100svh; display:flex; align-items:center; position:relative;
    background:
      radial-gradient(ellipse 900px 500px at 82% 8%, rgba(122,36,54,0.35), transparent 60%),
      radial-gradient(ellipse 700px 600px at 10% 100%, rgba(178,138,77,0.18), transparent 60%),
      linear-gradient(160deg, #0e0f15 0%, var(--ink) 45%, #181a24 100%);
    overflow:hidden; padding-top:120px;
  }
  .hero::before{ /* woven fabric texture */
    content:""; position:absolute; inset:0; opacity:0.5; pointer-events:none;
    background-image:
      repeating-linear-gradient(0deg, rgba(255,255,255,0.018) 0 1px, transparent 1px 3px),
      repeating-linear-gradient(90deg, rgba(255,255,255,0.018) 0 1px, transparent 1px 3px);
  }
  .hero-grid{
    display:grid; grid-template-columns:1.1fr 0.9fr; gap:40px; align-items:center;
    max-width:var(--container); margin:0 auto; padding:0 28px; position:relative; z-index:2;
  }
  @media (max-width:960px){ .hero-grid{grid-template-columns:1fr;} }

  .hero-eyebrow{
    font-family:var(--f-mono); font-size:12px; letter-spacing:0.22em; text-transform:uppercase; color:var(--brass-light);
    display:inline-flex; align-items:center; gap:10px; margin-bottom:26px; opacity:0; animation:fadeUp .8s var(--ease) .1s forwards;
  }
  .hero-eyebrow .dot{width:6px;height:6px;border-radius:50%; background:var(--wine-bright); box-shadow:0 0 0 4px rgba(122,36,54,0.25);}

  .hero h1{
    font-size:clamp(42px, 6vw, 76px); line-height:1.02; color:var(--ivory); font-weight:500;
    opacity:0; animation:fadeUp .9s var(--ease) .22s forwards;
  }
  .hero h1 em{font-style:italic; color:var(--brass-light); font-weight:400;}
  .hero p.lead{
    margin-top:26px; font-size:18px; line-height:1.7; color:rgba(246,241,232,0.68); max-width:480px;
    opacity:0; animation:fadeUp .9s var(--ease) .36s forwards;
  }
  .hero-cta{display:flex; gap:16px; margin-top:42px; flex-wrap:wrap; opacity:0; animation:fadeUp .9s var(--ease) .5s forwards;}

  .btn{
    display:inline-flex; align-items:center; gap:10px; padding:16px 30px; font-size:14.5px; font-weight:600;
    letter-spacing:0.02em; border-radius:1px; transition:all .35s var(--ease); border:1px solid transparent; white-space:nowrap;
  }
  .btn-primary{background:var(--brass); color:var(--ink);}
  .btn-primary:hover{background:var(--brass-light); transform:translateY(-2px); box-shadow:0 14px 30px -10px rgba(178,138,77,0.5);}
  .btn-ghost{border-color:rgba(246,241,232,0.3); color:var(--ivory);}
  .btn-ghost:hover{border-color:var(--ivory); background:rgba(246,241,232,0.06); transform:translateY(-2px);}
  .btn-wine{background:var(--wine); color:var(--ivory);}
  .btn-wine:hover{background:var(--wine-bright); transform:translateY(-2px); box-shadow:0 14px 30px -10px rgba(122,36,54,0.6);}
  .btn svg{width:17px;height:17px;flex-shrink:0;}

  .hero-stats{display:flex; gap:36px; margin-top:64px; opacity:0; animation:fadeUp .9s var(--ease) .64s forwards;}
  .hero-stats div{border-left:1px solid rgba(246,241,232,0.18); padding-left:16px;}
  .hero-stats b{display:block; font-family:var(--f-display); font-size:28px; color:var(--ivory);}
  .hero-stats span{font-size:12px; color:rgba(246,241,232,0.55); letter-spacing:0.03em;}

  @keyframes fadeUp{ from{opacity:0; transform:translateY(22px);} to{opacity:1; transform:translateY(0);} }

  /* hero visual: layered fabric swatch card */
  .hero-visual{position:relative; height:560px; opacity:0; animation:fadeUp 1s var(--ease) .3s forwards;}
  @media (max-width:960px){ .hero-visual{height:420px; margin-top:20px;} }
  .swatch-card{
    position:absolute; border-radius:4px; overflow:hidden; box-shadow:0 40px 80px -24px rgba(0,0,0,0.6);
    border:1px solid rgba(246,241,232,0.14);
  }
  .swatch-card img{width:100%; height:100%; object-fit:cover;}
  .swatch-1{width:78%; height:78%; top:0; right:0; z-index:2;}
  .swatch-2{width:52%; height:46%; bottom:0; left:0; z-index:3; box-shadow:0 30px 60px -18px rgba(0,0,0,0.7);}
  .measure-tag{
    position:absolute; top:10%; left:-6%; z-index:4; background:rgba(18,20,28,0.82); backdrop-filter:blur(10px);
    border:1px solid rgba(178,138,77,0.4); padding:14px 18px; font-family:var(--f-mono); font-size:11px; color:var(--brass-light);
    letter-spacing:0.05em; box-shadow:0 20px 40px -14px rgba(0,0,0,0.5);
  }
  .measure-tag b{display:block; font-family:var(--f-display); font-size:20px; color:var(--ivory); font-style:italic;}
  @media (max-width:960px){ .measure-tag{left:0;} }

  /* ============ ABOUT ============ */
  .about{background:var(--ivory);}
  .about-grid{display:grid; grid-template-columns:0.9fr 1.1fr; gap:80px; align-items:center;}
  @media (max-width:900px){ .about-grid{grid-template-columns:1fr; gap:44px;} }
  .about-media{position:relative;}
  .about-media img{border-radius:3px; width:100%; height:520px; object-fit:cover; box-shadow:0 30px 60px -20px rgba(18,20,28,0.25);}
  .about-badge{
    position:absolute; bottom:-28px; right:-20px; background:var(--wine); color:var(--ivory); padding:24px 26px;
    max-width:220px; font-family:var(--f-display); font-size:15px; line-height:1.5; box-shadow:0 24px 50px -18px rgba(122,36,54,0.5);
  }
  @media (max-width:560px){ .about-badge{position:static; margin-top:18px; max-width:none;} }
  .about-badge b{display:block; font-size:34px; margin-bottom:4px;}
  .about h2{font-size:clamp(30px,4vw,46px); line-height:1.14; margin-bottom:22px;}
  .about h2 em{color:var(--wine); font-style:italic;}
  .about p{font-size:16.5px; line-height:1.8; color:#4b4f57; max-width:520px;}
  .about p + p{margin-top:16px;}
  .about-list{margin-top:34px; display:grid; grid-template-columns:1fr 1fr; gap:18px;}
  .about-list li{display:flex; gap:12px; align-items:flex-start; font-size:14.5px; font-weight:600; color:var(--charcoal);}
  .about-list svg{flex-shrink:0; width:18px;height:18px; color:var(--wine); margin-top:1px;}

  /* ============ REVEAL ANIMATION ============ */
  .reveal{opacity:0; transform:translateY(36px); transition:opacity .8s var(--ease), transform .8s var(--ease);}
  .reveal.in{opacity:1; transform:translateY(0);}
  .stagger.in > *{transition-delay:calc(var(--i,0) * 90ms);}

  /* ============ SECTION HEADER ============ */
  .sec-head{max-width:640px; margin-bottom:64px;}
  .sec-head.center{margin-left:auto; margin-right:auto; text-align:center;}
  .sec-head h2{font-size:clamp(30px,4vw,44px); line-height:1.14;}
  .sec-head p{margin-top:18px; font-size:16.5px; line-height:1.7; color:#565a61;}
  .sec-head.on-dark h2{color:var(--ivory);}
  .sec-head.on-dark p{color:rgba(246,241,232,0.6);}
  .sec-head.on-dark .eyebrow{color:var(--brass-light);}
  .sec-head.on-dark .eyebrow::before{background:var(--brass-light);}

  /* ============ SERVICES ============ */
  .services{background:var(--ivory-dim);}
  .svc-grid{display:grid; grid-template-columns:repeat(3,1fr); gap:2px; background:var(--line-dark); border:1px solid var(--line-dark);}
  @media (max-width:900px){ .svc-grid{grid-template-columns:repeat(2,1fr);} }
  @media (max-width:600px){ .svc-grid{grid-template-columns:1fr;} }
  .svc-card{
    background:var(--ivory); padding:42px 34px; transition:all .4s var(--ease); position:relative; overflow:hidden;
  }
  .svc-card::before{
    content:""; position:absolute; top:0; left:0; width:0; height:3px; background:var(--wine); transition:width .4s var(--ease);
  }
  .svc-card:hover{background:#fff; box-shadow:0 24px 50px -20px rgba(18,20,28,0.15); z-index:2;}
  .svc-card:hover::before{width:100%;}
  .svc-num{font-family:var(--f-mono); font-size:12px; color:var(--brass); letter-spacing:0.05em; margin-bottom:20px; display:block;}
  .svc-card h3{font-size:21px; margin-bottom:12px; font-weight:500;}
  .svc-card p{font-size:14.5px; line-height:1.7; color:#5b5f66;}
  .svc-card .svc-link{
    margin-top:20px; display:inline-flex; align-items:center; gap:8px; font-size:13px; font-weight:700; color:var(--wine);
    letter-spacing:0.02em; opacity:0; transform:translateX(-6px); transition:all .35s var(--ease);
  }
  .svc-card:hover .svc-link{opacity:1; transform:translateX(0);}

  /* ============ WHY CHOOSE US ============ */
  .why{background:var(--ink); color:var(--ivory); position:relative; overflow:hidden;}
  .why::before{content:""; position:absolute; inset:0; background:radial-gradient(circle at 85% 20%, rgba(122,36,54,0.25), transparent 55%); pointer-events:none;}
  .why-grid{display:grid; grid-template-columns:repeat(4,1fr); gap:1px; background:rgba(246,241,232,0.1); position:relative; z-index:1;}
  @media (max-width:900px){ .why-grid{grid-template-columns:repeat(2,1fr);} }
  @media (max-width:560px){ .why-grid{grid-template-columns:1fr;} }
  .why-card{background:var(--ink); padding:40px 30px;}
  .why-card svg{width:30px;height:30px; color:var(--brass-light); margin-bottom:24px;}
  .why-card h4{font-size:18.5px; color:var(--ivory); margin-bottom:10px; font-weight:500;}
  .why-card p{font-size:14px; line-height:1.7; color:rgba(246,241,232,0.58);}

  /* ============ PROCESS ============ */
  .process{background:var(--ivory);}
  .process-track{position:relative; display:grid; grid-template-columns:repeat(5,1fr); gap:24px;}
  @media (max-width:900px){ .process-track{grid-template-columns:repeat(2,1fr);} }
  @media (max-width:560px){ .process-track{grid-template-columns:1fr;} }
  .process-track::before{
    content:""; position:absolute; top:26px; left:0; right:0; height:0; border-top:2px dashed var(--brass); z-index:0;
  }
  @media (max-width:900px){ .process-track::before{display:none;} }
  .proc-step{position:relative; z-index:1;}
  .proc-mark{
    width:54px;height:54px; border-radius:50%; background:var(--ivory); border:2px solid var(--wine); color:var(--wine);
    display:flex; align-items:center; justify-content:center; font-family:var(--f-display); font-style:italic; font-size:20px;
    margin-bottom:24px; box-shadow:0 0 0 6px var(--ivory);
  }
  .proc-step h4{font-size:17px; margin-bottom:10px; font-weight:600;}
  .proc-step p{font-size:14px; line-height:1.7; color:#5b5f66;}

  /* ============ STATS ============ */
  .stats{background:var(--wine); color:var(--ivory);}
  .stats-grid{display:grid; grid-template-columns:repeat(4,1fr); gap:20px; text-align:center;}
  @media (max-width:700px){ .stats-grid{grid-template-columns:repeat(2,1fr); gap:40px;} }
  .stat b{
    display:block; font-family:var(--f-display); font-size:clamp(38px,5vw,58px); font-weight:500; font-style:italic;
  }
  .stat span{display:block; margin-top:10px; font-family:var(--f-mono); font-size:12px; letter-spacing:0.12em; text-transform:uppercase; color:rgba(246,241,232,0.75);}

  /* ============ TESTIMONIALS ============ */
  .testi{background:var(--ivory-dim);}
  .testi-grid{display:grid; grid-template-columns:repeat(3,1fr); gap:28px;}
  @media (max-width:900px){ .testi-grid{grid-template-columns:1fr; max-width:560px; margin:0 auto;} }
  .testi-card{
    background:var(--ivory); padding:38px 32px; border:1px solid var(--line-dark); position:relative; transition:transform .4s var(--ease), box-shadow .4s var(--ease);
  }
  .testi-card:hover{transform:translateY(-6px); box-shadow:0 30px 60px -24px rgba(18,20,28,0.2);}
  .stars{display:flex; gap:3px; margin-bottom:20px; color:var(--brass);}
  .stars svg{width:16px;height:16px;}
  .testi-card p.quote{font-size:15.5px; line-height:1.8; color:var(--charcoal); font-style:italic;}
  .testi-foot{display:flex; align-items:center; gap:14px; margin-top:26px;}
  .testi-avatar{
    width:44px;height:44px; border-radius:50%; background:var(--wine); color:var(--ivory); display:flex; align-items:center;
    justify-content:center; font-family:var(--f-display); font-size:16px; flex-shrink:0;
  }
  .testi-foot b{display:block; font-size:14.5px; font-weight:700;}
  .testi-foot span{font-size:12.5px; color:#767a81;}

  /* ============ FAQ ============ */
  .faq{background:var(--ivory);}
  .faq-wrap{max-width:800px; margin:0 auto;}
  .faq-item{border-bottom:1px solid var(--line-dark);}
  .faq-q{
    width:100%; background:none; border:none; text-align:left; padding:26px 4px; display:flex; align-items:center;
    justify-content:space-between; gap:20px; font-family:var(--f-display); font-size:18px; color:var(--ink); font-weight:500;
  }
  .faq-q .plus{
    width:28px;height:28px; border:1px solid var(--wine); border-radius:50%; flex-shrink:0; position:relative; transition:transform .4s var(--ease), background .3s;
  }
  .faq-q .plus::before, .faq-q .plus::after{content:""; position:absolute; background:var(--wine); transition:transform .3s var(--ease);}
  .faq-q .plus::before{width:11px;height:1.4px; top:50%; left:50%; transform:translate(-50%,-50%);}
  .faq-q .plus::after{width:1.4px;height:11px; top:50%; left:50%; transform:translate(-50%,-50%);}
  .faq-item.open .faq-q .plus{background:var(--wine); transform:rotate(180deg);}
  .faq-item.open .faq-q .plus::before, .faq-item.open .faq-q .plus::after{background:var(--ivory);}
  .faq-item.open .faq-q .plus::after{transform:translate(-50%,-50%) rotate(90deg); opacity:0;}
  .faq-a{max-height:0; overflow:hidden; transition:max-height .45s var(--ease);}
  .faq-a-inner{padding:0 4px 28px; font-size:15px; line-height:1.8; color:#565a61; max-width:680px;}

  /* ============ CONTACT ============ */
  .contact{background:var(--ink); color:var(--ivory); position:relative; overflow:hidden;}
  .contact::before{content:""; position:absolute; inset:0; background:radial-gradient(ellipse 700px 500px at 10% 10%, rgba(122,36,54,0.28), transparent 60%); pointer-events:none;}
  .contact-grid{display:grid; grid-template-columns:1fr 1fr; gap:70px; position:relative; z-index:1;}
  @media (max-width:900px){ .contact-grid{grid-template-columns:1fr; gap:44px;} }
  .contact-info-row{display:flex; gap:16px; padding:20px 0; border-bottom:1px solid rgba(246,241,232,0.12);}
  .contact-info-row svg{width:20px;height:20px; color:var(--brass-light); flex-shrink:0; margin-top:2px;}
  .contact-info-row b{display:block; font-size:14px; letter-spacing:0.03em; color:rgba(246,241,232,0.5); margin-bottom:4px; text-transform:uppercase; font-family:var(--f-mono); font-weight:400; font-size:11px;}
  .contact-info-row a, .contact-info-row span.val{font-size:16px; color:var(--ivory);}

  .form-card{background:rgba(246,241,232,0.05); border:1px solid rgba(246,241,232,0.14); backdrop-filter:blur(10px); padding:42px; border-radius:3px;}
  .field{margin-bottom:20px;}
  .field label{display:block; font-size:12px; letter-spacing:0.05em; text-transform:uppercase; font-family:var(--f-mono); color:rgba(246,241,232,0.55); margin-bottom:9px;}
  .field input, .field select, .field textarea{
    width:100%; background:rgba(18,20,28,0.4); border:1px solid rgba(246,241,232,0.2); color:var(--ivory); padding:14px 16px;
    font-family:var(--f-body); font-size:14.5px; border-radius:2px; transition:border-color .3s;
  }
  .field textarea{resize:vertical; min-height:100px;}
  .field input:focus, .field select:focus, .field textarea:focus{outline:none; border-color:var(--brass-light);}
  .field-row{display:grid; grid-template-columns:1fr 1fr; gap:16px;}
  @media (max-width:480px){ .field-row{grid-template-columns:1fr;} }
  .submit-btn{width:100%; justify-content:center; margin-top:6px;}
  .form-note{margin-top:16px; font-size:12.5px; color:rgba(246,241,232,0.45); text-align:center;}
  #form-status{margin-top:14px; font-size:13.5px; text-align:center;}

  /* ============ WHATSAPP CTA BAND ============ */
  .wa-band{background:linear-gradient(120deg, var(--wine) 0%, #5c1c2a 100%); color:var(--ivory); text-align:center;}
  .wa-band h2{font-size:clamp(26px,3.6vw,40px); margin-bottom:16px;}
  .wa-band p{color:rgba(246,241,232,0.75); font-size:16px; max-width:520px; margin:0 auto 34px;}

  /* ============ LOCATION ============ */
  .location{background:var(--ivory-dim);}
  .loc-grid{display:grid; grid-template-columns:1fr 1fr; gap:50px; align-items:stretch;}
  @media (max-width:900px){ .loc-grid{grid-template-columns:1fr;} }
  .loc-map{border-radius:3px; overflow:hidden; border:1px solid var(--line-dark); min-height:360px; box-shadow:0 24px 50px -20px rgba(18,20,28,0.18);}
  .loc-map iframe{width:100%; height:100%; min-height:360px; border:0; filter:grayscale(0.15) contrast(1.05);}
  .loc-card{background:var(--ivory); border:1px solid var(--line-dark); padding:44px; display:flex; flex-direction:column; justify-content:center;}
  .loc-card h3{font-size:26px; margin-bottom:20px;}
  .loc-row{display:flex; gap:16px; margin-bottom:22px;}
  .loc-row svg{width:20px;height:20px;color:var(--wine); flex-shrink:0; margin-top:3px;}
  .loc-row b{display:block; font-size:12px; text-transform:uppercase; letter-spacing:0.05em; color:#8a8e95; font-family:var(--f-mono); font-weight:400; margin-bottom:4px;}
  .loc-row span, .loc-row a{font-size:15.5px; color:var(--charcoal); font-weight:600;}
  .loc-hours{margin-top:8px; padding-top:24px; border-top:1px solid var(--line-dark);}
  .loc-hours-row{display:flex; justify-content:space-between; font-size:14px; padding:6px 0; color:#565a61;}
  .loc-hours-row b{color:var(--charcoal);}

  /* ============ FOOTER ============ */
  footer{background:#0d0e13; color:rgba(246,241,232,0.7); padding:80px 0 30px;}
  .foot-grid{display:grid; grid-template-columns:1.4fr 1fr 1fr 1.2fr; gap:50px; padding-bottom:56px; border-bottom:1px solid rgba(246,241,232,0.1);}
  @media (max-width:900px){ .foot-grid{grid-template-columns:1fr 1fr; gap:40px;} }
  @media (max-width:560px){ .foot-grid{grid-template-columns:1fr;} }
  .foot-brand p{font-size:14.5px; line-height:1.8; margin-top:18px; max-width:280px; color:rgba(246,241,232,0.55);}
  .foot-social{display:flex; gap:12px; margin-top:26px;}
  .foot-social a{width:38px;height:38px; border:1px solid rgba(246,241,232,0.2); border-radius:50%; display:flex; align-items:center; justify-content:center; transition:all .3s;}
  .foot-social a:hover{background:var(--brass); border-color:var(--brass); color:var(--ink);}
  .foot-social svg{width:16px;height:16px;}
  footer h5{font-family:var(--f-mono); font-size:12px; letter-spacing:0.1em; text-transform:uppercase; color:var(--brass-light); margin-bottom:22px; font-weight:700;}
  footer ul li{margin-bottom:13px;}
  footer ul a{font-size:14.5px; transition:color .3s; color:rgba(246,241,232,0.65);}
  footer ul a:hover{color:var(--ivory);}
  .foot-bottom{display:flex; justify-content:space-between; align-items:center; padding-top:30px; font-size:13px; color:rgba(246,241,232,0.4); flex-wrap:wrap; gap:12px;}

  /* ============ FLOATING WHATSAPP ============ */
  .wa-float{
    position:fixed; bottom:26px; right:26px; z-index:900; width:60px;height:60px; border-radius:50%; background:#25D366;
    display:flex; align-items:center; justify-content:center; box-shadow:0 14px 30px -8px rgba(37,211,102,0.6);
    transition:transform .3s var(--ease); animation:pulse-wa 2.6s ease-in-out infinite;
  }
  .wa-float:hover{transform:scale(1.08);}
  .wa-float svg{width:30px;height:30px; color:#fff;}
  @keyframes pulse-wa{ 0%,100%{box-shadow:0 14px 30px -8px rgba(37,211,102,0.6);} 50%{box-shadow:0 14px 30px -8px rgba(37,211,102,0.9), 0 0 0 10px rgba(37,211,102,0.12);} }
  @media (max-width:560px){ .wa-float{width:52px;height:52px; bottom:18px; right:18px;} .wa-float svg{width:26px;height:26px;} }

  ::selection{background:var(--wine); color:var(--ivory);}
  :focus-visible{outline:2px solid var(--brass); outline-offset:2px;}
</style>
</head>
<body>

<div id="stitch-progress"><div id="stitch-progress-fill"></div></div>

<!-- ============ NAVBAR ============ -->
<header class="nav" id="siteNav">
  <div class="nav-inner">
    <a href="#top" class="logo"><span class="mark">✂</span><b>Very Fine</b>&nbsp;<span>Tailors</span></a>
    <nav class="links" id="navLinks">
      <a href="#about">About</a>
      <a href="#services">Services</a>
      <a href="#process">Process</a>
      <a href="#testimonials">Testimonials</a>
      <a href="#faq">FAQ</a>
      <a href="#contact">Contact</a>
      <a href="https://wa.me/919462331952" class="nav-cta" target="_blank" rel="noopener">Book a Fitting</a>
    </nav>
    <button class="burger" id="burgerBtn" aria-label="Open menu"><span></span><span></span><span></span></button>
  </div>
</header>

<!-- ============ HERO ============ -->
<section class="hero" id="top">
  <div class="hero-grid">
    <div>
      <div class="hero-eyebrow"><span class="dot"></span>Bespoke Tailoring · Sangaria, Rajasthan</div>
      <h1>Clothing cut to <em>your</em> exact measure — nothing off the rack.</h1>
      <p class="lead">Very Fine Tailors crafts suits, shirts, ladies wear, wedding outfits and uniforms by hand — precise fittings, honest fabric advice, and finishing your neighbours will ask about.</p>
      <div class="hero-cta">
        <a href="https://wa.me/919462331952" target="_blank" rel="noopener" class="btn btn-primary">
          <svg viewBox="0 0 24 24" fill="currentColor"><path d="M17.5 14.4c-.3-.1-1.7-.9-2-1-.3-.1-.5-.1-.7.1-.2.3-.8 1-.9 1.2-.2.2-.3.2-.6.1-.3-.1-1.3-.5-2.4-1.5-.9-.8-1.5-1.8-1.7-2.1-.2-.3 0-.5.1-.6.1-.1.3-.3.4-.5.1-.2.2-.3.3-.5.1-.2 0-.4 0-.5C10 9 9.4 7.6 9.1 7c-.2-.5-.4-.5-.6-.5h-.5c-.2 0-.5.1-.7.3-.2.3-1 1-1 2.4s1 2.8 1.1 3c.1.2 2 3 4.8 4.3.7.3 1.2.5 1.6.6.7.2 1.3.2 1.8.1.5-.1 1.7-.7 2-1.4.2-.7.2-1.2.1-1.4-.1-.1-.3-.2-.6-.3z"/><path d="M12 2C6.5 2 2 6.5 2 12c0 1.9.5 3.7 1.5 5.3L2 22l4.9-1.3c1.5.8 3.3 1.3 5.1 1.3 5.5 0 10-4.5 10-10S17.5 2 12 2zm0 18.2c-1.6 0-3.2-.4-4.5-1.2l-.3-.2-3.2.8.9-3.1-.2-.3C3.8 14 3.3 12.5 3.3 11c0-4.8 3.9-8.7 8.7-8.7s8.7 3.9 8.7 8.7-3.9 9.2-8.7 9.2z"/></svg>
          WhatsApp for a Fitting
        </a>
        <a href="#services" class="btn btn-ghost">View Services</a>
      </div>
      <div class="hero-stats">
        <div><b>25+ yrs</b><span>Tailoring Experience</span></div>
        <div><b>8,000+</b><span>Garments Stitched</span></div>
        <div><b>4.9★</b><span>Customer Rating</span></div>
      </div>
    </div>
    <div class="hero-visual">
      <div class="swatch-card swatch-1"><img src="https://images.unsplash.com/photo-1594938298603-c8148c4dae35?q=80&w=900&auto=format&fit=crop" alt="Tailor measuring fabric for a bespoke suit"></div>
      <div class="swatch-card swatch-2"><img src="https://images.unsplash.com/photo-1617196701537-7329482cc9fe?q=80&w=700&auto=format&fit=crop" alt="Folded premium fabric swatches"></div>
      <div class="measure-tag">Chest<b>40.5″</b>fitted, not forced</div>
    </div>
  </div>
</section>

<div class="stitch-divider"><svg preserveAspectRatio="none" viewBox="0 0 1200 34"><path d="M0 17 H1200"/></svg></div>

<!-- ============ ABOUT ============ -->
<section class="about" id="about">
  <div class="container about-grid">
    <div class="about-media reveal">
      <img src="https://images.unsplash.com/photo-1553873077-8b2dd68f4fc1?q=80&w=900&auto=format&fit=crop" alt="Master tailor stitching a garment by hand">
      <div class="about-badge"><b>25+</b>Years serving Sangaria's families &amp; businesses</div>
    </div>
    <div class="reveal">
      <div class="eyebrow">About Very Fine Tailors</div>
      <h2>Tailoring built on <em>precision</em>, not guesswork.</h2>
      <p>Very Fine Tailors specialises in professional tailoring, custom stitching, alterations, fitting and premium clothing solutions for men, women and children — right here in Gurunanak Basti, Sangaria.</p>
      <p>Every garment starts with a proper measurement session, not a size chart. From your first fitting to the final stitch, we work fabric-first, deadline-honest and detail-obsessed — because a well-cut outfit should feel like it was made for nobody else but you.</p>
      <ul class="about-list">
        <li><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M20 6L9 17l-5-5"/></svg>Hand-taken measurements</li>
        <li><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M20 6L9 17l-5-5"/></svg>Men, women &amp; kids' wear</li>
        <li><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M20 6L9 17l-5-5"/></svg>Fabric &amp; fit guidance</li>
        <li><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M20 6L9 17l-5-5"/></svg>Express delivery available</li>
      </ul>
    </div>
  </div>
</section>

<!-- ============ SERVICES ============ -->
<section class="services" id="services">
  <div class="container">
    <div class="sec-head center reveal">
      <div class="eyebrow" style="justify-content:center;">What We Stitch</div>
      <h2>Ten services. One standard: the perfect fit.</h2>
      <p>From your first bandhgala to your daughter's school pinafore, every order is measured, cut and finished in-house.</p>
    </div>
  </div>
  <div class="container">
    <div class="svc-grid reveal">
      <div class="svc-card"><span class="svc-num">01</span><h3>Custom Suit Stitching</h3><p>Two-piece and three-piece suits tailored to your body and occasion — sharp shoulders, clean drape, no compromises.</p><span class="svc-link">Enquire →</span></div>
      <div class="svc-card"><span class="svc-num">02</span><h3>Shirt Stitching</h3><p>Formal and casual shirts cut from your own fabric or ours, with collar and cuff styles built to your taste.</p><span class="svc-link">Enquire →</span></div>
      <div class="svc-card"><span class="svc-num">03</span><h3>Pant Stitching</h3><p>Formal trousers, chinos and everyday pants stitched for a clean break and a comfortable waist — every time.</p><span class="svc-link">Enquire →</span></div>
      <div class="svc-card"><span class="svc-num">04</span><h3>Ladies Tailoring</h3><p>Suits, kurtis, blouses and everyday wear stitched with attention to silhouette, comfort and finish.</p><span class="svc-link">Enquire →</span></div>
      <div class="svc-card"><span class="svc-num">05</span><h3>Alterations &amp; Repairs</h3><p>Waist taken in, hems dropped, zips replaced — quick, careful alterations that restore fit and life to your clothes.</p><span class="svc-link">Enquire →</span></div>
      <div class="svc-card"><span class="svc-num">06</span><h3>Wedding &amp; Party Wear</h3><p>Sherwanis, lehengas and celebration outfits stitched with festive detailing and a fitting timeline that respects your date.</p><span class="svc-link">Enquire →</span></div>
      <div class="svc-card"><span class="svc-num">07</span><h3>School Uniform Stitching</h3><p>Durable, correctly-sized uniforms for growing children, stitched in bulk for schools and individually for families.</p><span class="svc-link">Enquire →</span></div>
      <div class="svc-card"><span class="svc-num">08</span><h3>Custom Measurements</h3><p>A dedicated measurement session recorded and saved, so every future order fits right from the very first try.</p><span class="svc-link">Enquire →</span></div>
      <div class="svc-card"><span class="svc-num">09</span><h3>Traditional Wear Tailoring</h3><p>Kurta-pyjama, bandhgala and other traditional silhouettes stitched with respect for classic construction.</p><span class="svc-link">Enquire →</span></div>
      <div class="svc-card"><span class="svc-num">10</span><h3>Express Delivery Service</h3><p>Genuine urgent-order turnaround for last-minute functions, without cutting corners on the stitch quality.</p><span class="svc-link">Enquire →</span></div>
    </div>
  </div>
</section>

<!-- ============ WHY CHOOSE US ============ -->
<section class="why">
  <div class="container">
    <div class="sec-head on-dark reveal">
      <div class="eyebrow">Why Choose Us</div>
      <h2>The difference is in the details you don't usually notice.</h2>
    </div>
  </div>
  <div class="why-grid reveal">
    <div class="why-card"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6"><path d="M12 2l2.5 6.5L21 11l-6.5 2.5L12 20l-2.5-6.5L3 11l6.5-2.5L12 2z"/></svg><h4>25+ Years of Craft</h4><p>Two and a half decades of hands-on tailoring experience, passed down and perfected in Sangaria.</p></div>
    <div class="why-card"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6"><path d="M9 12l2 2 4-4M21 12c0 4.97-4.03 9-9 9s-9-4.03-9-9 4.03-9 9-9 9 4.03 9 9z"/></svg><h4>Precision Measurements</h4><p>Every fitting is hand-recorded and saved, so repeat orders never mean repeat surprises.</p></div>
    <div class="why-card"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6"><path d="M12 8v4l3 3M21 12a9 9 0 11-18 0 9 9 0 0118 0z"/></svg><h4>On-Time Delivery</h4><p>Clear timelines at order time, with genuine express options for last-minute occasions.</p></div>
    <div class="why-card"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6"><path d="M12 21c-4-4-8-7.5-8-12a5 5 0 0110-1.5A5 5 0 0122 9c0 4.5-4 8-10 12z"/></svg><h4>Trusted Locally</h4><p>Generations of families in Sangaria bring their tailoring needs back to the same address.</p></div>
  </div>
</section>

<!-- ============ PROCESS ============ -->
<section class="process" id="process">
  <div class="container">
    <div class="sec-head reveal">
      <div class="eyebrow">Our Process</div>
      <h2>From first visit to final fitting.</h2>
      <p>A straightforward five-step process designed to protect the one thing that matters most — the fit.</p>
    </div>
    <div class="process-track reveal stagger">
      <div class="proc-step" style="--i:0"><div class="proc-mark">1</div><h4>Consultation</h4><p>Discuss the garment, occasion and fabric — in person or on WhatsApp.</p></div>
      <div class="proc-step" style="--i:1"><div class="proc-mark">2</div><h4>Measurement</h4><p>A precise, hand-taken measurement session recorded for future orders.</p></div>
      <div class="proc-step" style="--i:2"><div class="proc-mark">3</div><h4>Fabric &amp; Design</h4><p>Choose fabric, style and finishing details that suit the occasion.</p></div>
      <div class="proc-step" style="--i:3"><div class="proc-mark">4</div><h4>Stitching</h4><p>Cut and stitched in-house, with a mid-way trial fitting where needed.</p></div>
      <div class="proc-step" style="--i:4"><div class="proc-mark">5</div><h4>Final Fitting</h4><p>Final adjustments and quality check before your garment goes home.</p></div>
    </div>
  </div>
</section>

<!-- ============ STATS ============ -->
<section class="stats">
  <div class="container">
    <div class="stats-grid reveal stagger">
      <div class="stat" style="--i:0"><b data-count="25">0</b><span>Years in Business</span></div>
      <div class="stat" style="--i:1"><b data-count="8000">0</b><span>Garments Stitched</span></div>
      <div class="stat" style="--i:2"><b data-count="3200">0</b><span>Happy Customers</span></div>
      <div class="stat" style="--i:3"><b data-count="98" data-suffix="%">0</b><span>On-Time Delivery</span></div>
    </div>
  </div>
</section>

<!-- ============ TESTIMONIALS ============ -->
<section class="testi" id="testimonials">
  <div class="container">
    <div class="sec-head center reveal">
      <div class="eyebrow" style="justify-content:center;">Testimonials</div>
      <h2>What Sangaria says about us.</h2>
    </div>
    <div class="testi-grid reveal stagger">
      <div class="testi-card" style="--i:0">
        <div class="stars">★★★★★</div>
        <p class="quote">"I got my wedding sherwani stitched here and the fit was better than anything I'd tried at a showroom. Worth every rupee."</p>
        <div class="testi-foot"><div class="testi-avatar">R</div><div><b>Rakesh Verma</b><span>Wedding Sherwani</span></div></div>
      </div>
      <div class="testi-card" style="--i:1">
        <div class="stars">★★★★★</div>
        <p class="quote">"They altered three of my old kurtis to fit perfectly again. Honest advice, no unnecessary upselling, quick turnaround."</p>
        <div class="testi-foot"><div class="testi-avatar">S</div><div><b>Sunita Devi</b><span>Alterations</span></div></div>
      </div>
      <div class="testi-card" style="--i:2">
        <div class="stars">★★★★★</div>
        <p class="quote">"Our school ordered 40 uniform sets from Very Fine Tailors — every single one fit right on the first try. Impressive consistency."</p>
        <div class="testi-foot"><div class="testi-avatar">A</div><div><b>Anil Sharma</b><span>School Uniforms</span></div></div>
      </div>
    </div>
  </div>
</section>

<!-- ============ FAQ ============ -->
<section class="faq" id="faq">
  <div class="container">
    <div class="sec-head center reveal">
      <div class="eyebrow" style="justify-content:center;">FAQ</div>
      <h2>Questions we hear often.</h2>
    </div>
    <div class="faq-wrap reveal">
      <div class="faq-item open">
        <button class="faq-q"><span>How long does stitching usually take?</span><span class="plus"></span></button>
        <div class="faq-a"><div class="faq-a-inner">Most shirts and pants take 3–5 days, suits and wedding wear take 7–10 days depending on detailing. Express orders can be arranged for urgent occasions — just tell us the date when you order.</div></div>
      </div>
      <div class="faq-item">
        <button class="faq-q"><span>Do you handle alterations and repairs on ready-made clothes?</span><span class="plus"></span></button>
        <div class="faq-a"><div class="faq-a-inner">Yes — resizing, hemming, zip and button replacement, and repairs on both ready-made and previously stitched garments are all part of our regular alteration service.</div></div>
      </div>
      <div class="faq-item">
        <button class="faq-q"><span>How does the measurement process work?</span><span class="plus"></span></button>
        <div class="faq-a"><div class="faq-a-inner">Visit us in person for a hand-taken measurement session, which we save for future orders. If you're a repeat customer, we can often work from your saved measurements with just a quick confirmation.</div></div>
      </div>
      <div class="faq-item">
        <button class="faq-q"><span>Can you stitch wedding and party outfits?</span><span class="plus"></span></button>
        <div class="faq-a"><div class="faq-a-inner">Yes, we regularly stitch sherwanis, lehengas, bandhgalas and other celebration wear. We recommend booking at least 3–4 weeks ahead of the wedding date to allow time for fittings.</div></div>
      </div>
      <div class="faq-item">
        <button class="faq-q"><span>How is pricing decided?</span><span class="plus"></span></button>
        <div class="faq-a"><div class="faq-a-inner">Pricing depends on the garment type, fabric and detailing involved. Message us on WhatsApp with your requirement and we'll give you a clear quote before you commit to anything.</div></div>
      </div>
      <div class="faq-item">
        <button class="faq-q"><span>Do I need to bring my own fabric?</span><span class="plus"></span></button>
        <div class="faq-a"><div class="faq-a-inner">You're welcome to bring your own fabric, or choose from the options available with us. We're happy to advise on which fabric suits your garment and the season.</div></div>
      </div>
      <div class="faq-item">
        <button class="faq-q"><span>Can you take urgent, last-minute orders?</span><span class="plus"></span></button>
        <div class="faq-a"><div class="faq-a-inner">We offer express delivery for genuine urgent orders whenever our schedule allows. Call or WhatsApp us directly to check current availability for your date.</div></div>
      </div>
      <div class="faq-item">
        <button class="faq-q"><span>Can you replicate a custom design or reference photo?</span><span class="plus"></span></button>
        <div class="faq-a"><div class="faq-a-inner">Yes, bring a photo or sketch of the design you have in mind, and we'll discuss how closely it can be replicated with your chosen fabric and measurements.</div></div>
      </div>
    </div>
  </div>
</section>

<!-- ============ CONTACT ============ -->
<section class="contact" id="contact">
  <div class="container contact-grid">
    <div class="reveal">
      <div class="eyebrow">Get In Touch</div>
      <h2 style="font-size:clamp(28px,3.6vw,42px); color:var(--ivory); margin-bottom:24px;">Tell us what you need stitched.</h2>
      <p style="color:rgba(246,241,232,0.65); font-size:16px; line-height:1.7; max-width:440px;">Send an enquiry below, or reach us directly by phone or WhatsApp — we typically reply within the hour during business hours.</p>

      <div class="contact-info-row">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M22 16.92v3a2 2 0 01-2.18 2 19.79 19.79 0 01-8.63-3.07 19.5 19.5 0 01-6-6 19.79 19.79 0 01-3.07-8.67A2 2 0 014.11 2h3a2 2 0 012 1.72c.12.86.33 1.7.63 2.5a2 2 0 01-.45 2.11L8.09 9.91a16 16 0 006 6l1.58-1.2a2 2 0 012.11-.45c.8.3 1.64.51 2.5.63A2 2 0 0122 16.92z"/></svg>
        <div><b>Call / Mobile</b><a href="tel:+919462331952">+91 94623 31952</a></div>
      </div>
      <div class="contact-info-row">
        <svg viewBox="0 0 24 24" fill="currentColor"><path d="M17.5 14.4c-.3-.1-1.7-.9-2-1-.3-.1-.5-.1-.7.1-.2.3-.8 1-.9 1.2-.2.2-.3.2-.6.1-.3-.1-1.3-.5-2.4-1.5-.9-.8-1.5-1.8-1.7-2.1-.2-.3 0-.5.1-.6.1-.1.3-.3.4-.5.1-.2.2-.3.3-.5.1-.2 0-.4 0-.5C10 9 9.4 7.6 9.1 7c-.2-.5-.4-.5-.6-.5h-.5c-.2 0-.5.1-.7.3-.2.3-1 1-1 2.4s1 2.8 1.1 3c.1.2 2 3 4.8 4.3.7.3 1.2.5 1.6.6.7.2 1.3.2 1.8.1.5-.1 1.7-.7 2-1.4.2-.7.2-1.2.1-1.4-.1-.1-.3-.2-.6-.3z"/><path d="M12 2C6.5 2 2 6.5 2 12c0 1.9.5 3.7 1.5 5.3L2 22l4.9-1.3c1.5.8 3.3 1.3 5.1 1.3 5.5 0 10-4.5 10-10S17.5 2 12 2z"/></svg>
        <div><b>WhatsApp</b><a href="https://wa.me/919462331952" target="_blank" rel="noopener">+91 94623 31952</a></div>
      </div>
      <div class="contact-info-row">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M4 4h16v16H4z" opacity="0"/><path d="M22 6l-10 7L2 6"/><path d="M2 6h20v12H2z"/></svg>
        <div><b>Email</b><a href="mailto:info@veryfinetailors.com">info@veryfinetailors.com</a></div>
      </div>
      <div class="contact-info-row">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0118 0z"/><circle cx="12" cy="10" r="3"/></svg>
        <div><b>Address</b><span class="val">Gurunanak Basti, Sangaria, Ward No. 28</span></div>
      </div>
    </div>

    <div class="reveal">
      <form class="form-card" id="enquiryForm" action="https://api.web3forms.com/submit" method="POST">
        <input type="hidden" name="access_key" value="[7a205a50-90ae-44e1-9f22-f1af26206746]">
        <input type="hidden" name="subject" value="New Enquiry — Very Fine Tailors Website">
        <input type="checkbox" name="botcheck" style="display:none" tabindex="-1" autocomplete="off">

        <div class="field-row">
          <div class="field"><label for="name">Full Name</label><input type="text" id="name" name="name" placeholder="Your name" required></div>
          <div class="field"><label for="phone">Phone Number</label><input type="tel" id="phone" name="phone" placeholder="+91 XXXXX XXXXX" required></div>
        </div>
        <div class="field">
          <label for="service">Service Required</label>
          <select id="service" name="service">
            <option>Custom Suit Stitching</option>
            <option>Shirt Stitching</option>
            <option>Pant Stitching</option>
            <option>Ladies Tailoring</option>
            <option>Alterations &amp; Repairs</option>
            <option>Wedding &amp; Party Wear</option>
            <option>School Uniform Stitching</option>
            <option>Custom Measurements</option>
            <option>Traditional Wear</option>
            <option>Express Delivery</option>
            <option>Other</option>
          </select>
        </div>
        <div class="field"><label for="message">Message</label><textarea id="message" name="message" placeholder="Tell us about your requirement, occasion, or timeline..." required></textarea></div>
        <button type="submit" class="btn btn-primary submit-btn">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M22 2L11 13"/><path d="M22 2l-7 20-4-9-9-4 20-7z"/></svg>
          Send Enquiry
        </button>
        <p class="form-note">We usually respond within a few hours during business days.</p>
        <div id="form-status"></div>
      </form>
    </div>
  </div>
</section>

<!-- ============ WHATSAPP CTA BAND ============ -->
<section class="wa-band">
  <div class="container reveal">
    <h2>Prefer to just message us?</h2>
    <p>Tap below to chat with Very Fine Tailors directly on WhatsApp — share your requirement, ask about pricing, or book a fitting slot in seconds.</p>
    <a href="https://wa.me/919462331952?text=Hi%2C%20I%27d%20like%20to%20enquire%20about%20tailoring%20services." target="_blank" rel="noopener" class="btn btn-primary">
      <svg viewBox="0 0 24 24" fill="currentColor"><path d="M17.5 14.4c-.3-.1-1.7-.9-2-1-.3-.1-.5-.1-.7.1-.2.3-.8 1-.9 1.2-.2.2-.3.2-.6.1-.3-.1-1.3-.5-2.4-1.5-.9-.8-1.5-1.8-1.7-2.1-.2-.3 0-.5.1-.6.1-.1.3-.3.4-.5.1-.2.2-.3.3-.5.1-.2 0-.4 0-.5C10 9 9.4 7.6 9.1 7c-.2-.5-.4-.5-.6-.5h-.5c-.2 0-.5.1-.7.3-.2.3-1 1-1 2.4s1 2.8 1.1 3c.1.2 2 3 4.8 4.3.7.3 1.2.5 1.6.6.7.2 1.3.2 1.8.1.5-.1 1.7-.7 2-1.4.2-.7.2-1.2.1-1.4-.1-.1-.3-.2-.6-.3z"/><path d="M12 2C6.5 2 2 6.5 2 12c0 1.9.5 3.7 1.5 5.3L2 22l4.9-1.3c1.5.8 3.3 1.3 5.1 1.3 5.5 0 10-4.5 10-10S17.5 2 12 2z"/></svg>
      Chat on WhatsApp
    </a>
  </div>
</section>

<!-- ============ LOCATION ============ -->
<section class="location">
  <div class="container">
    <div class="sec-head reveal">
      <div class="eyebrow">Find Us</div>
      <h2>Visit the shop.</h2>
    </div>
    <div class="loc-grid reveal">
      <div class="loc-map">
        <iframe src="https://www.google.com/maps?q=Gurunanak+Basti,+Sangaria,+Ward+No.+28&output=embed" loading="lazy" allowfullscreen title="Very Fine Tailors location map"></iframe>
      </div>
      <div class="loc-card">
        <h3>Very Fine Tailors</h3>
        <div class="loc-row"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0118 0z"/><circle cx="12" cy="10" r="3"/></svg><div><b>Address</b><span>Gurunanak Basti, Sangaria, Ward No. 28</span></div></div>
        <div class="loc-row"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M22 16.92v3a2 2 0 01-2.18 2 19.79 19.79 0 01-8.63-3.07 19.5 19.5 0 01-6-6 19.79 19.79 0 01-3.07-8.67A2 2 0 014.11 2h3a2 2 0 012 1.72c.12.86.33 1.7.63 2.5a2 2 0 01-.45 2.11L8.09 9.91a16 16 0 006 6l1.58-1.2a2 2 0 012.11-.45c.8.3 1.64.51 2.5.63A2 2 0 0122 16.92z"/></svg><div><b>Phone / WhatsApp</b><a href="tel:+919462331952">+91 94623 31952</a></div></div>
        <div class="loc-hours">
          <div class="loc-hours-row"><span>Monday – Saturday</span><b>10:00 AM – 8:00 PM</b></div>
          <div class="loc-hours-row"><span>Sunday</span><b>11:00 AM – 5:00 PM</b></div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- ============ FOOTER ============ -->
<footer>
  <div class="container">
    <div class="foot-grid">
      <div class="foot-brand">
        <a href="#top" class="logo"><span class="mark">✂</span><b>Very Fine</b>&nbsp;<span>Tailors</span></a>
        <p>Professional tailoring, custom stitching, alterations and premium clothing solutions for men, women and children in Sangaria.</p>
        <div class="foot-social">
          <a href="https://wa.me/919462331952" target="_blank" rel="noopener" aria-label="WhatsApp"><svg viewBox="0 0 24 24" fill="currentColor"><path d="M12 2C6.5 2 2 6.5 2 12c0 1.9.5 3.7 1.5 5.3L2 22l4.9-1.3c1.5.8 3.3 1.3 5.1 1.3 5.5 0 10-4.5 10-10S17.5 2 12 2zm5.5 12.4c-.3.7-1.5 1.3-2 1.4-.5.1-1.1.1-1.8-.1-.4-.1-.9-.3-1.6-.6-2.8-1.3-4.7-4.1-4.8-4.3-.1-.2-1.1-1.6-1.1-3s.7-2.1 1-2.4c.2-.2.5-.3.7-.3h.5c.2 0 .4 0 .6.5.3.6.9 2 1 2.2.1.1.1.3 0 .5-.1.2-.2.3-.3.5-.1.2-.3.3-.4.5-.1.1-.3.3-.1.6.2.3.8 1.3 1.7 2.1 1.1 1 2.1 1.4 2.4 1.5.3.1.4.1.6-.1.1-.2.7-.9.9-1.2.2-.2.4-.2.7-.1.3.1 1.7.9 2 1 .3.1.5.2.6.3.1.2.1.7-.2 1.4z"/></svg></a>
          <a href="tel:+919462331952" aria-label="Call"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M22 16.92v3a2 2 0 01-2.18 2 19.79 19.79 0 01-8.63-3.07 19.5 19.5 0 01-6-6 19.79 19.79 0 01-3.07-8.67A2 2 0 014.11 2h3a2 2 0 012 1.72c.12.86.33 1.7.63 2.5a2 2 0 01-.45 2.11L8.09 9.91a16 16 0 006 6l1.58-1.2a2 2 0 012.11-.45c.8.3 1.64.51 2.5.63A2 2 0 0122 16.92z"/></svg></a>
          <a href="mailto:info@veryfinetailors.com" aria-label="Email"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M22 6l-10 7L2 6"/><path d="M2 6h20v12H2z"/></svg></a>
        </div>
      </div>
      <div>
        <h5>Explore</h5>
        <ul>
          <li><a href="#about">About Us</a></li>
          <li><a href="#services">Services</a></li>
          <li><a href="#process">Our Process</a></li>
          <li><a href="#testimonials">Testimonials</a></li>
          <li><a href="#faq">FAQ</a></li>
        </ul>
      </div>
      <div>
        <h5>Services</h5>
        <ul>
          <li><a href="#services">Suit Stitching</a></li>
          <li><a href="#services">Ladies Tailoring</a></li>
          <li><a href="#services">Alterations</a></li>
          <li><a href="#services">Wedding Wear</a></li>
          <li><a href="#services">School Uniforms</a></li>
        </ul>
      </div>
      <div>
        <h5>Contact</h5>
        <ul>
          <li><a href="tel:+919462331952">+91 94623 31952</a></li>
          <li><a href="https://wa.me/919462331952">WhatsApp Us</a></li>
          <li><a href="mailto:info@veryfinetailors.com">info@veryfinetailors.com</a></li>
          <li><span>Gurunanak Basti, Sangaria, Ward No. 28</span></li>
        </ul>
      </div>
    </div>
    <div class="foot-bottom">
      <span>© <span id="year"></span> Very Fine Tailors. All rights reserved.</span>
      <span>Crafted with care, stitched with precision.</span>
    </div>
  </div>
</footer>

<a href="https://wa.me/919462331952" target="_blank" rel="noopener" class="wa-float" aria-label="Chat on WhatsApp">
  <svg viewBox="0 0 24 24" fill="currentColor"><path d="M12 2C6.5 2 2 6.5 2 12c0 1.9.5 3.7 1.5 5.3L2 22l4.9-1.3c1.5.8 3.3 1.3 5.1 1.3 5.5 0 10-4.5 10-10S17.5 2 12 2zm5.5 12.4c-.3.7-1.5 1.3-2 1.4-.5.1-1.1.1-1.8-.1-.4-.1-.9-.3-1.6-.6-2.8-1.3-4.7-4.1-4.8-4.3-.1-.2-1.1-1.6-1.1-3s.7-2.1 1-2.4c.2-.2.5-.3.7-.3h.5c.2 0 .4 0 .6.5.3.6.9 2 1 2.2.1.1.1.3 0 .5-.1.2-.2.3-.3.5-.1.2-.3.3-.4.5-.1.1-.3.3-.1.6.2.3.8 1.3 1.7 2.1 1.1 1 2.1 1.4 2.4 1.5.3.1.4.1.6-.1.1-.2.7-.9.9-1.2.2-.2.4-.2.7-.1.3.1 1.7.9 2 1 .3.1.5.2.6.3.1.2.1.7-.2 1.4z"/></svg>
</a>

<script>
  // Year
  document.getElementById('year').textContent = new Date().getFullYear();

  // Stitch progress bar on scroll
  const fill = document.getElementById('stitch-progress-fill');
  function updateProgress(){
    const h = document.documentElement;
    const scrolled = (h.scrollTop) / (h.scrollHeight - h.clientHeight) * 100;
    fill.style.width = scrolled + '%';
  }
  document.addEventListener('scroll', updateProgress, {passive:true});

  // Navbar scroll state
  const navEl = document.getElementById('siteNav');
  function updateNav(){
    if(window.scrollY > 40){ navEl.classList.add('scrolled'); } else { navEl.classList.remove('scrolled'); }
  }
  document.addEventListener('scroll', updateNav, {passive:true});
  updateNav();

  // Mobile menu
  const burger = document.getElementById('burgerBtn');
  const navLinks = document.getElementById('navLinks');
  burger.addEventListener('click', ()=> navLinks.classList.toggle('open'));
  navLinks.querySelectorAll('a').forEach(a => a.addEventListener('click', ()=> navLinks.classList.remove('open')));

  // Scroll reveal
  const revealEls = document.querySelectorAll('.reveal');
  const io = new IntersectionObserver((entries)=>{
    entries.forEach(entry=>{
      if(entry.isIntersecting){ entry.target.classList.add('in'); io.unobserve(entry.target); }
    });
  }, {threshold:0.14});
  revealEls.forEach(el => io.observe(el));

  // Stat counters
  const stats = document.querySelectorAll('.stat b[data-count]');
  const statIO = new IntersectionObserver((entries)=>{
    entries.forEach(entry=>{
      if(entry.isIntersecting){
        const el = entry.target;
        const target = parseInt(el.dataset.count, 10);
        const suffix = el.dataset.suffix || '';
        const dur = 1600;
        const start = performance.now();
        function tick(now){
          const p = Math.min((now - start)/dur, 1);
          const eased = 1 - Math.pow(1-p, 3);
          el.textContent = Math.round(eased * target) + suffix;
          if(p < 1) requestAnimationFrame(tick);
        }
        requestAnimationFrame(tick);
        statIO.unobserve(el);
      }
    });
  }, {threshold:0.5});
  stats.forEach(el => statIO.observe(el));

  // FAQ accordion
  document.querySelectorAll('.faq-item').forEach(item=>{
    const q = item.querySelector('.faq-q');
    const a = item.querySelector('.faq-a');
    if(item.classList.contains('open')){ a.style.maxHeight = a.scrollHeight + 'px'; }
    q.addEventListener('click', ()=>{
      const isOpen = item.classList.contains('open');
      document.querySelectorAll('.faq-item.open').forEach(other=>{
        if(other !== item){ other.classList.remove('open'); other.querySelector('.faq-a').style.maxHeight = 0; }
      });
      if(isOpen){ item.classList.remove('open'); a.style.maxHeight = 0; }
      else{ item.classList.add('open'); a.style.maxHeight = a.scrollHeight + 'px'; }
    });
  });
  window.addEventListener('resize', ()=>{
    document.querySelectorAll('.faq-item.open .faq-a').forEach(a=>{ a.style.maxHeight = a.scrollHeight + 'px'; });
  });

  // Contact form (Web3Forms)
  const form = document.getElementById('enquiryForm');
  const statusEl = document.getElementById('form-status');
  form.addEventListener('submit', async function(e){
    e.preventDefault();
    const key = form.querySelector('input[name="7a205a50-90ae-44e1-9f22-f1af26206746"]').value;
    if(key === '[7a205a50-90ae-44e1-9f22-f1af26206746]'){
      statusEl.style.color = '#e0b34d';
      statusEl.textContent = 'Please add your Web3Forms access key to enable this form.';
      return;
    }
    const btn = form.querySelector('.submit-btn');
    const originalText = btn.innerHTML;
    btn.innerHTML = 'Sending...';
    btn.disabled = true;
    try{
      const formData = new FormData(form);
      const res = await fetch(form.action, { method:'POST', body: formData, headers:{ 'Accept':'application/json' } });
      const result = await res.json();
      if(result.success){
        statusEl.style.color = '#8fd19e';
        statusEl.textContent = "Thank you — we've received your enquiry and will be in touch shortly.";
        form.reset();
      } else {
        statusEl.style.color = '#e08a8a';
        statusEl.textContent = 'Something went wrong. Please try WhatsApp instead.';
      }
    } catch(err){
      statusEl.style.color = '#e08a8a';
      statusEl.textContent = 'Network error. Please try WhatsApp instead.';
    } finally {
      btn.innerHTML = originalText;
      btn.disabled = false;
    }
  });
</script>
</body>
</html>
