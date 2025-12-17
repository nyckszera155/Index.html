<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Ano Novo 2026 - Link Direto</title>
    <style>
        :root { --gold: #ffd700; }
        * { box-sizing: border-box; -webkit-tap-highlight-color: transparent; touch-action: none; }
        body, html { margin: 0; padding: 0; width: 100%; height: 100%; overflow: hidden; background: #000; font-family: 'Courier New', monospace; }
        #game { width: 100vw; height: 100vh; position: relative; background: radial-gradient(circle at center, #001f3f 0%, #000 100%); overflow: hidden; }
        #score-box { position: absolute; top: 40px; width: 100%; text-align: center; z-index: 1500; pointer-events: none;}
        #score { font-size: 90px; color: var(--gold); margin: 0; text-shadow: 4px 4px #000; }
        .year-tag { color: white; font-size: 18px; letter-spacing: 5px; margin-top: -10px; opacity: 0.8; }
        #drama-screen { position: absolute; inset: 0; background: rgba(0,0,0,0.9); display: none; flex-direction: column; align-items: center; justify-content: center; z-index: 2000; color: white; text-align: center; }
        #bird { width: 50px; height: 40px; position: absolute; left: 80px; top: 50%; z-index: 1000; }
        .sprite { font-size: 40px; display: flex; align-items: center; justify-content: center; filter: drop-shadow(0 0 10px gold); }
        .pipe { width: 80px; position: absolute; z-index: 500; background: #b8860b; border: 3px solid #fff; transition: background 0.2s; }
        .glow { background: var(--gold) !important; box-shadow: 0 0 30px var(--gold); }
        #msg-start { position: absolute; top: 60%; width: 100%; text-align: center; font-size: 18px; color: white; z-index: 1500; text-shadow: 2px 2px #000; }
        .star { position: absolute; background: white; border-radius: 50%; pointer-events: none; }
    </style>
</head>
<body onclick="handleInput()" ontouchstart="handleInput()">
    <div id="game">
        <div id="score-box"><p id="score">0</p><p class="year-tag">GLOBO 2026</p></div>
        <div id="drama-screen"><h1 id="drama-msg" style="color:var(--gold)">HOJE É UM NOVO DIA!</h1><p style="color:red; font-size: 24px;">(MAIS RÁPIDO!)</p></div>
        <div id="msg-start">HOJE É UM NOVO DIA...<br><small>TOQUE PARA O TOQUE 8-BIT</small></div>
        <div id="bird"><div class="sprite">🚀</div></div>
    </div>

<script>
    const birdEl = document.getElementById('bird');
    const scoreEl = document.getElementById('score');
    const msgStart = document.getElementById('msg-start');
    const dramaScreen = document.getElementById('drama-screen');
    const game = document.getElementById('game');
    let birdY, velocity, score, isPlaying = false, isDramatizing = false, pipes = [], frame = 0, speed = 4.0, freq = 90;
    const gravity = 0.3, jump = -6.5;

    let audioCtx;
    const melodia = [392, 392, 440, 392, 523, 493, 392, 392, 440, 392, 587, 523, 523, 523, 587, 523, 698, 659];
    let noteIdx = 0;

    function nextNote() {
        if (!isPlaying || isDramatizing) return;
        const osc = audioCtx.createOscillator();
        const g = audioCtx.createGain();
        osc.type = 'square';
        osc.frequency.value = melodia[noteIdx % melodia.length];
        g.gain.setValueAtTime(0.08, audioCtx.currentTime);
        g.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + 0.4);
        osc.connect(g); g.connect(audioCtx.destination);
        osc.start(); osc.stop(audioCtx.currentTime + 0.4);
        noteIdx++;
        setTimeout(nextNote, 450);
    }

    function handleInput() {
        if (!audioCtx) { audioCtx = new (window.AudioContext || window.webkitAudioContext)(); nextNote(); }
        if (isDramatizing) return;
        if (!isPlaying) {
            birdY = window.innerHeight/2; velocity = 0; score = 0; frame = 0; speed = 4.0;
            pipes.forEach(p => { p.t.remove(); p.b.remove(); });
            pipes = []; scoreEl.innerText = '0'; msgStart.style.display = 'none';
            isPlaying = true; requestAnimationFrame(loop);
        } else { velocity = jump; }
    }

    function triggerDrama() {
        isDramatizing = true;
        dramaScreen.style.display = 'flex';
        setTimeout(() => { dramaScreen.style.display = 'none'; isDramatizing = false; speed += 0.6; requestAnimationFrame(loop); }, 2200);
    }

    function loop() {
        if (!isPlaying || isDramatizing) return;
        frame++; velocity += gravity; birdY += velocity;
        birdEl.style.top = birdY + 'px';
        birdEl.style.transform = `rotate(${Math.min(Math.max(velocity * 4, -20), 40)}deg)`;
        if (frame % freq === 0) createPipe();
        const hbX = 80 + 10; const hbY = birdY + 10; const hbW = 30; const hbH = 20;
        for (let i = pipes.length - 1; i >= 0; i--) {
            let p = pipes[i]; p.x -= speed;
            p.t.style.left = p.x + 'px'; p.b.style.left = p.x + 'px';
            if (hbX + hbW > p.x && hbX < p.x + 80) { if (hbY < p.tL || hbY + hbH > p.bL) isPlaying = false; }
            if (!p.passed && p.x < 80) { p.passed = true; score++; scoreEl.innerText = score; p.t.classList.add('glow'); p.b.classList.add('glow'); if (score % 10 === 0) { triggerDrama(); return; } }
            if (p.x < -100) { p.t.remove(); p.b.remove(); pipes.splice(i, 1); }
        }
        if (birdY > window.innerHeight || birdY < -50) isPlaying = false;
        if (!isPlaying) { msgStart.innerHTML = "FIM DE JOGO!<br>TOQUE PARA RECOMEÇAR"; msgStart.style.display = 'block'; }
        else { requestAnimationFrame(loop); }
    }

    function createPipe() {
        const gap = 200; const h = window.innerHeight;
        const center = (Math.random() * (h * 0.4)) + (h * 0.3);
        const tH = center - gap/2;
        const t = document.createElement('div'); t.className = 'pipe'; t.style.height = tH + 'px'; t.style.top = '0'; t.style.left = window.innerWidth + 'px';
        const b = document.createElement('div'); b.className = 'pipe'; b.style.height = (h - (center + gap/2)) + 'px'; b.style.bottom = '0'; b.style.left = window.innerWidth + 'px';
        game.appendChild(t); game.appendChild(b);
        pipes.push({ x: window.innerWidth, t: t, b: b, tL: tH, bL: center + gap/2, passed: false });
    }

    for(let i=0; i<40; i++) {
        const s = document.createElement('div'); s.className = 'star'; s.style.width = s.style.height = Math.random()*3+'px';
        s.style.left = Math.random()*100+'vw'; s.style.top = Math.random()*100+'vh'; game.appendChild(s);
    }
</script>
</body>
</html>
