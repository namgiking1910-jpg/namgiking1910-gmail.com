# namgiking1910-gmail.com
mango is king
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no" />
<title>면역 수호대 — 항원·항체 반응 체험</title>
<style>
  :root {
    --bg:#0e1525; --panel:#161f34; --accent:#6ee7ff; --text:#e7eef9; --muted:#9fb0cc;
    --good:#5cff9a; --bad:#ff6b6b; --warn:#ffd166;
  }
  *{box-sizing:border-box}
  html,body{margin:0;height:100%;background:var(--bg);color:var(--text);font-family:-apple-system,BlinkMacSystemFont,"Segoe UI",Roboto,Apple SD Gothic Neo,Helvetica,Arial,"Noto Sans KR",sans-serif}
  .wrap{display:flex;flex-direction:column;height:100%}
  header{
    display:flex;align-items:center;justify-content:space-between;gap:.75rem;
    padding:.5rem .9rem;background:linear-gradient(180deg,#121a2c,#0e1525 60%);
    border-bottom:1px solid #24314d; position:sticky; top:0; z-index:10;
  }
  header .title{font-weight:700;letter-spacing:.2px}
  header .title small{display:block;font-weight:500;color:var(--muted);font-size:.8rem}
  .stats{display:flex;gap:.9rem;align-items:center;font-variant-numeric:tabular-nums}
  .badge{padding:.25rem .5rem;border:1px solid #2a3a5e;border-radius:.5rem;background:#141c30}
  .memory{border-color:#2a5e3a}
  .row{display:flex;gap:.6rem;align-items:center}
  .bar{height:6px;width:80px;background:#24314d;border-radius:99px;overflow:hidden}
  .bar>i{display:block;height:100%;width:100%;background:linear-gradient(90deg,var(--good),#00d4ff)}
  #gameWrap{position:relative;flex:1;min-height:0}
  canvas{display:block;width:100%;height:100%}
  .ui{
    position:absolute;left:0;right:0;bottom:0;
    display:flex;gap:.5rem;align-items:center;justify-content:space-between;
    padding:.6rem .7rem;background:linear-gradient(180deg,rgba(16,25,42,.0),rgba(16,25,42,.85) 40%);
  }
  .buttons{display:flex;gap:.5rem;flex-wrap:wrap}
  button{
    -webkit-tap-highlight-color:transparent;
    border:1px solid #2b3a5f;background:linear-gradient(180deg,#1a2744,#142039);
    color:var(--text); padding:.6rem .8rem;border-radius:.7rem;font-weight:700;
    font-size:1rem; min-width:3.1rem; touch-action:manipulation;
  }
  button:active{transform:translateY(1px);filter:brightness(.95)}
  .shape{font-size:1.2rem;line-height:1}
  .sel{outline:2px solid var(--accent);box-shadow:0 0 0 3px rgba(110,231,255,.15)}
  .cta{font-weight:800;border-color:#3b6cff;background:linear-gradient(180deg,#2542a8,#1b2a6d)}
  .danger{border-color:#5a2632;background:linear-gradient(180deg,#3a1520,#2b1018)}
  .ghost{opacity:.8}
  .overlay{
    position:absolute;inset:0;background:linear-gradient(180deg,rgba(6,10,20,.8),rgba(6,10,20,.95));
    display:flex;align-items:center;justify-content:center;padding:1rem;text-align:center;
  }
  .card{
    width:min(680px,92vw);background:#121a25;border:1px solid #2a3452;border-radius:16px;
    padding:1rem .9rem 1.1rem;box-shadow:0 12px 40px rgba(0,0,0,.35)
  }
  .card h2{margin:.1rem 0 .5rem;font-size:1.25rem}
  .card p{margin:.45rem 0;color:var(--muted);line-height:1.45}
  .pill{display:inline-block;margin:.2rem .2rem 0 0;padding:.22rem .5rem;border-radius:999px;background:#15233e;border:1px solid #2b3a5f}
  .legend{display:flex;gap:.4rem;flex-wrap:wrap;justify-content:center;margin-top:.6rem}
  .footerBtns{display:flex;gap:.5rem;justify-content:center;margin-top:.8rem;flex-wrap:wrap}
  .heart{color:var(--bad);font-size:1.05rem}
  .tooltip{font-size:.85rem;color:#a7b6d6}
</style>
</head>
<body>
<div class="wrap">
  <header>
    <div class="title">면역 수호대
      <small>항원-항체 <b>특이적 결합</b> · <b>면역 기억</b>을 게임으로 체험 (오늘: <span id="today"></span>)</small>
    </div>
    <div class="stats">
      <span class="badge">점수 <b id="score">0</b></span>
      <span class="badge">레벨 <b id="level">1</b></span>
      <span class="badge">체력 <b id="lives">❤️❤️❤️</b></span>
      <span class="badge memory">기억 <b id="memCount">0</b>/<b id="memTotal">4</b></span>
      <span class="row tooltip">
        속도
        <span class="bar" aria-hidden="true"><i id="spd" style="width:20%"></i></span>
      </span>
    </div>
  </header>

  <div id="gameWrap">
    <canvas id="game" aria-label="항원·항체 게임 캔버스"></canvas>

    <div class="ui">
      <div class="buttons" aria-label="항체 선택">
        <button class="shape" data-type="circle" title="원형 항체">●</button>
        <button class="shape" data-type="triangle" title="삼각형 항체">▲</button>
        <button class="shape" data-type="square" title="사각형 항체">■</button>
        <button class="shape" data-type="star" title="별 모양 항체">★</button>
        <button id="learnBtn" class="ghost" title="학습(백신) 모드 전환">학습</button>
        <button id="challengeBtn" class="ghost" title="도전 모드 전환">도전</button>
      </div>
      <div class="buttons">
        <button id="pauseBtn">⏸︎ 일시정지</button>
        <button id="resetBtn" class="danger">↺ 리셋</button>
        <button id="helpBtn" class="cta">❓ 설명</button>
      </div>
    </div>

    <div class="overlay" id="overlay" role="dialog" aria-modal="true">
      <div class="card">
        <h2>백신·면역 기억 튜토리얼</h2>
        <p>항체는 해당 항원의 <b>에피토프</b>에 꼭 맞을 때만 결합합니다. (자물쇠-열쇠)</p>
        <div class="legend">
          <span class="pill">원형 ●</span>
          <span class="pill">삼각형 ▲</span>
          <span class="pill">사각형 ■</span>
          <span class="pill">별 ☆</span>
        </div>
        <p>먼저 <b>약독화 항원(백신)</b> 하나를 보여줄게요. 맞는 모양의 항체로 맞추면 그 항원은 <b>기억</b>되어 이후 더 쉽게 제거되고 점수가 2배!</p>
        <div class="footerBtns">
          <button id="startPrimer" class="cta">백신 투여 ▶︎</button>
          <button id="skipTutor" class="">바로 시작</button>
        </div>
        <p class="tooltip">조작: 캔버스를 탭/클릭하면 현재 선택한 항체가 위로 발사됩니다. 아래 버튼으로 항체 모양을 바꾸세요.</p>
      </div>
    </div>
  </div>
</div>

<script>
(function(){
  // ===== 날짜 표시 =====
  (function(){
    const todayEl = document.getElementById('today');
    const now = new Date();
    const y = now.getFullYear(), m = (now.getMonth()+1+"").padStart(2,"0"), d = (now.getDate()+"").padStart(2,"0");
    todayEl.textContent = `${y}-${m}-${d}`;
  })();

  // ===== 캔버스/컨텍스트 =====
  const canvas = document.getElementById('game');
  const ctx = canvas.getContext('2d');

  let DPR = Math.max(1, Math.min(2, window.devicePixelRatio || 1)); // iPad 성능 안정
  function resize(){
    const rect = canvas.parentElement.getBoundingClientRect();
    canvas.width = Math.floor(rect.width * DPR);
    canvas.height = Math.floor(rect.height * DPR);
  }
  window.addEventListener('resize', resize);
  resize();

  // ===== 유틸 =====
  const rand = (a,b)=> a + Math.random()*(b-a);
  const clamp=(v,a,b)=>Math.max(a,Math.min(b,v));
  const dist2=(x1,y1,x2,y2)=>{const dx=x1-x2, dy=y1-y2; return dx*dx+dy*dy;}

  // ===== 게임 상태 =====
  const TYPES = ['circle','triangle','square','star'];
  const COLORS = {
    circle:'#5bd3ff',
    triangle:'#ffb86c',
    square:'#9cff6a',
    star:'#f7f06e',
    bullet:'#d0e4ff'
  };

  let state = {
    running:true, paused:false, inPrimer:false, primerDone:false,
    mode:'learn', // 'learn' | 'challenge'
    score:0, level:1, lives:3,
    selected:'circle',
    spawnTimer:0, spawnEvery:1450, // ms
    ants:[], shots:[],
    memory:new Set(), // 기억된 항원 타입
    lastFire:0, fireDelay:140, // ms
    time:0
  };

  const UI = {
    score: document.getElementById('score'),
    level: document.getElementById('level'),
    lives: document.getElementById('lives'),
    memCount: document.getElementById('memCount'),
    memTotal: document.getElementById('memTotal'),
    spd: document.getElementById('spd'),
    overlay: document.getElementById('overlay'),
    startPrimer: document.getElementById('startPrimer'),
    skipTutor: document.getElementById('skipTutor'),
    pauseBtn: document.getElementById('pauseBtn'),
    resetBtn: document.getElementById('resetBtn'),
    helpBtn: document.getElementById('helpBtn'),
    learnBtn: document.getElementById('learnBtn'),
    challengeBtn: document.getElementById('challengeBtn'),
    shapeBtns: Array.from(document.querySelectorAll('.shape'))
  };
  UI.memTotal.textContent = TYPES.length.toString();

  function setMode(m){
    state.mode = m;
    UI.learnBtn.classList.toggle('sel', m==='learn');
    UI.challengeBtn.classList.toggle('sel', m==='challenge');
  }
  setMode('learn');

  // 선택 버튼 상태
  function setSelected(t){
    state.selected = t;
    UI.shapeBtns.forEach(b=>b.classList.toggle('sel', b.dataset.type===t));
  }
  setSelected('circle');

  // ===== 개체 =====
  class Antigen {
    constructor(type, opts={}){
      this.type = type || TYPES[(Math.random()*TYPES.length)|0];
      this.r = opts.r || rand(18,26) * DPR;
      this.x = clamp(rand(this.r, canvas.width - this.r), this.r, canvas.width - this.r);
      this.y = -this.r - 10*DPR;
      const base = 55 + state.level*8;
      this.speed = (opts.speed || rand(base*0.9, base*1.2)) * DPR;
      this.hp = (opts.hp ?? (state.memory.has(this.type) ? 1 : (state.mode==='challenge'?2:2)));
      this.special = opts.special || null; // 'primer'
      this.glow = state.memory.has(this.type);
    }
    update(dt){
      this.y += this.speed * dt;
    }
    offscreen(){ return this.y - this.r > canvas.height + 2*DPR; }
    draw(ctx){
      ctx.save();
      ctx.translate(this.x, this.y);
      if(this.glow){
        ctx.shadowColor = COLORS[this.type];
        ctx.shadowBlur = 18*DPR;
      }
      drawShape(ctx, this.type, this.r, COLORS[this.type], true);
      if(this.special==='primer'){
        // 라벨
        ctx.font = `${12*DPR}px system-ui, -apple-system`;
        ctx.fillStyle = '#ffffffcc';
        ctx.textAlign = 'center';
        ctx.fillText('약독화', 0, this.r + 16*DPR);
      } else if(this.hp>1){
        ctx.font = `${12*DPR}px system-ui, -apple-system`;
        ctx.fillStyle = '#ffffff88';
        ctx.textAlign = 'center';
        ctx.fillText('x'+this.hp, 0, this.r + 14*DPR);
      }
      ctx.restore();
    }
  }

  class Shot {
    constructor(x, t){
      this.type = t;
      this.x = x; this.y = canvas.height - 28*DPR;
      this.r = 12*DPR;
      this.speed = 580 * DPR;
    }
    update(dt){
      this.y -= this.speed * dt;
    }
    offscreen(){ return this.y + this.r < -2*DPR; }
    draw(ctx){
      ctx.save();
      ctx.translate(this.x, this.y);
      drawShape(ctx, this.type, this.r, COLORS.bullet, false);
      ctx.restore();
    }
  }

  function drawShape(ctx, type, r, strokeColor, fill){
    ctx.lineWidth = Math.max(2, r*0.15);
    ctx.strokeStyle = strokeColor;
    ctx.fillStyle = fill ? strokeColor + '33' : 'transparent';
    ctx.beginPath();
    if(type==='circle'){
      ctx.arc(0,0,r,0,Math.PI*2);
    } else if(type==='triangle'){
      const a = -Math.PI/2, step = 2*Math.PI/3;
      for(let i=0;i<3;i++){
        const ang = a + i*step;
        const x = Math.cos(ang)*r, y = Math.sin(ang)*r;
        (i===0)?ctx.moveTo(x,y):ctx.lineTo(x,y);
      }
      ctx.closePath();
    } else if(type==='square'){
      const s = r*1.2;
      ctx.rect(-s/2,-s/2,s,s);
    } else if(type==='star'){
      const spikes=5, outer=r, inner=r*0.45;
      let rot = -Math.PI/2, step = Math.PI/spikes;
      ctx.moveTo(Math.cos(rot)*outer, Math.sin(rot)*outer);
      for(let i=0;i<spikes;i++){
        rot+=step; ctx.lineTo(Math.cos(rot)*inner, Math.sin(rot)*inner);
        rot+=step; ctx.lineTo(Math.cos(rot)*outer, Math.sin(rot)*outer);
      }
      ctx.closePath();
    }
    if(fill) ctx.fill();
    ctx.stroke();
  }

  // ===== 스폰 =====
  function spawnAntigen(){
    const t = TYPES[(Math.random()*TYPES.length)|0];
    state.ants.push(new Antigen(t));
  }

  function spawnPrimer(){
    state.inPrimer = true;
    state.ants.length = 0;
    const t = TYPES[(Math.random()*TYPES.length)|0];
    const a = new Antigen(t,{speed:45, r:26*DPR, hp:1, special:'primer'});
    a.x = canvas.width*0.5; a.y = canvas.height*0.25;
    state.ants.push(a);
  }

  // ===== 입력 =====
  function fire(x){
    const now = performance.now();
    if(now - state.lastFire < state.fireDelay) return;
    state.lastFire = now;
    x = clamp(x, 12*DPR, canvas.width-12*DPR);
    state.shots.push(new Shot(x, state.selected));
  }

  canvas.addEventListener('pointerdown', (e)=>{
    if(!state.running) return;
    if(state.paused) return;
    const rect = canvas.getBoundingClientRect();
    const x = (e.clientX - rect.left) * DPR;
    fire(x);
  }, {passive:true});

  // 버튼들
  UI.shapeBtns.forEach(btn=>{
    btn.addEventListener('click', ()=> setSelected(btn.dataset.type));
  });
  UI.pauseBtn.addEventListener('click', ()=>{
    state.paused = !state.paused;
    UI.pauseBtn.textContent = state.paused ? '▶︎ 재개' : '⏸︎ 일시정지';
  });
  UI.resetBtn.addEventListener('click', reset);
  UI.helpBtn.addEventListener('click', ()=> { UI.overlay.style.display='flex'; state.paused=true; });
  UI.learnBtn.addEventListener('click', ()=> setMode('learn'));
  UI.challengeBtn.addEventListener('click', ()=> setMode('challenge'));
  UI.startPrimer.addEventListener('click', ()=>{
    UI.overlay.style.display='none';
    state.paused=false;
    spawnPrimer();
  });
  UI.skipTutor.addEventListener('click', ()=>{
    UI.overlay.style.display='none';
    state.paused=false;
    state.primerDone = true;
    state.inPrimer = false;
  });

  // ===== 게임 루프 =====
  let lastTS = performance.now();

  function step(ts){
    const dt = Math.min(0.033, (ts - lastTS)/1000); // clamp to 33ms
    lastTS = ts;
    if(state.running && !state.paused){
      update(dt);
      draw();
    } else {
      draw(); // 정지중에도 화면 유지
    }
    requestAnimationFrame(step);
  }
  requestAnimationFrame(step);

  function update(dt){
    state.time += dt*1000;
    // 난이도 조절
    const targetEvery = clamp(1450 - (state.level-1)*120, 600, 1450);
    state.spawnEvery = targetEvery;

    // 스폰
    if(!state.inPrimer){
      state.spawnTimer += dt*1000;
      if(state.spawnTimer >= state.spawnEvery){
        state.spawnTimer = 0;
        spawnAntigen();
      }
    }

    // 이동
    state.ants.forEach(a=>a.update(dt));
    state.shots.forEach(s=>s.update(dt));

    // 충돌
    for(let i=state.shots.length-1;i>=0;i--){
      const s = state.shots[i];
      for(let j=state.ants.length-1;j>=0;j--){
        const a = state.ants[j];
        const rr = (a.r + s.r*0.8);
        if(dist2(s.x,s.y,a.x,a.y) <= rr*rr){
          // 타입 일치 시 결합
          if(s.type===a.type){
            a.hp -= 1;
            // 시각 효과 (간단한 플래시)
            a.glow = true;
            if(a.hp<=0){
              // 점수
              const base = 100;
              const bonus = state.memory.has(a.type) ? 100 : 0;
              state.score += base + bonus;
              // 면역 기억 형성
              if(a.special==='primer' || (state.mode==='learn' && !state.memory.has(a.type))){
                state.memory.add(a.type);
                toast('면역 기억 형성: ' + labelOf(a.type));
                state.inPrimer = false;
                state.primerDone = true;
              }
              // 제거
              state.ants.splice(j,1);
              // 레벨업 체크
              if(state.score>0 && state.score % 700 === 0){
                state.level++;
              }
            }
          }
          // 탄환 제거
          state.shots.splice(i,1);
          break;
        }
      }
    }

    // 화면 밖 제거 및 라이프
    for(let i=state.ants.length-1;i>=0;i--){
      const a = state.ants[i];
      if(a.offscreen()){
        state.ants.splice(i,1);
        state.lives -= 1;
        pulseLives();
        if(state.lives<=0){
          gameOver();
          return;
        }
      }
    }
    state.shots = state.shots.filter(s=>!s.offscreen());

    // UI 갱신
    UI.score.textContent = state.score.toString();
    UI.level.textContent = state.level.toString();
    UI.lives.innerHTML = '❤️'.repeat(state.lives) + '🖤'.repeat(3-state.lives);
    UI.memCount.textContent = state.memory.size.toString();
    UI.spd.style.width = (20 + Math.min(80, (state.level-1)*12)) + '%';
  }

  function draw(){
    // 배경
    ctx.clearRect(0,0,canvas.width,canvas.height);
    // 부드러운 배경 그라데이션
    const g = ctx.createLinearGradient(0,0,0,canvas.height);
    g.addColorStop(0,'#0e1525'); g.addColorStop(1,'#0a101d');
    ctx.fillStyle = g;
    ctx.fillRect(0,0,canvas.width,canvas.height);

    // 안내(모드)
    ctx.save();
    ctx.globalAlpha = .25;
    ctx.font = `${14*DPR}px -apple-system,system-ui`;
    ctx.fillStyle = '#cde3ff';
    ctx.fillText(state.mode==='learn'?'학습 모드':'도전 모드', 14*DPR, 22*DPR);
    ctx.restore();

    // 개체
    state.ants.forEach(a=>a.draw(ctx));
    state.shots.forEach(s=>s.draw(ctx));
  }

  function gameOver(){
    state.running=false; state.paused=true;
    showOverlay(`
      <h2>게임 종료</h2>
      <p>점수 <b>${state.score}</b> · 레벨 <b>${state.level}</b> · 기억한 항원 <b>${state.memory.size}/${TYPES.length}</b></p>
      <div class="footerBtns">
        <button id="again" class="cta">다시 시작</button>
      </div>
      <p class="tooltip">백신(학습 모드)에서 기억을 늘려보세요. 기억된 항원은 더 빨리 제거되고 점수 보너스를 받아요.</p>
    `);
    document.getElementById('again').addEventListener('click', ()=>{ UI.overlay.style.display='none'; reset(); });
  }

  function reset(){
    state.running=true; state.paused=false; state.inPrimer=false; state.primerDone=false;
    state.score=0; state.level=1; state.lives=3;
    state.ants.length=0; state.shots.length=0; state.memory.clear();
    state.spawnTimer=0; state.time=0;
    UI.pauseBtn.textContent='⏸︎ 일시정지';
    // 튜토리얼 다시
    UI.overlay.style.display='flex';
  }

  // ===== 시각 보조 =====
  function labelOf(t){
    return t==='circle'?'원형':t==='triangle'?'삼각형':t==='square'?'사각형':'별';
  }
  function pulseLives(){
    UI.lives.style.transform='scale(1.05)';
    setTimeout(()=>UI.lives.style.transform='scale(1)',120);
  }
  function showOverlay(inner){
    UI.overlay.style.display='flex';
    UI.overlay.querySelector('.card').innerHTML = inner;
  }

  // 간단 토스트
  let toastTimer=null;
  function toast(msg){
    let el = document.getElementById('toast');
    if(!el){
      el = document.createElement('div');
      el.id='toast';
      el.style.position='absolute';
      el.style.left='50%'; el.style.top='14%'; el.style.transform='translateX(-50%)';
      el.style.background='#10233fcc'; el.style.border='1px solid #2b3a5f'; el.style.color='#d9e8ff';
      el.style.padding='.5rem .7rem'; el.style.borderRadius='12px'; el.style.fontWeight='700';
      el.style.boxShadow='0 6px 20px rgba(0,0,0,.35)';
      document.getElementById('gameWrap').appendChild(el);
    }
    el.textContent = msg;
    el.style.opacity='1';
    clearTimeout(toastTimer);
    toastTimer = setTimeout(()=>{ el.style.opacity='0'; }, 1200);
  }

  // 첫 화면 모드 표시
  UI.learnBtn.classList.add('sel');

})();
</script>
</body>
</html>
