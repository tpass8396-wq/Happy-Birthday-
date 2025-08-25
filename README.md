# Happy-Birthday-
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Happy Birthday Karuna🌸</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts -->
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@600;700&family=Inter:wght@400;500&display=swap" rel="stylesheet">
  <!-- Three.js -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r148/three.min.js"></script>
  <!-- GSAP -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/gsap.min.js"></script>
  <!-- Canvas Confetti -->
  <script src="https://cdn.jsdelivr.net/npm/canvas-confetti@1.6.0/dist/confetti.browser.min.js"></script>
  <style>
    body {
      margin: 0;
      background: #0c0a09;
      font-family: 'Inter', sans-serif;
      overflow-x: hidden;
    }
    h1, h2 {
      font-family: 'Playfair Display', serif;
      background: linear-gradient(90deg, #ffafcc, #fff0f6);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }
    .aurora {
      position: fixed;
      width: 100%;
      height: 100%;
      overflow: hidden;
      z-index: -2;
    }
    .aurora::before, .aurora::after {
      content: "";
      position: absolute;
      width: 200%;
      height: 200%;
      background: radial-gradient(circle at center, hsla(333,70%,55%,.4), transparent 60%),
                  radial-gradient(circle at 30% 70%, hsla(282,82%,54%,.3), transparent 60%),
                  radial-gradient(circle at 70% 40%, hsla(210,89%,60%,.3), transparent 60%),
                  radial-gradient(circle at 80% 80%, hsla(35,90%,60%,.3), transparent 60%);
      animation: aurora 30s ease-in-out infinite;
    }
    @keyframes aurora {
      0%, 100% { transform: translate(0, 0) scale(1); }
      50% { transform: translate(-10%, -10%) scale(1.2); }
    }
    .glass-card {
      background: rgba(255, 255, 255, 0.05);
      border: 1px solid rgba(255, 255, 255, 0.2);
      backdrop-filter: blur(20px);
      box-shadow: 0 8px 32px rgba(0,0,0,0.4);
      border-radius: 1.5rem;
      padding: 2rem;
      max-width: 600px;
      margin: auto;
      text-align: center;
    }
    .progress-bar {
      position: fixed;
      top: 0;
      left: 50%;
      transform: translateX(-50%);
      width: 80%;
      height: 6px;
      background: rgba(255,255,255,0.1);
      border-radius: 999px;
      overflow: hidden;
      z-index: 50;
    }
    .progress-fill {
      height: 100%;
      width: 0;
      background: linear-gradient(90deg,#ff758c,#ff2e63);
      transition: width 0.6s ease;
    }
    .btn {
      display: inline-block;
      padding: 0.75rem 2rem;
      border-radius: 999px;
      background: linear-gradient(90deg,#ff758c,#ff2e63);
      color: white;
      font-weight: 600;
      margin-top: 1.5rem;
      transition: transform 0.2s ease, box-shadow 0.2s ease;
      box-shadow: 0 0 12px rgba(255, 46, 99, 0.6);
    }
    .btn:hover {
      transform: scale(1.05) translateY(-2px);
      box-shadow: 0 0 20px rgba(255, 46, 99, 0.9);
    }
    .btn:active {
      transform: scale(0.95);
    }
    .hidden-step { display: none; }
    .polaroid {
      background: white;
      padding: 10px;
      border: 1px solid #ccc;
      border-radius: 8px;
      display: inline-block;
      transform-style: preserve-3d;
      transition: transform 0.3s ease;
    }
    .polaroid img {
      width: 100%;
      border-radius: 4px;
    }
    .polaroid-caption {
      margin-top: 8px;
      font-size: 0.85rem;
      color: #333;
    }
  </style>
</head>
<body>
  <div class="aurora"></div>
  <canvas id="bg-hearts"></canvas>
  <div class="progress-bar"><div class="progress-fill" id="progress"></div></div>

  <!-- Steps -->
  <div id="steps" class="flex flex-col items-center justify-center min-h-screen text-center px-4">
    <!-- Step 1 -->
    <div class="glass-card step" id="step-1">
      <div class="text-6xl animate-pulse mb-4">❤️</div>
      <h1 class="text-4xl mb-4">Hey Beautiful,</h1>
      <p class="text-gray-200">I built a little world for you, just to bring a smile to your face on your special day.</p>
      <button class="btn" onclick="nextStep()">Let's Begin</button>
    </div>

    <!-- Step 2 -->
    <div class="glass-card step hidden-step" id="step-2">
      <div class="text-6xl mb-4">🎉</div>
      <h1 class="text-4xl mb-4">Happy Birthday Baccha!</h1>
      <p class="text-gray-200">Another year of you making the world brighter. Your existence is a gift, and I'm so lucky to witness it.</p>
      <button class="btn" onclick="nextStep()">Ajun Ahe br...🐵</button>
    </div>

    <!-- Step 3 -->
    <div class="glass-card step hidden-step" id="step-3">
      <h1 class="text-3xl mb-6">A Few Things I Adore About You</h1>
      <div class="grid grid-cols-2 gap-4 text-left">
        <div class="col-span-2 p-4 rounded-xl bg-white/10">
          <h2 class="font-bold">✨ Your Unmatched Kindness</h2>
          <p>The genuine warmth you show to everyone is something truly rare and beautiful.</p>
        </div>
        <div class="p-4 rounded-xl bg-white/10">
          <h2 class="font-bold">😊 That Smile 👀 Those Eyes</h2>
          <p>It's a work of art.</p>
        </div>
        <div class="col-span-2 p-4 rounded-xl bg-white/10">
          <h2 class="font-bold">🌟 Your Radiant Spirit</h2>
          <p>Your passion for life is infectious and you. Being around you makes everything feel more exciting and possible.</p>
        </div>
      </div>
      <button class="btn" onclick="nextStep()">Remember this?(Website banavliye na ithe photo upload nai karu shakat na Shafety Sathi) Imagine Our 1st Meeting</button>
    </div>

    <!-- Step 4 -->
    <div class="glass-card step hidden-step" id="step-4">
      <h1 class="text-3xl mb-4">That One Time...</h1>
      <div class="flex justify-center mb-4">
        <div class="polaroid" id="polaroid">
          <img src="https://i.ibb.co/6Z6XgCg/crush.webp" alt="Memory">
          <div class="polaroid-caption">Our favorite memory.</div>
        </div>
      </div>
      <p class="text-gray-200">Every moment with you feels like a scene from a movie I'd watch on repeat.</p>
      <button class="btn" onclick="nextStep()">One last thing...</button>
    </div>

    <!-- Step 5 -->
    <div class="glass-card step hidden-step" id="step-5">
      <div class="text-6xl mb-4">🎂</div>
      <h1 class="text-4xl mb-4">My Wish For You</h1>
      <p class="text-gray-200">May the next year bring you all the love, success, and pure happiness you so rightfully deserve. May your dreams soar higher than ever.</p>
      <div id="final-message" class="mt-6 text-2xl font-bold hidden">Happy Birthday, my crush! ❤️</div>
      <button class="btn" id="celebrate-btn" onclick="celebrate()">Celebrate!</button>
    </div>
  </div>

  <script>
    let currentStep = 1;
    function nextStep(){
      document.getElementById(`step-${currentStep}`).classList.add('hidden-step');
      currentStep++;
      document.getElementById(`step-${currentStep}`).classList.remove('hidden-step');
      document.getElementById("progress").style.width = ((currentStep-1)/4)*100+"%";
    }

    function celebrate(){
      document.getElementById("celebrate-btn").style.display = 'none';
      let msg = document.getElementById("final-message");
      msg.classList.remove('hidden');
      gsap.fromTo(msg,{y:50,opacity:0},{y:0,opacity:1,duration:1});

      // Confetti bursts
      const duration = 5 * 1000;
      const end = Date.now() + duration;
      (function frame(){
        confetti({ particleCount: 5, angle: 60, spread: 55, origin: { x: 0 } });
        confetti({ particleCount: 5, angle: 120, spread: 55, origin: { x: 1 } });
        if (Date.now() < end) requestAnimationFrame(frame);
      }());
    }

    // Polaroid tilt
    const polaroid = document.getElementById("polaroid");
    if(polaroid){
      polaroid.addEventListener('mousemove', e => {
        const rect = polaroid.getBoundingClientRect();
        const x = e.clientX - rect.left;
        const y = e.clientY - rect.top;
        const centerX = rect.width/2;
        const centerY = rect.height/2;
        const rotateX = ((y-centerY)/centerY)*10;
        const rotateY = ((x-centerX)/centerX)*-10;
        polaroid.style.transform = `rotateX(${rotateX}deg) rotateY(${rotateY}deg)`;
      });
      polaroid.addEventListener('mouseleave', ()=>{
        polaroid.style.transform = 'rotateX(0) rotateY(0)';
      });
    }

    // Three.js Hearts
    const scene = new THREE.Scene();
    const camera = new THREE.PerspectiveCamera(75, window.innerWidth/window.innerHeight, 0.1, 1000);
    const renderer = new THREE.WebGLRenderer({canvas: document.getElementById('bg-hearts'), alpha:true});
    renderer.setSize(window.innerWidth, window.innerHeight);
    camera.position.z = 5;

    const hearts = [];
    const heartShape = new THREE.Shape();
    heartShape.moveTo(0, 0);
    heartShape.bezierCurveTo(0, 0, 0, -0.5, -0.25, -0.5);
    heartShape.bezierCurveTo(-0.5, -0.5, -0.5, 0, -0.5, 0);
    heartShape.bezierCurveTo(-0.5, 0.5, 0, 0.75, 0, 1);
    heartShape.bezierCurveTo(0, 0.75, 0.5, 0.5, 0.5, 0);
    heartShape.bezierCurveTo(0.5, 0, 0.5, -0.5, 0.25, -0.5);
    heartShape.bezierCurveTo(0, -0.5, 0, 0, 0, 0);
    const geometry = new THREE.ExtrudeGeometry(heartShape,{depth:0.2, bevelEnabled:true, bevelSegments:1, steps:1, bevelSize:0.05, bevelThickness:0.05});

    for(let i=0;i<20;i++){
      const material = new THREE.MeshPhongMaterial({color:0xff4d6d, shininess:100});
      const mesh = new THREE.Mesh(geometry, material);
      mesh.position.set((Math.random()-0.5)*10,(Math.random()-0.5)*10,(Math.random()-0.5)*10);
      mesh.rotation.set(Math.random()*Math.PI, Math.random()*Math.PI, 0);
      scene.add(mesh);
      hearts.push(mesh);
    }
    const light = new THREE.PointLight(0xffffff,1);
    light.position.set(5,5,5);
    scene.add(light);

    function animate(){
      requestAnimationFrame(animate);
      hearts.forEach((h,i)=>{
        h.rotation.y += 0.005;
        h.position.y += Math.sin(Date.now()*0.001+i)*0.0005;
      });
      renderer.render(scene,camera);
    }
    animate();

    window.addEventListener('resize', ()=>{
      camera.aspect = window.innerWidth/window.innerHeight;
      camera.updateProjectionMatrix();
      renderer.setSize(window.innerWidth, window.innerHeight);
    });
  </script>
</body>
</html>
