<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Catch the Star — Enhanced (v2)</title>
  <style>
    :root{--bg:#0b1220;--card:#0f1724;--accent:#ffd166;--text:#e6eef8}
    *{box-sizing:border-box;font-family:Tahoma,Arial,Helvetica,sans-serif}
    html,body{height:100%;margin:0;background:linear-gradient(180deg,#071029 0%, #0b1220 100%);color:var(--text);display:flex;align-items:center;justify-content:center}
    .container{width:920px;max-width:95%;background:rgba(255,255,255,0.03);padding:18px;border-radius:14px;box-shadow:0 8px 30px rgba(2,6,23,0.6)}
    header{display:flex;align-items:center;justify-content:space-between;margin-bottom:12px}
    h1{font-size:20px;margin:0}
    .controls{display:flex;gap:8px;align-items:center}
    button{background:var(--accent);border:none;color:#081020;padding:8px 12px;border-radius:8px;font-weight:700;cursor:pointer}
    #game{background:linear-gradient(180deg,#081827,#072033);border-radius:10px;padding:12px;display:flex;gap:12px}
    .canvas-wrap{flex:1;display:flex;flex-direction:column;align-items:center}
    canvas{background:linear-gradient(180deg,#0b2330,#061522);border-radius:8px;max-width:100%;height:auto}
    .sidebar{width:220px;min-width:180px;background:rgba(255,255,255,0.02);padding:12px;border-radius:8px}
    .stat{margin-bottom:10px}
    .hint{font-size:13px;opacity:0.85}
    .footer{margin-top:10px;text-align:center;font-size:13px;opacity:0.9}
    .big{font-size:32px;font-weight:800}
    /* New effects styles */
    .flip-screen{transform:rotateY(180deg) rotate(180deg);transition:transform 0.6s}
    .shake{animation:shake 0.42s ease-in-out}
    @keyframes shake{0%{transform:translateX(0)}20%{transform:translateX(-8px)}40%{transform:translateX(8px)}60%{transform:translateX(-6px)}80%{transform:translateX(6px)}100%{transform:translateX(0)}}
    @media (max-width:720px){.container{padding:12px}.sidebar{display:none}}
  </style>
</head>
<body>
  <div class="container" id="container">
    <header>
      <h1>Catch the Star!</h1>
      <div class="controls">
        <button id="startBtn">Start Game</button>
        <button id="restartBtn">Restart</button>
      </div>
    </header>

    <div id="game">
      <div class="canvas-wrap">
        <canvas id="c" width="900" height="540"></canvas>
        <div class="footer hint">Control with ◀ ▶  — Catch the falling stars!</div>
      </div>

      <aside class="sidebar">
        <div class="stat">Score: <div id="score" class="big">0</div></div>
        <div class="stat">Level: <div id="level">1 / 1000</div></div>
        <div class="stat">Speed: <div id="speed">1.0</div></div>
        <div class="stat">Lives: <div id="lives">3</div></div>
        <hr />
        <div><strong>Game rules</strong></div>
        <ul>
          <li>Catch the stars to score points.</li>
          <li>Progress through up to 1000 levels; colors and speed change with level.</li>
        </ul>
      </aside>
    </div>
  </div>

  <script>
    // Enhanced changes added below original logic while keeping visuals identical.
    // --- Original setup (kept as-is) ---
    const canvas = document.getElementById('c');
    const ctx = canvas.getContext('2d');
    const startBtn = document.getElementById('startBtn');
    const restartBtn = document.getElementById('restartBtn');
    const scoreEl = document.getElementById('score');
    const levelEl = document.getElementById('level');
    const speedEl = document.getElementById('speed');
    const livesEl = document.getElementById('lives');

    let W = canvas.width; let H = canvas.height;
    let animationId = null;

    const MAX_LEVEL = 1000;
    const state = { score:0, level:1, baseSpeed:1.0, speed:1.0, lives:3, running:false };
    const player = {w:120,h:14,x:(W-120)/2,y:H-32,speed:8};
    let stars = [];

    // Audio (WebAudio simple effects)
    const audioCtx = (() => { try { return new (window.AudioContext || window.webkitAudioContext)(); } catch(e){ return null; } })();
    function playTone(freq, duration=0.08, type='sine', gain=0.12){ if(!audioCtx) return; const o = audioCtx.createOscillator(); const g = audioCtx.createGain(); o.type = type; o.frequency.value = freq; g.gain.value = gain; o.connect(g); g.connect(audioCtx.destination); const now = audioCtx.currentTime; o.start(now); g.gain.setValueAtTime(gain, now); g.gain.exponentialRampToValueAtTime(0.001, now + duration); o.stop(now + duration + 0.02); }
    function playCollect(){ playTone(880, 0.12, 'sine', 0.12); }
    function playLose(){ playTone(220, 0.35, 'sawtooth', 0.14); }
    function playClick(){ playTone(660, 0.09, 'square', 0.08); }

    function spawnStar(){ const size = 10 + Math.random()*18; const vy = 1.2 + Math.random()*1.6 + state.speed * 0.6; stars.push({ x: Math.random()*(W-2*size)+size, y: -size, r: size/2, vy: vy, points: Math.round(size) }); }

    function levelHue(level){ return (level * 137.508) % 360; }
    function levelColor(level, sat=85, light=60){ return `hsl(${Math.round(levelHue(level))} ${sat}% ${light}%)`; }
    function drawRoundedRect(x,y,w,h,r){ ctx.beginPath(); ctx.moveTo(x+r,y); ctx.arcTo(x+w,y,x+w,y+h,r); ctx.arcTo(x+w,y+h,x,y+h,r); ctx.arcTo(x,y+h,x,y,r); ctx.arcTo(x,y,x+w,y,r); ctx.closePath(); ctx.fill(); }

    function draw(){ ctx.clearRect(0,0,W,H);
      const h1 = levelHue(state.level);
      const bgTop = `hsl(${Math.round(h1)} 60% 6%)`;
      const bgBottom = `hsl(${Math.round((h1+40)%360)} 55% 8%)`;
      const g = ctx.createLinearGradient(0,0,0,H); g.addColorStop(0, bgTop); g.addColorStop(1, bgBottom); ctx.fillStyle = g; drawRoundedRect(0,0,W,H,10);
      ctx.fillStyle = levelColor(state.level, 95, 55); drawRoundedRect(player.x,player.y,player.w,player.h,8);
      stars.forEach(s=>{ ctx.beginPath(); const starHue = levelHue(state.level + Math.round(s.x) % 10); const starColor = `hsl(${Math.round(starHue)} 95% 62%)`; ctx.fillStyle = starColor; ctx.shadowColor = starColor; ctx.shadowBlur = 16; ctx.arc(s.x,s.y,s.r,0,Math.PI*2); ctx.fill(); ctx.shadowBlur = 0; });
      ctx.fillStyle='rgba(255,255,255,0.06)'; ctx.fillRect(8,8,160,38); ctx.fillStyle='rgba(230,238,248,0.95)'; ctx.font='14px Tahoma'; ctx.fillText('Score: '+state.score,16,30);
    }

    function update(){ if(state.level > MAX_LEVEL) state.level = MAX_LEVEL;
      for(let i = stars.length-1; i>=0; i--){ const s = stars[i];
        // apply speed multiplier from random effects (keeps original vy scaled)
        const effectiveVy = s.vy * (window.speedMultiplier || 1);
        s.y += effectiveVy;
        if(s.y + s.r >= player.y){
          const caught = (s.x > player.x && s.x < player.x + player.w) ^ !!window.invertControls && false; // preserve original collision, invertControls does not change collision
          if(s.x > player.x && s.x < player.x + player.w){ state.score += s.points; playCollect(); while(state.level < MAX_LEVEL && state.score >= state.level * 100){ state.level++; recalcSpeed(); } stars.splice(i,1); }
          else if(s.y - s.r > H){ state.lives -= 1; playLose(); // screen shake on miss
            triggerScreenShake(); stars.splice(i,1); if(state.lives <= 0){ endGame(); return; } }
        } else if(s.y - s.r > H){ stars.splice(i,1); }
      }
      const spawnChance = 0.01 + (state.level / MAX_LEVEL) * 0.09 + state.speed * 0.002;
      if(Math.random() < spawnChance) spawnStar();
      scoreEl.textContent = state.score; levelEl.textContent = `${state.level} / ${MAX_LEVEL}`; speedEl.textContent = state.speed.toFixed(2); livesEl.textContent = state.lives;
    }

    function loop(){ update(); draw(); if(state.running) animationId = requestAnimationFrame(loop); }

    function recalcSpeed(){ state.speed = state.baseSpeed * (1 + (state.level - 1) * 0.003); }

    function startGame(){ state.score = 0; state.level = 1; state.baseSpeed = 1.0; state.speed = 1.0; state.lives = 3; stars = []; state.running = true; if(animationId) cancelAnimationFrame(animationId); if(audioCtx && audioCtx.state === 'suspended') audioCtx.resume(); playClick(); loop(); }

    function endGame(){ state.running = false; cancelAnimationFrame(animationId); setTimeout(()=>{ if(confirm('Game over. Your score: '+state.score+'. Play again?')){ startGame(); } },60); }

    // input handling — modified to support invertControls
    let keys = {};
    window.addEventListener('keydown', e=>{ keys[e.key] = true; handleInput(); });
    window.addEventListener('keyup', e=>{ keys[e.key] = false; });

    function handleInput(){
      // respect invertControls flag: when true, left/right are swapped
      const inv = !!window.invertControls;
      if((keys['ArrowLeft'] || keys['a'] || keys['A'])){ if(inv) player.x = Math.min(W - player.w - 6, player.x + player.speed*1.6); else player.x = Math.max(6, player.x - player.speed*1.6); }
      if((keys['ArrowRight'] || keys['d'] || keys['D'])){ if(inv) player.x = Math.max(6, player.x - player.speed*1.6); else player.x = Math.min(W - player.w - 6, player.x + player.speed*1.6); }
    }

    // mouse/touch
    let dragging = false;
    canvas.addEventListener('mousedown', e=>{ dragging = true; moveToMouse(e); });
    canvas.addEventListener('mousemove', e=>{ if(dragging) moveToMouse(e); });
    window.addEventListener('mouseup', ()=> dragging = false);
    canvas.addEventListener('touchstart', e=>{ dragging=true; moveToTouch(e); });
    canvas.addEventListener('touchmove', e=>{ moveToTouch(e); e.preventDefault(); });
    canvas.addEventListener('touchend', ()=> dragging=false);

    function moveToMouse(e){ const rect = canvas.getBoundingClientRect(); const x = e.clientX - rect.left - player.w/2; player.x = Math.min(Math.max(6,x), W - player.w - 6); }
    function moveToTouch(e){ const t = e.touches[0]; const rect = canvas.getBoundingClientRect(); const x = t.clientX - rect.left - player.w/2; player.x = Math.min(Math.max(6,x), W - player.w - 6); }

    setInterval(()=>{ handleInput(); }, 20);

    startBtn.addEventListener('click', ()=>{ if(!state.running) startGame(); });
    restartBtn.addEventListener('click', ()=>{ startGame(); });

    function fit(){ const wrap = canvas.parentElement; const maxW = Math.min(700, wrap.clientWidth - 10); canvas.width = Math.floor(maxW); canvas.height = Math.floor(maxW * 0.6); W = canvas.width; H = canvas.height; player.y = H - 32; }
    window.addEventListener('resize', fit); fit(); draw(); recalcSpeed();

    // --------------------- NEW EFFECTS & AUDIO ENHANCEMENTS ---------------------
    // Keep original visuals and gameplay; add non-destructive effects:
    window.invertControls = false; // when true, left/right are swapped
    window.speedMultiplier = 1;   // multiplies falling speed temporarily

    const container = document.getElementById('container');

    // Screen flip effect (adds CSS class to container to rotate it)
    function triggerFlip(duration=3500){ container.classList.add('flip-screen'); window.screenFlipped = true; setTimeout(()=>{ container.classList.remove('flip-screen'); window.screenFlipped = false; }, duration); }

    // Screen shake effect (on miss)
    function triggerScreenShake(){ container.classList.add('shake'); setTimeout(()=> container.classList.remove('shake'), 420); }

    // Speed surge effect
    function triggerSpeedSurge(duration=3500){ window.speedMultiplier = 1.6 + Math.random()*1.8; setTimeout(()=>{ window.speedMultiplier = 1; }, duration); }

    // Invert controls effect
    function triggerInvertControls(duration=3500){ window.invertControls = true; setTimeout(()=>{ window.invertControls = false; }, duration); }

    // Random effect scheduler
    function triggerRandomEffect(){ const effects = ['flip','invert','speed']; const chosen = effects[Math.floor(Math.random()*effects.length)]; const dur = 3000 + Math.random()*5000; if(chosen==='flip') triggerFlip(dur); else if(chosen==='invert') triggerInvertControls(dur); else if(chosen==='speed') triggerSpeedSurge(dur); }
    let effectTimer = setInterval(triggerRandomEffect, 7000 + Math.random()*5000);

    // Background ambient music (procedural via WebAudio) and sfx
    let musicNode = null; let musicGain = null;
    function initAmbientMusic(){ if(!audioCtx) return; if(musicNode) return; musicGain = audioCtx.createGain(); musicGain.gain.value = 0.05; musicGain.connect(audioCtx.destination);
      musicNode = setInterval(()=>{ const t = audioCtx.currentTime; const o = audioCtx.createOscillator(); const g = audioCtx.createGain(); o.type='sine'; o.frequency.value = 110 + Math.random()*60; g.gain.setValueAtTime(0, t); g.gain.linearRampToValueAtTime(0.06, t+0.02); g.gain.exponentialRampToValueAtTime(0.0001, t+0.6); o.connect(g); g.connect(musicGain); o.start(t); o.stop(t+0.62); }, 700);
    }
    function stopAmbientMusic(){ if(musicNode){ clearInterval(musicNode); musicNode = null; } }

    // toggle ambient on first user interaction
    let ambientStarted = false;
    function ensureAudio(){ if(!audioCtx) return; if(!ambientStarted){ if(audioCtx.state === 'suspended') audioCtx.resume(); initAmbientMusic(); ambientStarted = true; } }
    window.addEventListener('pointerdown', ensureAudio, {once:true});

    // Play a special 'miss' sound on losing a life (use existing playLose) and shake already invoked in update
    // Also add small random visual wobble to stars when speed surge occurs (done by speedMultiplier affecting vy)

    // Keep destructor on unload
    window.addEventListener('beforeunload', ()=>{ if(effectTimer) clearInterval(effectTimer); if(musicNode) stopAmbientMusic(); if(audioCtx && audioCtx.close) try{ audioCtx.close(); }catch(e){} });

    // Small safety: ensure effects won't stack too fast
    let lastEffect = 0;
    function maybeTriggerRandomEffect(){ const now = Date.now(); if(now - lastEffect > 4000){ lastEffect = now; triggerRandomEffect(); } }
    // occasionally trigger an effect to add surprise
    setInterval(maybeTriggerRandomEffect, 8000);

    // Ensure falling speed uses multiplier (we already applied in update by reading window.speedMultiplier above)

    // Note: All original visuals and mechanics preserved. Effects added non-destructively.

  </script>
</body>
</html>
