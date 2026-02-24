<!DOCTYPE html>

<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0">
<title>Math Stars ⭐ Fun Math for Kids!</title>
<link href="https://fonts.googleapis.com/css2?family=Baloo+2:wght@400;600;700;800;900&family=Bubblegum+Sans&display=swap" rel="stylesheet">
<style>
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

:root {
–sky:    #E8F4FF;
–cloud:  #FFFFFF;
–sun:    #FFD93D;
–grass:  #7ED56F;
–coral:  #FF6B6B;
–blue:   #4A90E2;
–purple: #9B59B6;
–mint:   #2ECC71;
–orange: #FF8C00;
–pink:   #FF69B4;
–text:   #2C3E50;
–light:  #7F8C8D;
–shadow: rgba(44,62,80,0.13);
–radius: 24px;
}

html, body {
min-height: 100%;
font-family: ‘Baloo 2’, cursive;
background: var(–sky);
color: var(–text);
overflow-x: hidden;
}

/* BG */
.bg-scene { position:fixed;inset:0;z-index:0;pointer-events:none;overflow:hidden; }
.cloud { position:absolute;background:white;border-radius:50px;opacity:.8;animation:cloudDrift linear infinite; }
.cloud::before,.cloud::after{content:’’;position:absolute;background:white;border-radius:50%;}
.cloud-1{width:120px;height:38px;top:7%;animation-duration:28s;animation-delay:-5s;}
.cloud-1::before{width:58px;height:58px;top:-28px;left:18px;}
.cloud-1::after{width:44px;height:44px;top:-20px;left:54px;}
.cloud-2{width:88px;height:28px;top:17%;animation-duration:38s;animation-delay:-16s;}
.cloud-2::before{width:44px;height:44px;top:-24px;left:10px;}
.cloud-2::after{width:34px;height:34px;top:-14px;left:38px;}
.cloud-3{width:148px;height:44px;top:4%;animation-duration:44s;animation-delay:-24s;}
.cloud-3::before{width:68px;height:68px;top:-36px;left:26px;}
.cloud-3::after{width:54px;height:54px;top:-26px;left:76px;}
@keyframes cloudDrift{from{transform:translateX(-260px);}to{transform:translateX(calc(100vw + 260px));}}

.fstar{position:absolute;font-size:1.3rem;animation:starFloat linear infinite;opacity:.45;}
@keyframes starFloat{0%,100%{transform:translateY(0) rotate(0);opacity:.3;}50%{opacity:.7;transform:translateY(-28px) rotate(180deg);}}

#app{position:relative;z-index:1;min-height:100vh;display:flex;flex-direction:column;align-items:center;}
.screen{display:none;width:100%;max-width:700px;padding:20px 16px 48px;}
.screen.active{display:block;}

/* CARD */
.card{background:white;border-radius:var(–radius);box-shadow:0 6px 28px var(–shadow);padding:24px 20px;margin-bottom:16px;}

/* HOME */
.hero{text-align:center;padding:24px 0 6px;}
.mascot{font-size:5rem;display:block;animation:bounce 2.2s ease-in-out infinite;line-height:1;margin-bottom:6px;filter:drop-shadow(0 8px 16px rgba(255,215,0,.35));}
@keyframes bounce{0%,100%{transform:translateY(0) rotate(-3deg);}50%{transform:translateY(-14px) rotate(3deg);}}
.game-title{font-family:‘Bubblegum Sans’,cursive;font-size:clamp(2.4rem,9vw,3.8rem);color:var(–blue);text-shadow:3px 3px 0 rgba(74,144,226,.18);line-height:1.1;}
.game-title span{color:var(–coral);}
.game-sub{font-size:1.05rem;color:var(–light);font-weight:700;margin-top:6px;}

.section-label{font-size:1rem;font-weight:800;color:var(–text);margin-bottom:12px;display:flex;align-items:center;gap:8px;}

/* AGE GRID */
.age-grid{display:grid;grid-template-columns:repeat(2,1fr);gap:12px;}
.age-card{background:var(–sky);border:3px solid transparent;border-radius:20px;padding:16px 10px;cursor:pointer;transition:all .2s;text-align:center;-webkit-tap-highlight-color:transparent;user-select:none;}
.age-card:active{transform:scale(.95);}
.age-card .ac-emoji{font-size:2.2rem;line-height:1;display:block;margin-bottom:6px;}
.age-card .ac-age{font-family:‘Bubblegum Sans’,cursive;font-size:1rem;color:var(–text);}
.age-card .ac-name{font-size:.78rem;color:var(–light);font-weight:700;margin-top:2px;}
.age-card:hover{border-color:var(–blue);background:#EBF5FF;transform:translateY(-3px);box-shadow:0 6px 18px rgba(74,144,226,.2);}
.age-card.active{border-color:var(–blue);background:#D6ECFF;transform:translateY(-3px);box-shadow:0 6px 18px rgba(74,144,226,.25);}
.age-card.active .ac-age{color:var(–blue);}

/* TOPIC GRID */
.topic-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:11px;}
.topic-card{background:var(–sky);border:3px solid transparent;border-radius:20px;padding:18px 8px 14px;cursor:pointer;transition:all .2s;text-align:center;-webkit-tap-highlight-color:transparent;user-select:none;}
.topic-card:active{transform:scale(.95);}
.topic-card .tc-icon{font-size:1.9rem;display:block;margin-bottom:7px;}
.topic-card .tc-name{font-family:‘Bubblegum Sans’,cursive;font-size:.95rem;display:block;}
.topic-card .tc-tip{font-size:.72rem;color:var(–light);font-weight:700;margin-top:3px;display:block;}
.topic-card:hover{transform:translateY(-3px);box-shadow:0 6px 18px var(–shadow);}
.topic-card[data-cat=“add”].active{border-color:#2ECC71;background:#E8F8F0;}
.topic-card[data-cat=“sub”].active{border-color:#FF6B6B;background:#FEECEC;}
.topic-card[data-cat=“mul”].active{border-color:#D4A017;background:#FEFAE0;}
.topic-card[data-cat=“div”].active{border-color:#4A90E2;background:#EBF5FF;}
.topic-card[data-cat=“frac”].active{border-color:#9B59B6;background:#F5EEF8;}
.topic-card[data-cat=“mix”].active{border-color:#FF8C00;background:#FFF4E0;}
.topic-card.active .tc-name{font-weight:800;}

/* START */
.start-wrap{text-align:center;margin-top:6px;}
.start-btn{display:inline-block;background:linear-gradient(135deg,#FF6B6B,#FF8C00);color:white;border:none;border-radius:50px;padding:20px 56px;font-family:‘Bubblegum Sans’,cursive;font-size:1.6rem;cursor:pointer;transition:all .25s;box-shadow:0 6px 0 rgba(0,0,0,.14),0 10px 24px rgba(255,107,107,.32);-webkit-tap-highlight-color:transparent;letter-spacing:.5px;}
.start-btn:hover:not(:disabled){transform:translateY(-4px);box-shadow:0 10px 0 rgba(0,0,0,.12),0 16px 32px rgba(255,107,107,.42);}
.start-btn:active:not(:disabled){transform:translateY(2px);box-shadow:0 3px 0 rgba(0,0,0,.15);}
.start-btn:disabled{background:#BDC3C7;box-shadow:0 4px 0 rgba(0,0,0,.1);cursor:not-allowed;opacity:.7;}
.start-hint{font-size:.9rem;color:var(–light);margin-top:10px;font-weight:700;}

/* GAME TOP */
.game-topbar{display:flex;align-items:center;gap:12px;margin-bottom:14px;}
.back-btn{width:50px;height:50px;border-radius:14px;border:2px solid #DDE4EC;background:white;font-size:1.4rem;cursor:pointer;display:flex;align-items:center;justify-content:center;flex-shrink:0;transition:all .15s;-webkit-tap-highlight-color:transparent;}
.back-btn:hover{border-color:var(–coral);background:#FFF0F0;}
.back-btn:active{transform:scale(.9);}
.progress-wrap{flex:1;}
.progress-meta{display:flex;justify-content:space-between;margin-bottom:6px;}
.progress-meta span{font-size:.82rem;font-weight:800;color:var(–light);}
.progress-meta .q-count{color:var(–blue);}
.prog-track{height:16px;background:#E0E8F0;border-radius:50px;overflow:hidden;}
.prog-fill{height:100%;background:linear-gradient(90deg,#7ED56F,#4A90E2);border-radius:50px;transition:width .5s cubic-bezier(.34,1.56,.64,1);}

/* STAT PILLS */
.game-stats{display:flex;gap:10px;margin-bottom:14px;}
.stat-pill{flex:1;background:white;border-radius:18px;padding:12px 8px;text-align:center;box-shadow:0 4px 12px var(–shadow);}
.stat-pill .sp-val{font-family:‘Bubblegum Sans’,cursive;font-size:1.5rem;line-height:1;display:block;}
.stat-pill .sp-lbl{font-size:.7rem;font-weight:800;color:var(–light);text-transform:uppercase;letter-spacing:.5px;margin-top:2px;}
.stat-pill.score .sp-val{color:var(–blue);}
.stat-pill.streak .sp-val{color:var(–orange);}
.stat-pill.timer .sp-val{color:#27AE60;}
.stat-pill.timer.warning .sp-val{color:var(–orange);animation:tpulse .8s infinite;}
.stat-pill.timer.danger .sp-val{color:var(–coral);animation:tpulse .35s infinite;}
@keyframes tpulse{0%,100%{transform:scale(1);}50%{transform:scale(1.18);}}

/* QUESTION CARD */
.q-card{background:white;border-radius:28px;padding:28px 22px 22px;text-align:center;box-shadow:0 8px 30px var(–shadow);margin-bottom:14px;position:relative;overflow:hidden;}
.q-card::before{content:’’;position:absolute;top:0;left:0;right:0;height:7px;border-radius:28px 28px 0 0;}
.q-card.cat-add::before{background:#2ECC71;}
.q-card.cat-sub::before{background:var(–coral);}
.q-card.cat-mul::before{background:var(–sun);}
.q-card.cat-div::before{background:var(–blue);}
.q-card.cat-frac::before{background:var(–purple);}

.cat-tag{display:inline-flex;align-items:center;gap:6px;padding:6px 16px;border-radius:50px;font-size:.82rem;font-weight:800;margin-bottom:16px;text-transform:uppercase;letter-spacing:.5px;}
.cat-tag.cat-add{background:#E8F8F0;color:#27AE60;}
.cat-tag.cat-sub{background:#FEECEC;color:#E74C3C;}
.cat-tag.cat-mul{background:#FEFAE0;color:#D4A017;}
.cat-tag.cat-div{background:#EBF5FF;color:#2980B9;}
.cat-tag.cat-frac{background:#F5EEF8;color:#8E44AD;}

.q-text{font-family:‘Bubblegum Sans’,cursive;font-size:clamp(2rem,8vw,3.6rem);color:var(–text);line-height:1.2;margin-bottom:6px;}
.q-help{font-size:.92rem;color:var(–light);font-weight:700;min-height:20px;margin-bottom:8px;}

.dot-aid{display:flex;flex-wrap:wrap;justify-content:center;gap:7px;margin:12px 0 6px;min-height:40px;}
.dot-item{width:34px;height:34px;border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:1.3rem;animation:dotPop .3s cubic-bezier(.34,1.56,.64,1) backwards;user-select:none;}
@keyframes dotPop{from{opacity:0;transform:scale(0);}to{opacity:1;transform:scale(1);}}

/* ANSWER BUTTONS */
.ans-grid{display:grid;grid-template-columns:1fr 1fr;gap:12px;margin-bottom:14px;}
.ans-btn{background:var(–sky);border:3px solid #D0DCE8;border-radius:22px;color:var(–text);font-family:‘Bubblegum Sans’,cursive;font-size:1.7rem;padding:22px 10px;cursor:pointer;transition:all .18s;-webkit-tap-highlight-color:transparent;user-select:none;min-height:82px;display:flex;align-items:center;justify-content:center;width:100%;}
.ans-btn:hover:not(:disabled){border-color:var(–blue);background:#EBF5FF;transform:translateY(-3px) scale(1.03);box-shadow:0 8px 20px rgba(74,144,226,.18);}
.ans-btn:active:not(:disabled){transform:scale(.97);}
.ans-btn.correct{border-color:#2ECC71;background:#E8F8F0;color:#27AE60;animation:correctBounce .55s cubic-bezier(.34,1.56,.64,1);}
.ans-btn.wrong{border-color:var(–coral);background:#FEECEC;color:#E74C3C;animation:wrongWobble .5s ease;}
.ans-btn.reveal{border-color:#2ECC71;background:#E8F8F0;color:#27AE60;}
@keyframes correctBounce{0%{transform:scale(1);}35%{transform:scale(1.16);}65%{transform:scale(.95);}100%{transform:scale(1);}}
@keyframes wrongWobble{0%,100%{transform:translateX(0);}20%{transform:translateX(-10px) rotate(-2deg);}55%{transform:translateX(10px) rotate(2deg);}80%{transform:translateX(-5px);}}

/* TYPE INPUT */
.type-wrap{display:flex;gap:10px;align-items:stretch;margin-bottom:14px;}
.type-input{flex:1;background:var(–sky);border:3px solid #D0DCE8;border-radius:20px;color:var(–text);font-family:‘Bubblegum Sans’,cursive;font-size:2rem;text-align:center;padding:16px;outline:none;transition:border-color .2s,box-shadow .2s;min-height:82px;}
.type-input:focus{border-color:var(–blue);box-shadow:0 0 0 4px rgba(74,144,226,.16);}
.type-input.correct{border-color:#2ECC71;background:#E8F8F0;}
.type-input.wrong{border-color:var(–coral);background:#FEECEC;animation:wrongWobble .5s ease;}
.check-btn{background:linear-gradient(135deg,var(–blue),#6C63FF);color:white;border:none;border-radius:20px;font-family:‘Bubblegum Sans’,cursive;font-size:1.1rem;padding:0 22px;cursor:pointer;transition:all .18s;box-shadow:0 4px 0 rgba(0,0,0,.15);-webkit-tap-highlight-color:transparent;min-width:88px;}
.check-btn:hover{transform:translateY(-2px);box-shadow:0 6px 0 rgba(0,0,0,.12);}
.check-btn:active{transform:translateY(1px);}

/* FEEDBACK BAR */
.feedback-bar{display:flex;align-items:center;justify-content:center;gap:10px;background:white;border-radius:20px;padding:14px 18px;min-height:62px;box-shadow:0 4px 14px var(–shadow);transition:background .3s;}
.fb-emoji{font-size:1.8rem;flex-shrink:0;}
.fb-text{font-family:‘Bubblegum Sans’,cursive;font-size:1.1rem;line-height:1.3;}
.feedback-bar.right{background:#E8F8F0;}
.feedback-bar.right .fb-text{color:#27AE60;}
.feedback-bar.wrong{background:#FEECEC;}
.feedback-bar.wrong .fb-text{color:#E74C3C;}
.feedback-bar.idle{background:#F5F7FA;}
.feedback-bar.idle .fb-text{color:var(–light);}

/* RESULT */
#result{text-align:center;}
.result-hero{padding:24px 0 14px;}
.result-mascot{font-size:5rem;display:block;animation:bounce 2s ease-in-out infinite;}
.result-title{font-family:‘Bubblegum Sans’,cursive;font-size:2.6rem;color:var(–blue);margin-top:8px;}
.result-msg{font-size:1rem;color:var(–light);font-weight:700;margin-top:4px;}

.donut-wrap{position:relative;width:160px;height:160px;margin:0 auto 18px;}
.donut-wrap svg{transform:rotate(-90deg);}
.donut-bg{stroke:#E0E8F0;}
.donut-fill{stroke:#2ECC71;stroke-dasharray:408;stroke-dashoffset:408;transition:stroke-dashoffset 1.4s cubic-bezier(.34,1.56,.64,1) .3s;stroke-linecap:round;}
.donut-fill.ok{stroke:var(–orange);}
.donut-fill.good{stroke:var(–blue);}
.donut-fill.great{stroke:#2ECC71;}
.donut-center{position:absolute;inset:0;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:2px;}
.donut-pct{font-family:‘Bubblegum Sans’,cursive;font-size:2.1rem;color:var(–text);line-height:1;}
.donut-sub{font-size:.74rem;font-weight:800;color:var(–light);text-transform:uppercase;}

.stickers{display:flex;justify-content:center;gap:7px;margin-bottom:16px;flex-wrap:wrap;}
.sticker{width:48px;height:48px;border-radius:50%;background:#F5F7FA;display:flex;align-items:center;justify-content:center;font-size:1.5rem;border:2px solid #E0E8F0;transition:all .3s;}
.sticker.earned{background:var(–sun);border-color:var(–orange);animation:stickerPop .45s cubic-bezier(.34,1.56,.64,1) backwards;}
@keyframes stickerPop{from{transform:scale(0) rotate(-20deg);}to{transform:scale(1) rotate(0);}}

.res-stats{display:grid;grid-template-columns:repeat(2,1fr);gap:11px;margin-bottom:18px;}
.res-stat{background:white;border-radius:20px;padding:15px 10px;box-shadow:0 4px 14px var(–shadow);}
.res-stat .rs-val{font-family:‘Bubblegum Sans’,cursive;font-size:1.9rem;display:block;line-height:1;margin-bottom:4px;}
.res-stat .rs-lbl{font-size:.76rem;font-weight:800;color:var(–light);text-transform:uppercase;}
.r-correct .rs-val{color:#2ECC71;}
.r-wrong .rs-val{color:var(–coral);}
.r-streak .rs-val{color:var(–orange);}
.r-time .rs-val{color:var(–blue);}

.res-btns{display:flex;gap:12px;justify-content:center;flex-wrap:wrap;}
.btn-play{background:linear-gradient(135deg,#FF6B6B,#FF8C00);color:white;border:none;border-radius:50px;padding:18px 38px;font-family:‘Bubblegum Sans’,cursive;font-size:1.3rem;cursor:pointer;box-shadow:0 5px 0 rgba(0,0,0,.14),0 10px 20px rgba(255,107,107,.28);transition:all .2s;-webkit-tap-highlight-color:transparent;}
.btn-play:hover{transform:translateY(-3px);box-shadow:0 8px 0 rgba(0,0,0,.12),0 14px 28px rgba(255,107,107,.38);}
.btn-play:active{transform:translateY(2px);}
.btn-home-r{background:white;color:var(–blue);border:3px solid var(–blue);border-radius:50px;padding:16px 30px;font-family:‘Bubblegum Sans’,cursive;font-size:1.05rem;cursor:pointer;transition:all .2s;-webkit-tap-highlight-color:transparent;}
.btn-home-r:hover{background:var(–blue);color:white;transform:translateY(-2px);}
.btn-home-r:active{transform:translateY(1px);}

/* CONFETTI + FLOATS */
#confetti-canvas{position:fixed;inset:0;pointer-events:none;z-index:999;}
.float-emoji{position:fixed;font-size:2.4rem;pointer-events:none;z-index:998;animation:floatUp .9s ease forwards;}
@keyframes floatUp{from{opacity:1;transform:translateY(0) scale(1);}to{opacity:0;transform:translateY(-100px) scale(1.6);}}

/* RESPONSIVE */
@media(max-width:420px){
.topic-grid{grid-template-columns:repeat(2,1fr);}
.ans-btn{font-size:1.4rem;padding:18px 6px;}
.q-text{font-size:1.8rem;}
.start-btn{padding:18px 40px;font-size:1.4rem;}
}
</style>

</head>
<body>

<div class="bg-scene">
  <div class="cloud cloud-1"></div>
  <div class="cloud cloud-2"></div>
  <div class="cloud cloud-3"></div>
  <div class="fstar" style="left:5%;top:32%;animation-duration:4s">⭐</div>
  <div class="fstar" style="left:91%;top:20%;animation-duration:5.2s;animation-delay:.8s">🌟</div>
  <div class="fstar" style="left:76%;top:62%;animation-duration:3.6s;animation-delay:2s">✨</div>
  <div class="fstar" style="left:14%;top:72%;animation-duration:4.8s;animation-delay:.4s">⭐</div>
  <div class="fstar" style="left:50%;top:14%;animation-duration:6.2s;animation-delay:1.6s">💫</div>
</div>

<canvas id="confetti-canvas"></canvas>

<div id="app">

  <!-- ═══ HOME ═══ -->

  <div id="home" class="screen active">
    <div class="hero">
      <span class="mascot" role="img" aria-label="star">⭐</span>
      <div class="game-title">Math<span>Stars</span>!</div>
      <div class="game-sub">Fun maths for smart kids 🚀</div>
    </div>

```
<div class="card">
  <div class="section-label">🎂 How old are you?</div>
  <div class="age-grid">
    <div class="age-card" data-age="tiny" onclick="pickAge(this)" role="button" tabindex="0" aria-label="Ages 4 to 6">
      <span class="ac-emoji">🐥</span>
      <div class="ac-age">Ages 4 – 6</div>
      <div class="ac-name">Little Explorer</div>
    </div>
    <div class="age-card" data-age="young" onclick="pickAge(this)" role="button" tabindex="0" aria-label="Ages 7 to 9">
      <span class="ac-emoji">🦊</span>
      <div class="ac-age">Ages 7 – 9</div>
      <div class="ac-name">Star Learner</div>
    </div>
    <div class="age-card" data-age="middle" onclick="pickAge(this)" role="button" tabindex="0" aria-label="Ages 10 to 12">
      <span class="ac-emoji">🦁</span>
      <div class="ac-age">Ages 10 – 12</div>
      <div class="ac-name">Math Champion</div>
    </div>
    <div class="age-card" data-age="older" onclick="pickAge(this)" role="button" tabindex="0" aria-label="Ages 13 to 15">
      <span class="ac-emoji">🦅</span>
      <div class="ac-age">Ages 13 – 15</div>
      <div class="ac-name">Math Master</div>
    </div>
  </div>
</div>

<div class="card">
  <div class="section-label">🎮 What do you want to practise?</div>
  <div class="topic-grid">
    <div class="topic-card" data-cat="add" onclick="pickTopic(this)" role="button" tabindex="0">
      <span class="tc-icon">➕</span>
      <span class="tc-name">Adding</span>
      <span class="tc-tip">Count it up!</span>
    </div>
    <div class="topic-card" data-cat="sub" onclick="pickTopic(this)" role="button" tabindex="0">
      <span class="tc-icon">➖</span>
      <span class="tc-name">Takeaway</span>
      <span class="tc-tip">Take it away!</span>
    </div>
    <div class="topic-card" data-cat="mul" onclick="pickTopic(this)" role="button" tabindex="0">
      <span class="tc-icon">✖️</span>
      <span class="tc-name">Times</span>
      <span class="tc-tip">Groups of!</span>
    </div>
    <div class="topic-card" data-cat="div" onclick="pickTopic(this)" role="button" tabindex="0">
      <span class="tc-icon">➗</span>
      <span class="tc-name">Sharing</span>
      <span class="tc-tip">Split equally!</span>
    </div>
    <div class="topic-card" data-cat="frac" onclick="pickTopic(this)" role="button" tabindex="0">
      <span class="tc-icon">🍕</span>
      <span class="tc-name">Fractions</span>
      <span class="tc-tip">Parts of a whole!</span>
    </div>
    <div class="topic-card" data-cat="mix" onclick="pickTopic(this)" role="button" tabindex="0">
      <span class="tc-icon">🎲</span>
      <span class="tc-name">Mix It Up!</span>
      <span class="tc-tip">Everything!</span>
    </div>
  </div>
</div>

<div class="start-wrap">
  <button class="start-btn" id="start-btn" onclick="startGame()" disabled aria-label="Start game">
    🚀 Let's Go!
  </button>
  <div class="start-hint" id="start-hint">Pick your age and a topic first 👆</div>
</div>
```

  </div>

  <!-- ═══ GAME ═══ -->

  <div id="game" class="screen">
    <div class="game-topbar">
      <button class="back-btn" onclick="confirmHome()" aria-label="Home">🏠</button>
      <div class="progress-wrap">
        <div class="progress-meta">
          <span class="q-count" id="q-count">Question 1 of 10</span>
          <span id="cat-label">Adding</span>
        </div>
        <div class="prog-track">
          <div class="prog-fill" id="prog-fill" style="width:0%"></div>
        </div>
      </div>
    </div>

```
<div class="game-stats">
  <div class="stat-pill score">
    <span class="sp-val" id="score-disp">0</span>
    <span class="sp-lbl">⭐ Points</span>
  </div>
  <div class="stat-pill streak">
    <span class="sp-val" id="streak-disp">0</span>
    <span class="sp-lbl">🔥 Streak</span>
  </div>
  <div class="stat-pill timer" id="timer-pill">
    <span class="sp-val" id="timer-disp">30</span>
    <span class="sp-lbl">⏱ Seconds</span>
  </div>
</div>

<div class="q-card" id="q-card">
  <span class="cat-tag" id="cat-tag">➕ Adding</span>
  <div class="dot-aid" id="dot-aid"></div>
  <div class="q-text" id="q-text">2 + 2 = ?</div>
  <div class="q-help" id="q-help"></div>
</div>

<div id="answers-wrap"></div>

<div class="feedback-bar idle" id="feedback-bar">
  <span class="fb-emoji" id="fb-emoji">🤔</span>
  <span class="fb-text" id="fb-text">Choose your answer above!</span>
</div>
```

  </div>

  <!-- ═══ RESULT ═══ -->

  <div id="result" class="screen">
    <div class="result-hero">
      <span class="result-mascot" id="res-mascot">🏆</span>
      <div class="result-title" id="res-title">Amazing!</div>
      <div class="result-msg" id="res-msg">You are a real Math Star!</div>
    </div>

```
<div class="card">
  <div class="donut-wrap">
    <svg width="160" height="160" viewBox="0 0 160 160">
      <circle class="donut-bg" cx="80" cy="80" r="65" fill="none" stroke-width="18"/>
      <circle class="donut-fill" id="donut-fill" cx="80" cy="80" r="65" fill="none" stroke-width="18"/>
    </svg>
    <div class="donut-center">
      <span class="donut-pct" id="donut-pct">0%</span>
      <span class="donut-sub">Correct</span>
    </div>
  </div>

  <div class="stickers" id="stickers-row"></div>

  <div class="res-stats">
    <div class="res-stat r-correct">
      <span class="rs-val" id="rs-correct">0</span>
      <span class="rs-lbl">✅ Got Right</span>
    </div>
    <div class="res-stat r-wrong">
      <span class="rs-val" id="rs-wrong">0</span>
      <span class="rs-lbl">❌ Got Wrong</span>
    </div>
    <div class="res-stat r-streak">
      <span class="rs-val" id="rs-streak">0</span>
      <span class="rs-lbl">🔥 Best Streak</span>
    </div>
    <div class="res-stat r-time">
      <span class="rs-val" id="rs-time">0s</span>
      <span class="rs-lbl">⚡ Avg Speed</span>
    </div>
  </div>

  <div class="res-btns">
    <button class="btn-play" onclick="playAgain()">🔄 Play Again!</button>
    <button class="btn-home-r" onclick="goHome()">🏠 Home</button>
  </div>
</div>
```

  </div>

</div>

<script>
// ── STATE ──
let ageGroup=null,catChoice=null,questions=[],qIndex=0;
let score=0,correct=0,streak=0,bestStreak=0,wrong=0;
let timerInt,timeLeft,timerMax,qStartTime,totalMs=0;

const CAT={
  add: {label:'Adding',   icon:'➕',cls:'cat-add'},
  sub: {label:'Takeaway', icon:'➖',cls:'cat-sub'},
  mul: {label:'Times',    icon:'✖️', cls:'cat-mul'},
  div: {label:'Sharing',  icon:'➗',cls:'cat-div'},
  frac:{label:'Fractions',icon:'🍕',cls:'cat-frac'},
};

// ── HOME ──
function pickAge(el){
  document.querySelectorAll('.age-card').forEach(c=>c.classList.remove('active'));
  el.classList.add('active'); ageGroup=el.dataset.age; updateReady();
}
function pickTopic(el){
  document.querySelectorAll('.topic-card').forEach(c=>c.classList.remove('active'));
  el.classList.add('active'); catChoice=el.dataset.cat; updateReady();
}
function updateReady(){
  const btn=document.getElementById('start-btn'),hint=document.getElementById('start-hint');
  if(ageGroup&&catChoice){btn.disabled=false;hint.textContent='🎉 You\'re ready — press GO!';}
  else if(ageGroup){hint.textContent='Great! Now pick what to practise 👆';}
  else if(catChoice){hint.textContent='Nice! Now pick your age group 👆';}
}
document.addEventListener('keydown',e=>{if(e.key==='Enter'&&document.activeElement)document.activeElement.click();});

// ── CONFIG ──
function cfg(){
  return {
    tiny:  {add:[1,9], sub:[1,9], mul:[1,4],divMax:20,fracTypes:['half'],       sec:35,typeIn:false},
    young: {add:[2,20],sub:[2,20],mul:[2,10],divMax:50,fracTypes:['half','third'],sec:28,typeIn:false},
    middle:{add:[10,99],sub:[10,99],mul:[3,12],divMax:100,fracTypes:['simple'],   sec:22,typeIn:false},
    older: {add:[20,200],sub:[20,200],mul:[6,20],divMax:200,fracTypes:['medium','hard'],sec:15,typeIn:true},
  }[ageGroup];
}

// ── GEN QUESTION ──
function rnd(a,b){return Math.floor(Math.random()*(b-a+1))+a;}

function genQ(cat){
  const c=cfg(); const q={cat};
  if(cat==='add'){
    const a=rnd(...c.add),b=rnd(...c.add);
    q.text=`${a} + ${b} = ?`; q.ans=a+b;
    if(ageGroup==='tiny')q.dots={a,b,type:'add'};
    q.hint=ageGroup==='tiny'?'Count all the circles! 🔵🔴':'';
  } else if(cat==='sub'){
    let a=rnd(...c.sub),b=rnd(...c.sub);
    if(b>a)[a,b]=[b,a];
    q.text=`${a} − ${b} = ?`; q.ans=a-b;
    if(ageGroup==='tiny')q.dots={a,b,type:'sub'};
    q.hint=ageGroup==='tiny'?`Start with ${a}, cross out ${b}`:'';
  } else if(cat==='mul'){
    const a=rnd(...c.mul),b=rnd(...c.mul);
    q.text=`${a} × ${b} = ?`; q.ans=a*b;
    q.hint=(ageGroup==='tiny'||ageGroup==='young')?`${a} groups of ${b}`:'';
  } else if(cat==='div'){
    const b=rnd(2,ageGroup==='tiny'?3:ageGroup==='young'?6:12);
    const ans=rnd(1,Math.floor(c.divMax/b)); const a=b*ans;
    q.text=`${a} ÷ ${b} = ?`; q.ans=ans;
    q.hint=(ageGroup==='tiny'||ageGroup==='young')?`Share ${a} into ${b} equal groups`:'';
  } else if(cat==='frac'){
    const t=c.fracTypes[rnd(0,c.fracTypes.length-1)];
    if(t==='half'){const n=rnd(1,6)*2;q.text=`Half of ${n} = ?`;q.ans=n/2;q.hint=`Divide ${n} by 2`;}
    else if(t==='third'){const n=rnd(1,4)*3;q.text=`¹⁄₃ of ${n} = ?`;q.ans=n/3;q.hint=`Divide ${n} by 3`;}
    else if(t==='simple'){
      const dens=[3,4,5,6];const den=dens[rnd(0,dens.length-1)];const num=rnd(1,den-1);const w=rnd(2,8)*den;
      q.text=`${num}/${den} of ${w} = ?`;q.ans=(num/den)*w;q.hint=`${w} ÷ ${den}, then × ${num}`;
    } else if(t==='medium'){
      const dens=[3,4,5,6];const den=dens[rnd(0,dens.length-1)];const n1=rnd(1,den-1),n2=rnd(1,den-1);
      if(n1+n2<=den){q.text=`${n1}/${den} + ${n2}/${den} = ?/${den}`;q.ans=n1+n2;q.hint='Same bottom — just add the tops';}
      else{const w=rnd(2,8)*den;q.text=`${n1}/${den} of ${w} = ?`;q.ans=Math.round((n1/den)*w);q.hint=`${w} ÷ ${den} × ${n1}`;}
    } else {
      const dens=[3,4,5,6,8];const den=dens[rnd(0,dens.length-1)];const n1=rnd(1,den-1),n2=rnd(1,den-1);
      if(n1+n2<=den){q.text=`${n1}/${den} + ${n2}/${den} = ?/${den}`;q.ans=n1+n2;q.hint='Same bottom — just add the tops';}
      else{const w=rnd(2,8)*den;q.text=`${n1}/${den} of ${w} = ?`;q.ans=Math.round((n1/den)*w);q.hint=`${w} ÷ ${den} × ${n1}`;}
    }
    q.ans=Math.round(q.ans*10)/10;
  }
  // distractors
  const a=q.ans; const ws=new Set(); let tries=0;
  while(ws.size<3&&tries<60){
    tries++;
    const sp=Math.max(2,Math.floor(Math.abs(a)*.3)+1);
    let w=a+rnd(1,sp)*(Math.random()<.5?1:-1);
    w=Math.round(w*10)/10;
    if(w!==a&&w>=0)ws.add(w);
  }
  q.options=[a,...ws].sort(()=>Math.random()-.5);
  q.typeIn=c.typeIn&&cat!=='add';
  return q;
}

function buildGame(){
  questions=[];
  const cats=catChoice==='mix'
    ?['add','sub','mul','div','frac','add','sub','mul','div','frac'].sort(()=>Math.random()-.5)
    :Array(10).fill(catChoice);
  for(let i=0;i<10;i++)questions.push(genQ(cats[i]));
}

// ── START ──
function startGame(){
  buildGame();
  qIndex=0;score=0;correct=0;streak=0;bestStreak=0;wrong=0;totalMs=0;
  document.getElementById('score-disp').textContent='0';
  document.getElementById('streak-disp').textContent='0';
  showScreen('game'); loadQ();
}

// ── LOAD Q ──
function loadQ(){
  if(qIndex>=10){endGame();return;}
  const q=questions[qIndex]; const ci=CAT[q.cat];

  document.getElementById('q-count').textContent=`Question ${qIndex+1} of 10`;
  document.getElementById('cat-label').textContent=ci.icon+' '+ci.label;
  document.getElementById('prog-fill').style.width=`${qIndex*10}%`;

  const card=document.getElementById('q-card');
  card.className=`q-card ${ci.cls}`;
  const tag=document.getElementById('cat-tag');
  tag.textContent=ci.icon+' '+ci.label;
  tag.className=`cat-tag ${ci.cls}`;

  document.getElementById('q-text').textContent=q.text;
  document.getElementById('q-help').textContent=q.hint||'';

  // dots
  const da=document.getElementById('dot-aid'); da.innerHTML='';
  if(q.dots){
    const ea=['🔵','🟢','🟡'][rnd(0,2)], eb=['🔴','🟠','🟣'][rnd(0,2)];
    const total=q.dots.type==='add'?q.dots.a+q.dots.b:q.dots.a;
    for(let i=0;i<Math.min(total,20);i++){
      const d=document.createElement('div');
      d.className='dot-item'; d.textContent=i<q.dots.a?ea:eb;
      d.style.animationDelay=`${i*.04}s`; da.appendChild(d);
    }
  }

  // feedback reset
  setFB('idle','🤔','Choose your answer!');

  // answers
  const wrap=document.getElementById('answers-wrap'); wrap.innerHTML='';
  if(q.typeIn){
    wrap.innerHTML=`<div class="type-wrap">
      <input class="type-input" id="type-in" type="number" step="any" placeholder="Type your answer…"
        autocomplete="off" inputmode="decimal" aria-label="Type your answer">
      <button class="check-btn" onclick="submitType()">✓ Check</button>
    </div>`;
    document.getElementById('type-in').addEventListener('keydown',e=>{if(e.key==='Enter')submitType();});
    setTimeout(()=>document.getElementById('type-in').focus(),100);
  } else {
    const g=document.createElement('div'); g.className='ans-grid';
    q.options.forEach(opt=>{
      const b=document.createElement('button');
      b.className='ans-btn'; b.textContent=opt;
      b.setAttribute('aria-label',`Answer ${opt}`);
      b.onclick=()=>pickAns(b,opt);
      g.appendChild(b);
    });
    wrap.appendChild(g);
  }

  // timer
  timerMax=cfg().sec; timeLeft=timerMax;
  renderTimer(); clearInterval(timerInt);
  timerInt=setInterval(tick,1000);
  qStartTime=Date.now();
}

function tick(){timeLeft--;renderTimer();if(timeLeft<=0){clearInterval(timerInt);onTimeout();}}
function renderTimer(){
  document.getElementById('timer-disp').textContent=timeLeft;
  const p=document.getElementById('timer-pill');
  p.className='stat-pill timer'+(timeLeft<=5?' danger':timeLeft<=10?' warning':'');
}

function onTimeout(){
  const a=questions[qIndex].ans; streak=0; wrong++;
  setFB('wrong','⏰',`Time's up! The answer was ${a}`);
  disableAll();
  document.querySelectorAll('.ans-btn').forEach(b=>{if(Math.abs(parseFloat(b.textContent)-a)<.01)b.classList.add('reveal');});
  setTimeout(nextQ,2200);
}

function pickAns(btn,val){
  clearInterval(timerInt); totalMs+=Date.now()-qStartTime;
  const a=questions[qIndex].ans; const ok=Math.abs(val-a)<.01;
  btn.classList.add(ok?'correct':'wrong');
  if(!ok)document.querySelectorAll('.ans-btn').forEach(b=>{if(Math.abs(parseFloat(b.textContent)-a)<.01)b.classList.add('reveal');});
  disableAll(); handleResult(ok,a);
}

function submitType(){
  const inp=document.getElementById('type-in'); const val=parseFloat(inp.value);
  if(isNaN(val)){inp.focus();return;}
  clearInterval(timerInt); totalMs+=Date.now()-qStartTime;
  const a=questions[qIndex].ans; const ok=Math.abs(val-a)<.01;
  inp.classList.add(ok?'correct':'wrong'); inp.disabled=true;
  document.querySelector('.check-btn').disabled=true;
  handleResult(ok,a);
}

const RM=[['🎉','Brilliant! You got it!'],['⭐','Superstar! Correct!'],['🏆','Amazing! Yes!'],['🌟','Wow! That\'s right!'],['🎊','Fantastic! Spot on!'],['🦸','You\'re a hero!']];
const WM=[['💪','Not this time — keep going!'],['🤗','Good try! You\'re learning!'],['🧠','Nearly there! Don\'t stop!'],['🌈','Mistakes help us learn!']];

function handleResult(ok,correctAns){
  if(ok){
    streak++;if(streak>bestStreak)bestStreak=streak;
    correct++;
    const bonus=streak>=3?20:streak>=2?15:10; score+=bonus;
    document.getElementById('score-disp').textContent=score;
    const [em,tx]=RM[rnd(0,RM.length-1)];
    setFB('right',em,tx+(streak>=3?` +${bonus} (${streak}🔥 combo!)`:`  +${bonus} pts`));
    spawnFloat(streak>=3?'🔥':'⭐');
  } else {
    streak=0; wrong++;
    const [em,tx]=WM[rnd(0,WM.length-1)];
    setFB('wrong',em,`${tx} Answer: ${correctAns}`);
  }
  document.getElementById('streak-disp').textContent=streak;
  setTimeout(nextQ,ok?1800:2300);
}

function disableAll(){document.querySelectorAll('.ans-btn').forEach(b=>b.disabled=true);}
function nextQ(){qIndex++;loadQ();}

function setFB(type,emoji,text){
  const bar=document.getElementById('feedback-bar');
  bar.className=`feedback-bar ${type}`;
  document.getElementById('fb-emoji').textContent=emoji;
  document.getElementById('fb-text').textContent=text;
}

// ── END GAME ──
function endGame(){
  clearInterval(timerInt);
  document.getElementById('prog-fill').style.width='100%';
  const pct=Math.round((correct/10)*100);
  let mascot='😅',title='Keep Practising!',msg='Every mistake makes you smarter!';
  if(pct>=90){mascot='🏆';title='You\'re a Legend!';msg='Outstanding! You are a true Math Star! 🌟';}
  else if(pct>=70){mascot='🌟';title='Brilliant Work!';msg='You are really good at maths! Keep going!';}
  else if(pct>=50){mascot='😊';title='Good Effort!';msg='Nice job! A little more practice and you\'ll ace it!';}
  document.getElementById('res-mascot').textContent=mascot;
  document.getElementById('res-title').textContent=title;
  document.getElementById('res-msg').textContent=msg;
  document.getElementById('rs-correct').textContent=correct;
  document.getElementById('rs-wrong').textContent=wrong;
  document.getElementById('rs-streak').textContent=bestStreak;
  document.getElementById('rs-time').textContent=`${(totalMs/10000).toFixed(1)}s`;
  document.getElementById('donut-pct').textContent=pct+'%';

  const sr=document.getElementById('stickers-row'); sr.innerHTML='';
  const stArr=['⭐','🌟','✨','💫','🎯','🏅','🎖️','🥇','🏆','🎉'];
  for(let i=0;i<10;i++){
    const s=document.createElement('div');
    s.className='sticker'+(i<correct?' earned':'');
    s.textContent=i<correct?stArr[i]:'○';
    s.style.animationDelay=`${i*.08}s`;
    sr.appendChild(s);
  }

  showScreen('result');
  setTimeout(()=>{
    const f=document.getElementById('donut-fill');
    f.style.strokeDashoffset=408*(1-pct/100);
    f.className=`donut-fill ${pct>=90?'great':pct>=60?'good':'ok'}`;
  },350);
  if(pct>=70)launchConfetti();
}

// ── NAV ──
function showScreen(id){
  document.querySelectorAll('.screen').forEach(s=>s.classList.remove('active'));
  document.getElementById(id).classList.add('active');
  window.scrollTo({top:0,behavior:'smooth'});
}
function goHome(){clearInterval(timerInt);showScreen('home');}
function confirmHome(){
  if(qIndex>0&&qIndex<10){if(confirm('Go back home? Your progress will be lost.'))goHome();}
  else goHome();
}
function playAgain(){startGame();}

// ── CONFETTI ──
function launchConfetti(){
  const cv=document.getElementById('confetti-canvas'),ctx=cv.getContext('2d');
  cv.width=window.innerWidth;cv.height=window.innerHeight;
  const colors=['#FFD93D','#FF6B6B','#4A90E2','#7ED56F','#FF8C00','#FF69B4','#9B59B6'];
  const ps=[];
  for(let i=0;i<130;i++)ps.push({x:Math.random()*cv.width,y:-10-Math.random()*280,w:rnd(7,14),h:rnd(7,18),color:colors[rnd(0,6)],vx:(Math.random()-.5)*5,vy:2+Math.random()*4,rot:Math.random()*360,vr:(Math.random()-.5)*10,gy:.1,circ:Math.random()<.4});
  let raf;
  function draw(){
    ctx.clearRect(0,0,cv.width,cv.height);
    let alive=false;
    ps.forEach(p=>{p.x+=p.vx;p.y+=p.vy;p.rot+=p.vr;p.vy+=p.gy;if(p.y<cv.height+20)alive=true;
      ctx.save();ctx.translate(p.x,p.y);ctx.rotate(p.rot*Math.PI/180);ctx.fillStyle=p.color;ctx.globalAlpha=Math.max(0,1-(p.y/cv.height)*.8);
      if(p.circ){ctx.beginPath();ctx.arc(0,0,p.w/2,0,Math.PI*2);ctx.fill();}
      else ctx.fillRect(-p.w/2,-p.h/2,p.w,p.h);
      ctx.restore();});
    if(alive)raf=requestAnimationFrame(draw);else ctx.clearRect(0,0,cv.width,cv.height);
  }
  cancelAnimationFrame(raf);draw();
  setTimeout(()=>{cancelAnimationFrame(raf);ctx.clearRect(0,0,cv.width,cv.height);},5000);
}

// ── FLOAT EMOJI ──
function spawnFloat(e){
  const el=document.createElement('div');
  el.className='float-emoji';el.textContent=e;
  el.style.left=(25+Math.random()*50)+'%';el.style.top='55%';
  document.body.appendChild(el);setTimeout(()=>el.remove(),950);
}
</script>

</body>
</html>
