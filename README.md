# Abbas
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Happy Birthday Dad!</title>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    }

    body {
      background: linear-gradient(135deg, #1a1a2e, #16213e, #0f3460);
      color: #fff;
      min-height: 100vh;
      overflow-x: hidden;
      text-align: center;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
    }

    /* Stage 1: Balloons */
    #balloon-stage {
      position: fixed;
      inset: 0;
      overflow: hidden;
      z-index: 10;
      transition: opacity 0.8s ease;
    }

    #counter-box {
      position: relative;
      z-index: 20;
      margin-top: 25px;
      background: rgba(255, 255, 255, 0.12);
      backdrop-filter: blur(8px);
      display: inline-block;
      padding: 12px 24px;
      border-radius: 30px;
      border: 1px solid rgba(255, 255, 255, 0.25);
      box-shadow: 0 8px 25px rgba(0,0,0,0.3);
    }

    #counter-box h2 {
      font-size: 1.4rem;
      margin-bottom: 4px;
    }

    #counter-box p {
      font-size: 0.95rem;
      color: #ffd166;
    }

    .balloon {
      position: absolute;
      bottom: -140px;
      width: 68px;
      height: 85px;
      border-radius: 50% 50% 50% 50% / 40% 40% 60% 60%;
      cursor: pointer;
      animation: floatUp linear infinite;
      box-shadow: inset -8px -10px 15px rgba(0,0,0,0.2), 0 8px 18px rgba(0,0,0,0.3);
      display: flex;
      align-items: center;
      justify-content: center;
      user-select: none;
      transition: transform 0.1s;
    }

    .balloon::before {
      content: '';
      position: absolute;
      top: 14px;
      left: 16px;
      width: 14px;
      height: 24px;
      background: rgba(255,255,255,0.4);
      border-radius: 50%;
      transform: rotate(25deg);
    }

    .balloon::after {
      content: '';
      position: absolute;
      bottom: -35px;
      left: 50%;
      width: 2px;
      height: 36px;
      background: rgba(255, 255, 255, 0.6);
      transform: translateX(-50%);
    }

    .balloon:active {
      transform: scale(0.9);
    }

    @keyframes floatUp {
      0% { transform: translateY(0) rotate(-3deg); }
      50% { transform: translateY(-60vh) rotate(3deg); }
      100% { transform: translateY(-130vh) rotate(-3deg); }
    }

    /* Stage 2: Cake & Message */
    #celebration-stage {
      display: none;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      padding: 30px 20px 60px;
      width: 100%;
      max-width: 750px;
      animation: fadeIn 1s ease forwards;
    }

    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(20px); }
      to { opacity: 1; transform: translateY(0); }
    }

    .stage-title {
      font-size: 2.2rem;
      color: #ffd166;
      margin-bottom: 10px;
      text-shadow: 0 2px 12px rgba(255, 209, 102, 0.4);
    }

    #mic-status {
      margin-bottom: 20px;
      font-size: 1rem;
      color: #e0e0e0;
    }

    #enable-mic-btn {
      background: #ef476f;
      color: #fff;
      border: none;
      padding: 10px 22px;
      border-radius: 25px;
      font-size: 1rem;
      cursor: pointer;
      margin-bottom: 25px;
      box-shadow: 0 4px 15px rgba(239, 71, 111, 0.5);
      transition: transform 0.2s, background 0.2s;
    }

    #enable-mic-btn:hover {
      background: #d63a60;
      transform: scale(1.05);
    }

    /* Cake CSS */
    .cake-container {
      position: relative;
      width: 240px;
      height: 190px;
      margin: 20px auto 30px;
    }

    .plate {
      position: absolute;
      bottom: 0;
      left: 50%;
      transform: translateX(-50%);
      width: 260px;
      height: 16px;
      background: #f1f1f1;
      border-radius: 50%;
      box-shadow: 0 6px 15px rgba(0,0,0,0.4);
    }

    .layer {
      position: absolute;
      left: 50%;
      transform: translateX(-50%);
      border-radius: 12px 12px 6px 6px;
    }

    .layer-bottom {
      bottom: 10px;
      width: 220px;
      height: 65px;
      background: #5c3a21;
      border-top: 12px solid #f4a261;
    }

    .layer-middle {
      bottom: 70px;
      width: 170px;
      height: 55px;
      background: #6d462a;
      border-top: 12px solid #ffd166;
    }

    .candles {
      position: absolute;
      bottom: 122px;
      left: 50%;
      transform: translateX(-50%);
      display: flex;
      gap: 24px;
    }

    .candle {
      position: relative;
      width: 12px;
      height: 42px;
      background: repeating-linear-gradient(
        45deg,
        #fff,
        #fff 5px,
        #ef476f 5px,
        #ef476f 10px
      );
      border-radius: 4px;
      cursor: pointer;
    }

    .flame {
      position: absolute;
      top: -22px;
      left: 50%;
      transform: translateX(-50%);
      width: 14px;
      height: 22px;
      background: radial-gradient(circle at bottom, #fff 10%, #ffd166 50%, #ff7b00 90%);
      border-radius: 50% 50% 20% 20%;
      box-shadow: 0 0 18px #ff9e00, 0 0 30px #ffd166;
      animation: flicker 0.25s infinite alternate;
      transition: opacity 0.4s ease, transform 0.4s ease;
    }

    .flame.out {
      opacity: 0;
      transform: translateX(-50%) scale(0.2);
    }

    @keyframes flicker {
      from { transform: translateX(-50%) scale(1) rotate(-2deg); }
      to { transform: translateX(-50%) scale(1.08) rotate(2deg); }
    }

    /* Message & Photos */
    #final-message {
      display: none;
      margin-top: 20px;
      padding: 25px;
      background: rgba(255, 255, 255, 0.1);
      backdrop-filter: blur(10px);
      border-radius: 20px;
      border: 1px solid rgba(255, 255, 255, 0.2);
      animation: fadeIn 1.2s ease forwards;
      width: 100%;
    }

    .wish-lines p {
      font-size: 1.25rem;
      line-height: 1.7;
      margin-bottom: 10px;
      color: #fff;
    }

    .wish-lines p:last-child {
      font-size: 1.5rem;
      font-weight: bold;
      color: #ffd166;
      margin-top: 10px;
    }

    .photo-gallery {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 20px;
      margin-top: 25px;
    }

    .photo-gallery img {
      width: 260px;
      height: 260px;
      object-fit: cover;
      object-position: center top;
      background: #fff;
      border-radius: 16px;
      border: 4px solid #ffd166;
      box-shadow: 0 10px 25px rgba(0,0,0,0.4);
    }

    /* Confetti canvas */
    #confetti-canvas {
      position: fixed;
      inset: 0;
      pointer-events: none;
      z-index: 100;
    }
  </style>
</head>
<body>

  <canvas id="confetti-canvas"></canvas>

  <!-- Stage 1: Pop 10 Balloons -->
  <div id="balloon-stage">
    <div id="counter-box">
      <h2>Pop the Balloons for a Surprise! 🎈</h2>
      <p>Popped: <span id="pop-count">0</span> / 10</p>
    </div>
  </div>

  <!-- Stage 2: Cake, Candles & Message -->
  <div id="celebration-stage">
    <h1 class="stage-title">Make a Wish, Dad! 🎂</h1>
    <p id="mic-status">Click the button below and blow into your mic to blow out the candles! (Or tap the candles)</p>
    <button id="enable-mic-btn">Enable Mic to Blow Candles 🎤</button>

    <div class="cake-container">
      <div class="candles" id="candles">
        <div class="candle"><div class="flame"></div></div>
        <div class="candle"><div class="flame"></div></div>
        <div class="candle"><div class="flame"></div></div>
      </div>
      <div class="layer layer-middle"></div>
      <div class="layer layer-bottom"></div>
      <div class="plate"></div>
    </div>

    <!-- Revealed after candles are blown out -->
    <div id="final-message">
      <div class="wish-lines">
        <p>happy birthday to my best dad may u live a long and happy life.</p>
        <p>thnku for always be there for me..</p>
        <p>happy birthday &lt;3</p>
      </div>

      <div class="photo-gallery">
        <img src="pic1.jpg" alt="Happy Birthday Dad illustration">
        <img src="pic2.jpg" alt="Memory with Dad">
      </div>
    </div>
  </div>

  <script>
    const colors = ['#ef476f', '#ffd166', '#06d6a0', '#118ab2', '#ff7b00', '#9b5de5', '#f15bb5'];
    const balloonStage = document.getElementById('balloon-stage');
    const popCountEl = document.getElementById('pop-count');
    const celebrationStage = document.getElementById('celebration-stage');
    const micBtn = document.getElementById('enable-mic-btn');
    const micStatus = document.getElementById('mic-status');
    const finalMessage = document.getElementById('final-message');
    const flames = Array.from(document.querySelectorAll('.flame'));

    let poppedCount = 0;
    const targetPops = 10;
    let candlesOut = false;

    function createBalloon() {
      if (poppedCount >= targetPops) return;
      const b = document.createElement('div');
      b.className = 'balloon';
      const color = colors[Math.floor(Math.random() * colors.length)];
      b.style.backgroundColor = color;
      b.style.left = Math.random() * 88 + 'vw';
      const duration = 5 + Math.random() * 4;
      b.style.animationDuration = duration + 's';

      b.addEventListener('click', () => popBalloon(b));
      b.addEventListener('touchstart', (e) => {
        e.preventDefault();
        popBalloon(b);
      }, { passive: false });

      balloonStage.appendChild(b);

      setTimeout(() => {
        if (b.parentNode) b.remove();
      }, duration * 1000);
    }

    function popBalloon(balloon) {
      if (balloon.dataset.popped) return;
      balloon.dataset.popped = 'true';
      balloon.remove();
      poppedCount++;
      popCountEl.textContent = poppedCount;

      if (poppedCount >= targetPops) {
        balloonStage.style.opacity = '0';
        setTimeout(() => {
          balloonStage.style.display = 'none';
          celebrationStage.style.display = 'flex';
        }, 700);
      }
    }

    for (let i = 0; i < 8; i++) {
      setTimeout(createBalloon, i * 300);
    }
    const balloonInterval = setInterval(() => {
      if (poppedCount >= targetPops) {
        clearInterval(balloonInterval);
      } else {
        createBalloon();
      }
    }, 650);

    document.querySelectorAll('.candle').forEach(candle => {
      candle.addEventListener('click', () => {
        const f = candle.querySelector('.flame');
        if (f) f.classList.add('out');
        checkAllCandlesOut();
      });
    });

    function blowOutAllCandles() {
      if (candlesOut) return;
      flames.forEach(f => f.classList.add('out'));
      checkAllCandlesOut();
    }

    function checkAllCandlesOut() {
      const remaining = flames.filter(f => !f.classList.contains('out'));
      if (remaining.length === 0 && !candlesOut) {
        candlesOut = true;
        micStatus.textContent = 'Yay! Happy Birthday Dad!! 🎉';
        micBtn.style.display = 'none';
        finalMessage.style.display = 'block';
        startConfetti();
      }
    }

    micBtn.addEventListener('click', async () => {
      try {
        const stream = await navigator.mediaDevices.getUserMedia({ audio: true });
        micBtn.style.display = 'none';
        micStatus.textContent = 'Mic is on! Blow softly towards your screen/mic 💨';

        const audioCtx = new (window.AudioContext || window.webkitAudioContext)();
        const analyser = audioCtx.createAnalyser();
        const microphone = audioCtx.createMediaStreamSource(stream);
        microphone.connect(analyser);
        analyser.fftSize = 256;
        const dataArray = new Uint8Array(analyser.frequencyBinCount);

        function detectBlow() {
          if (candlesOut) {
            stream.getTracks().forEach(t => t.stop());
            return;
          }
          analyser.getByteFrequencyData(dataArray);
          let sum = 0;
          for (let i = 0; i < dataArray.length; i++) sum += dataArray[i];
          const avg = sum / dataArray.length;

          if (avg > 45) {
            blowOutAllCandles();
            stream.getTracks().forEach(t => t.stop());
            return;
          }
          requestAnimationFrame(detectBlow);
        }
        detectBlow();
      } catch (err) {
        micStatus.textContent = 'Could not access microphone. Just tap the candles to blow them out!';
      }
    });

    function startConfetti() {
      const canvas = document.getElementById('confetti-canvas');
      const ctx = canvas.getContext('2d');
      canvas.width = window.innerWidth;
      canvas.height = window.innerHeight;

      const pieces = Array.from({ length: 120 }, () => ({
        x: Math.random() * canvas.width,
        y: Math.random() * canvas.height - canvas.height,
        w: 8 + Math.random() * 8,
        h: 6 + Math.random() * 6,
        color: colors[Math.floor(Math.random() * colors.length)],
        speed: 2 + Math.random() * 4,
        angle: Math.random() * 360
      }));

      function draw() {
        ctx.clearRect(0, 0, canvas.width, canvas.height);
        pieces.forEach(p => {
          ctx.save();
          ctx.translate(p.x, p.y);
          ctx.rotate((p.angle * Math.PI) / 180);
          ctx.fillStyle = p.color;
          ctx.fillRect(-p.w / 2, -p.h / 2, p.w, p.h);
          ctx.restore();
          p.y += p.speed;
          p.angle += 2;
          if (p.y > canvas.height) p.y = -20;
        });
        requestAnimationFrame(draw);
      }
      draw();
    }
  </script>
</body>
</html>
