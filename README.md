<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Snake</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      background: #0a0a0f;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      min-height: 100vh;
      font-family: 'Courier New', monospace;
      color: #e0e0e0;
    }

    h1 {
      font-size: 2.5rem;
      letter-spacing: 0.3em;
      color: #4ade80;
      text-shadow: 0 0 20px #4ade8088;
      margin-bottom: 12px;
    }

    #hud {
      display: flex;
      gap: 40px;
      margin-bottom: 16px;
      font-size: 1rem;
      letter-spacing: 0.1em;
    }

    #hud span { color: #9ca3af; }
    #hud strong { color: #f9fafb; font-size: 1.2rem; }

    #canvas-wrap {
      position: relative;
    }

    canvas {
      display: block;
      border: 2px solid #1f2937;
      border-radius: 4px;
      box-shadow: 0 0 40px #4ade8022;
    }

    #overlay {
      position: absolute;
      inset: 0;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      background: rgba(10, 10, 15, 0.85);
      border-radius: 4px;
      gap: 16px;
    }

    #overlay h2 {
      font-size: 2rem;
      color: #f87171;
      text-shadow: 0 0 16px #f8717188;
      letter-spacing: 0.2em;
    }

    #overlay.start h2 { color: #4ade80; text-shadow: 0 0 16px #4ade8088; }

    #overlay p {
      color: #9ca3af;
      font-size: 0.95rem;
    }

    button {
      margin-top: 8px;
      padding: 12px 36px;
      background: transparent;
      border: 2px solid #4ade80;
      color: #4ade80;
      font-family: inherit;
      font-size: 1rem;
      letter-spacing: 0.15em;
      cursor: pointer;
      border-radius: 2px;
      transition: background 0.15s, box-shadow 0.15s;
    }

    button:hover {
      background: #4ade8022;
      box-shadow: 0 0 14px #4ade8055;
    }

    #controls {
      margin-top: 20px;
      display: grid;
      grid-template-columns: repeat(3, 44px);
      grid-template-rows: repeat(2, 44px);
      gap: 6px;
    }

    .dpad {
      width: 44px;
      height: 44px;
      background: #1f2937;
      border: 1px solid #374151;
      border-radius: 4px;
      display: flex;
      align-items: center;
      justify-content: center;
      cursor: pointer;
      font-size: 1.1rem;
      user-select: none;
      transition: background 0.1s;
      -webkit-tap-highlight-color: transparent;
    }

    .dpad:active { background: #374151; }
    .dpad.up    { grid-column: 2; grid-row: 1; }
    .dpad.left  { grid-column: 1; grid-row: 2; }
    .dpad.down  { grid-column: 2; grid-row: 2; }
    .dpad.right { grid-column: 3; grid-row: 2; }
  </style>
</head>
<body>

<h1>SNAKE</h1>

<div id="hud">
  <div><span>SCORE </span><strong id="score">0</strong></div>
  <div><span>BEST &nbsp;</span><strong id="best">0</strong></div>
  <div><span>LEVEL </span><strong id="level">1</strong></div>
</div>

<div id="canvas-wrap">
  <canvas id="c"></canvas>
  <div id="overlay" class="start">
    <h2>SNAKE</h2>
    <p>Use arrow keys or WASD to move</p>
    <p>Eat food to grow and level up</p>
    <button id="btn">START GAME</button>
  </div>
</div>

<div id="controls">
  <div class="dpad up"    data-dir="UP">▲</div>
  <div class="dpad left"  data-dir="LEFT">◀</div>
  <div class="dpad down"  data-dir="DOWN">▼</div>
  <div class="dpad right" data-dir="RIGHT">▶</div>
</div>

<script>
  const COLS = 24, ROWS = 24, CELL = 20;
  const canvas = document.getElementById('c');
  const ctx = canvas.getContext('2d');
  canvas.width  = COLS * CELL;
  canvas.height = ROWS * CELL;

  const overlay  = document.getElementById('overlay');
  const btn      = document.getElementById('btn');
  const scoreEl  = document.getElementById('score');
  const bestEl   = document.getElementById('best');
  const levelEl  = document.getElementById('level');

  const DIR = { UP:[0,-1], DOWN:[0,1], LEFT:[-1,0], RIGHT:[1,0] };
  const KEY_MAP = {
    ArrowUp:'UP', ArrowDown:'DOWN', ArrowLeft:'LEFT', ArrowRight:'RIGHT',
    w:'UP', s:'DOWN', a:'LEFT', d:'RIGHT',
    W:'UP', S:'DOWN', A:'LEFT', D:'RIGHT'
  };

  let snake, dir, nextDir, food, score, level, gameLoop, running;
  let best = +localStorage.getItem('snakeBest') || 0;
  bestEl.textContent = best;

  function baseSpeed() { return Math.max(60, 180 - (level - 1) * 15); }

  function init() {
    snake   = [{x:12, y:12},{x:11,y:12},{x:10,y:12}];
    dir     = DIR.RIGHT;
    nextDir = DIR.RIGHT;
    score   = 0;
    level   = 1;
    scoreEl.textContent = 0;
    levelEl.textContent = 1;
    placeFood();
    draw();
  }

  function placeFood() {
    const occupied = new Set(snake.map(s => `${s.x},${s.y}`));
    let f;
    do { f = {x: randInt(0,COLS-1), y: randInt(0,ROWS-1)}; }
    while (occupied.has(`${f.x},${f.y}`));
    food = f;
  }

  function randInt(a,b) { return a + Math.floor(Math.random() * (b - a + 1)); }

  function step() {
    dir = nextDir;
    const head = { x: snake[0].x + dir[0], y: snake[0].y + dir[1] };

    // Wall collision
    if (head.x < 0 || head.x >= COLS || head.y < 0 || head.y >= ROWS) return end();
    // Self collision
    if (snake.some(s => s.x === head.x && s.y === head.y)) return end();

    snake.unshift(head);

    if (head.x === food.x && head.y === food.y) {
      score++;
      scoreEl.textContent = score;
      if (score % 5 === 0) { level++; levelEl.textContent = level; }
      if (score > best) { best = score; bestEl.textContent = best; localStorage.setItem('snakeBest', best); }
      placeFood();
      clearInterval(gameLoop);
      gameLoop = setInterval(step, baseSpeed());
    } else {
      snake.pop();
    }

    draw();
  }

  function draw() {
    // Background
    ctx.fillStyle = '#0d1117';
    ctx.fillRect(0, 0, canvas.width, canvas.height);

    // Grid dots
    ctx.fillStyle = '#161b22';
    for (let x = 0; x < COLS; x++)
      for (let y = 0; y < ROWS; y++)
        ctx.fillRect(x*CELL + CELL/2 - 1, y*CELL + CELL/2 - 1, 2, 2);

    // Food — glowing red circle
    const fx = food.x * CELL + CELL/2, fy = food.y * CELL + CELL/2;
    ctx.save();
    ctx.shadowColor = '#f87171';
    ctx.shadowBlur  = 12;
    ctx.fillStyle   = '#f87171';
    ctx.beginPath();
    ctx.arc(fx, fy, CELL/2 - 3, 0, Math.PI*2);
    ctx.fill();
    ctx.restore();

    // Snake
    snake.forEach((seg, i) => {
      const t = i / snake.length;
      const g = Math.round(174 - t * 80);
      ctx.save();
      ctx.shadowColor = i === 0 ? '#4ade80' : 'transparent';
      ctx.shadowBlur  = i === 0 ? 10 : 0;
      ctx.fillStyle   = `rgb(${Math.round(30 + t*20)}, ${g}, ${Math.round(80 - t*40)})`;
      const pad = i === 0 ? 1 : 2;
      roundRect(ctx, seg.x*CELL + pad, seg.y*CELL + pad, CELL - pad*2, CELL - pad*2, i === 0 ? 4 : 3);
      ctx.fill();
      ctx.restore();

      // Eyes on head
      if (i === 0) {
        ctx.fillStyle = '#0d1117';
        const [ex1, ey1, ex2, ey2] = eyePositions(seg, dir);
        ctx.beginPath(); ctx.arc(ex1, ey1, 2, 0, Math.PI*2); ctx.fill();
        ctx.beginPath(); ctx.arc(ex2, ey2, 2, 0, Math.PI*2); ctx.fill();
      }
    });
  }

  function eyePositions(head, d) {
    const cx = head.x*CELL + CELL/2, cy = head.y*CELL + CELL/2;
    if (d === DIR.RIGHT) return [cx+4, cy-4, cx+4, cy+4];
    if (d === DIR.LEFT)  return [cx-4, cy-4, cx-4, cy+4];
    if (d === DIR.UP)    return [cx-4, cy-4, cx+4, cy-4];
    return [cx-4, cy+4, cx+4, cy+4];
  }

  function roundRect(ctx, x, y, w, h, r) {
    ctx.beginPath();
    ctx.moveTo(x+r, y);
    ctx.lineTo(x+w-r, y); ctx.arcTo(x+w, y,   x+w, y+r,   r);
    ctx.lineTo(x+w, y+h-r); ctx.arcTo(x+w, y+h, x+w-r, y+h, r);
    ctx.lineTo(x+r, y+h); ctx.arcTo(x,   y+h, x,   y+h-r, r);
    ctx.lineTo(x, y+r);   ctx.arcTo(x,   y,   x+r, y,     r);
    ctx.closePath();
  }

  function start() {
    overlay.style.display = 'none';
    running = true;
    init();
    gameLoop = setInterval(step, baseSpeed());
  }

  function end() {
    clearInterval(gameLoop);
    running = false;
    overlay.className = '';
    overlay.innerHTML = `
      <h2>GAME OVER</h2>
      <p>Score: <strong style="color:#f9fafb">${score}</strong> &nbsp;|&nbsp; Best: <strong style="color:#f9fafb">${best}</strong></p>
      <button id="btn">PLAY AGAIN</button>`;
    overlay.style.display = 'flex';
    document.getElementById('btn').addEventListener('click', start);
  }

  function setDir(name) {
    const d = DIR[name];
    if (!d) return;
    // Prevent reversing
    if (d[0] === -dir[0] && d[1] === -dir[1]) return;
    nextDir = d;
  }

  document.addEventListener('keydown', e => {
    const mapped = KEY_MAP[e.key];
    if (mapped) { e.preventDefault(); setDir(mapped); }
    if ((e.key === ' ' || e.key === 'Enter') && !running) start();
  });

  document.querySelectorAll('.dpad').forEach(el => {
    el.addEventListener('click', () => {
      if (!running) return;
      setDir(el.dataset.dir);
    });
    // Touch support
    el.addEventListener('touchstart', e => { e.preventDefault(); setDir(el.dataset.dir); }, {passive:false});
  });

  btn.addEventListener('click', start);

  init(); // Draw initial board behind overlay
</script>
</body>
</html>
