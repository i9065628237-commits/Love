<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Не разлюбил...</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }
    body {
      background-color: #000000;
      overflow: hidden;
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
      font-family: 'Courier New', Courier, monospace;
    }
    canvas {
      display: block;
      cursor: grab;
    }
    canvas:active {
      cursor: grabbing;
    }
    .caption {
      position: fixed;
      bottom: 6vh;
      left: 50%;
      transform: translateX(-50%);
      color: #ff4da6;
      font-size: clamp(24px, 4.5vw, 38px);
      font-weight: bold;
      letter-spacing: 3px;
      text-shadow: 0 0 12px rgba(255, 45, 135, 0.9), 0 0 28px rgba(255, 45, 135, 0.5);
      pointer-events: none;
      user-select: none;
      white-space: nowrap;
      animation: pulse 3s infinite ease-in-out;
    }
    @keyframes pulse {
      0%, 100% { opacity: 0.85; transform: translateX(-50%) scale(1); }
      50% { opacity: 1; transform: translateX(-50%) scale(1.03); }
    }
  </style>
</head>
<body>
  <canvas id="canvas"></canvas>
  <div class="caption">не разлюбил…</div>

  <script>
    const canvas = document.getElementById('canvas');
    const ctx = canvas.getContext('2d');

    let width, height;
    function resize() {
      width = canvas.width = window.innerWidth;
      height = canvas.height = window.innerHeight;
    }
    window.addEventListener('resize', resize);
    resize();

    const points = [];

    // 1. Крупный пышный многослойный бутон розы (формула Пола Найландера)
    const uSteps = 65;
    const vSteps = 120;
    const scaleBud = 215; // Увеличенный размер бутона

    for (let i = 0; i <= uSteps; i++) {
      const u = i / uSteps;
      for (let j = 0; j < vSteps; j++) {
        const v = j / vSteps;
        const theta = v * Math.PI * 16; // Много витков для густых лепестков
        const phi = (Math.PI / 2) * Math.exp(-theta / (8 * Math.PI));
        
        const petalWave = 1 - 0.5 * Math.pow((1.25 * Math.pow(1 - ((3.6 * theta) % (2 * Math.PI)) / Math.PI, 2) - 0.25), 2);
        const r = scaleBud * u * petalWave * Math.sin(phi);
        
        const px = r * Math.cos(theta);
        const pz = r * Math.sin(theta);
        const py = -245 + scaleBud * (u * petalWave * Math.cos(phi) * 1.15 - Math.pow(u, 1.8) * 0.25);

        points.push({
          x: px,
          y: py,
          z: pz,
          type: 'bud',
          char: Math.random() > 0.5 ? '1' : '0',
          shade: 0.45 + 0.55 * u
        });
      }
    }

    // 2. Чашелистики под бутоном (зелёные)
    const sepalCount = 5;
    for (let s = 0; s < sepalCount; s++) {
      const baseAngle = (s / sepalCount) * Math.PI * 2;
      for (let i = 0; i <= 15; i++) {
        const t = i / 15;
        const wMax = Math.sin(t * Math.PI) * 14;
        for (let w = -5; w <= 5; w++) {
          const offset = (w / 5) * wMax;
          const dist = 20 + t * 65;
          const ang = baseAngle + offset / dist;
          const py = -35 + Math.sin(t * Math.PI * 0.8) * 24;

          points.push({
            x: Math.cos(ang) * dist,
            y: py,
            z: Math.sin(ang) * dist,
            type: 'leaf',
            char: Math.random() > 0.5 ? '1' : '0',
            shade: 0.85
          });
        }
      }
    }

    // 3. Мощный зелёный стебель
    const stemSteps = 95;
    const stemRing = 18;
    for (let i = 0; i <= stemSteps; i++) {
      const t = i / stemSteps;
      const sy = -40 + t * 290;
      const curveX = Math.sin(t * Math.PI * 1.1) * 22;
      const radius = 8.5 - t * 2;

      for (let j = 0; j < stemRing; j++) {
        const ang = (j / stemRing) * Math.PI * 2;
        points.push({
          x: curveX + Math.cos(ang) * radius,
          y: sy,
          z: Math.sin(ang) * radius,
          type: 'stem',
          char: Math.random() > 0.5 ? '1' : '0',
          shade: 0.8
        });
      }
    }

    // 4. Крупные объёмные листья на стебле
    function addLeaf(yOffset, side, scale) {
      const lSteps = 22;
      const wSteps = 14;
      for (let i = 1; i <= lSteps; i++) {
        const u = i / lSteps;
        const leafWidth = Math.sin(u * Math.PI) * 48 * scale;
        for (let j = -wSteps; j <= wSteps; j++) {
          const v = j / wSteps;
          const lx = side * (u * 125 * scale);
          const ly = yOffset - Math.sin(u * Math.PI * 0.7) * 32 * scale + Math.abs(v) * 10;
          const lz = v * leafWidth;

          points.push({
            x: lx,
            y: ly,
            z: lz,
            type: 'leaf',
            char: Math.random() > 0.5 ? '1' : '0',
            shade: 0.6 + 0.4 * (1 - Math.abs(v))
          });
        }
      }
    }

    addLeaf(65, 1, 1.1);
    addLeaf(135, -1, 0.95);

    // Управление вращением
    let angleY = 0;
    let angleX = 0.28;
    let isDragging = false;
    let lastX = 0, lastY = 0;

    canvas.addEventListener('pointerdown', (e) => {
      isDragging = true;
      lastX = e.clientX;
      lastY = e.clientY;
    });

    window.addEventListener('pointermove', (e) => {
      if (!isDragging) return;
      angleY += (e.clientX - lastX) * 0.008;
      angleX += (e.clientY - lastY) * 0.008;
      angleX = Math.max(-1.1, Math.min(1.2, angleX));
      lastX = e.clientX;
      lastY = e.clientY;
    });

    window.addEventListener('pointerup', () => {
      isDragging = false;
    });

    // Цикл отрисовки
    function render() {
      ctx.fillStyle = '#000000';
      ctx.fillRect(0, 0, width, height);

      if (!isDragging) {
        angleY += 0.011;
      }

      // Мерцание нулей и единиц
      for (let k = 0; k < 45; k++) {
        const idx = Math.floor(Math.random() * points.length);
        points[idx].char = points[idx].char === '1' ? '0' : '1';
      }

      const cosY = Math.cos(angleY);
      const sinY = Math.sin(angleY);
      const cosX = Math.cos(angleX);
      const sinX = Math.sin(angleX);

      const fov = 620;
      const scaleFactor = Math.min(width, height) / 480;
      const projected = [];

      for (let i = 0; i < points.length; i++) {
        const p = points[i];

        const x1 = p.x * cosY - p.z * sinY;
        const z1 = p.z * cosY + p.x * sinY;

        const y2 = p.y * cosX - z1 * sinX;
        const z2 = z1 * cosX + p.y * sinX;

        const perspective = fov / (fov + z2 + 260);
        const screenX = width / 2 + x1 * perspective * scaleFactor;
        const screenY = height / 2 + (y2 - 15) * perspective * scaleFactor;

        projected.push({
          x: screenX,
          y: screenY,
          z: z2,
          scale: perspective * scaleFactor,
          type: p.type,
          char: p.char,
          shade: p.shade
        });
      }

      projected.sort((a, b) => b.z - a.z);

      ctx.textAlign = 'center';
      ctx.textBaseline = 'middle';

      for (let i = 0; i < projected.length; i++) {
        const pt = projected[i];
        const depthAlpha = Math.max(0.22, Math.min(1, (260 - pt.z) / 420));
        const fontSize = Math.max(8, Math.round(12 * pt.scale));
        ctx.font = `bold ${fontSize}px monospace`;

        if (pt.type === 'bud') {
          const r = Math.round(255 * pt.shade * depthAlpha);
          const g = Math.round(30 * pt.shade * depthAlpha);
          const b = Math.round(130 * pt.shade * depthAlpha);
          ctx.fillStyle = `rgb(${r}, ${g}, ${b})`;
        } else {
          const r = Math.round(20 * pt.shade * depthAlpha);
          const g = Math.round(240 * pt.shade * depthAlpha);
          const b = Math.round(85 * pt.shade * depthAlpha);
          ctx.fillStyle = `rgb(${r}, ${g}, ${b})`;
        }

        ctx.fillText(pt.char, pt.x, pt.y);
      }

      requestAnimationFrame(render);
    }

    render();
  </script>
</body>
</html>
