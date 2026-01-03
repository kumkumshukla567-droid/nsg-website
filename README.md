index.html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>NSG Esports Guild</title>

<style>
/* ---------- GLOBAL ---------- */
body{
  margin:0;
  font-family:Arial, sans-serif;
  background:#0b0b0b;
  color:white;
  overflow-x:hidden;
}
#bgCanvas{
  position:fixed;
  top:0; left:0;
  width:100%; height:100%;
  z-index:-1;
}

/* ---------- HEADER ---------- */
header{
  background:linear-gradient(90deg,#ff0000,#ff6a00);
  text-align:center;
  padding:30px;
}
header h1{
  font-size:42px;
  animation:flicker 1.5s infinite;
}
@keyframes flicker{
  0%,100%{opacity:1;}
  50%{opacity:0.5;}
}

/* ---------- NAV ---------- */
nav{
  background:#111;
  text-align:center;
}
nav a{
  color:white;
  padding:15px 22px;
  text-decoration:none;
  display:inline-block;
  transition:0.3s;
}
nav a:hover{
  background:red;
  transform:scale(1.1);
  box-shadow:0 0 15px red;
}

/* ---------- CONTENT ---------- */
.hero{
  text-align:center;
  padding:80px 20px;
}
.card{
  background:#1a1a1a;
  margin:20px;
  padding:20px;
  border-radius:12px;
  animation:glow 2s infinite;
}
@keyframes glow{
  0%{box-shadow:0 0 5px red;}
  50%{box-shadow:0 0 25px red,0 0 40px orange;}
  100%{box-shadow:0 0 5px red;}
}

button{
  background:red;
  color:white;
  border:none;
  padding:12px 20px;
  font-size:16px;
  cursor:pointer;
  transition:0.3s;
}
button:hover{
  transform:scale(1.1);
  box-shadow:0 0 20px red;
}

/* EXIT */
.exit-btn{
  position:fixed;
  top:15px; right:15px;
  background:#222;
  color:#ff5555;
}
.exit-btn:hover{
  background:red;
  color:white;
}
</style>
</head>

<body>

<canvas id="bgCanvas"></canvas>

<audio id="hoverSound">
  <source src="https://assets.mixkit.co/sfx/preview/mixkit-arcade-game-jump-coin-216.wav">
</audio>

<script>
/* SOUND */
function playSound(){
  document.getElementById("hoverSound").play();
}

/* EXIT */
function exitSite(){
  window.location.href="https://www.google.com";
}

/* BACKGROUND PARTICLES */
const canvas = document.getElementById("bgCanvas");
const ctx = canvas.getContext("2d");

function resize(){
  canvas.width = window.innerWidth;
  canvas.height = window.innerHeight;
}
window.addEventListener("resize", resize);
resize();

let particles=[];
class Particle{
  constructor(){
    this.x=Math.random()*canvas.width;
    this.y=Math.random()*canvas.height;
    this.r=Math.random()*2+1;
    this.vx=(Math.random()-0.5)*0.5;
    this.vy=(Math.random()-0.5)*0.5;
  }
  move(){
    this.x+=this.vx;
    this.y+=this.vy;
    if(this.x<0) this.x=canvas.width;
    if(this.y<0) this.y=canvas.height;
    if(this.x>canvas.width) this.x=0;
    if(this.y>canvas.height) this.y=0;
  }
  draw(){
    ctx.beginPath();
    ctx.arc(this.x,this.y,this.r,0,Math.PI*2);
    ctx.fillStyle="rgba(255,80,0,0.8)";
    ctx.fill();
  }
}
for(let i=0;i<100;i++) particles.push(new Particle());

function animate(){
  ctx.clearRect(0,0,canvas.width,canvas.height);
  for(let i=0;i<particles.length;i++){
    particles[i].move();
    particles[i].draw();
    for(let j=i+1;j<particles.length;j++){
      let dx=particles[i].x-particles[j].x;
      let dy=particles[i].y-particles[j].y;
      let dist=Math.sqrt(dx*dx+dy*dy);
      if(dist<100){
        ctx.strokeStyle="rgba(255,100,0,"+(1-dist/100)+")";
        ctx.beginPath();
        ctx.moveTo(particles[i].x,particles[i].y);
        ctx.lineTo(particles[j].x,particles[j].y);
        ctx.stroke();
      }
    }
  }
  requestAnimationFrame(animate);
}
animate();
</script>

<button class="exit-btn" onclick="exitSite()">Exit</button>

<header>
<h1>🔥 NSG ESPORTS GUILD 🔥</h1>
<p>Fearless • Loyal • Deadly</p>
</header>

<nav>
<a href="index.html" onclick="playSound()">Home</a>
<a href="players.html" onclick="playSound()">Players</a>
<a href="tests.html" onclick="playSound()">Guild Test</a>
<a href="contact.html" onclick="playSound()">Join Us</a>
<a href="admin.html" onclick="playSound()">Admin</a>
<a href="login.html" onclick="playSound()">Login</a>
</nav>

<div class="hero">
<h2>Welcome to NSG Esports Guild</h2>
<p>Professional Free Fire Competitive Guild</p>
<button onclick="playSound()">Apply Now</button>
</div>

<div class="card">
<h2>🎯 Our Mission</h2>
<p>To dominate competitive Free Fire with skill, discipline and teamwork.</p>
</div>

<div class="card">
<h2>🏆 Achievements</h2>
<p>Custom Room Champions • Scrim Winners • Active Esports Guild</p>
</div>

</body>
</html>

admin.html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>NSG ESPORTS | Admin Dashboard</title>

<style>
body{
  margin:0;
  font-family:Arial,Helvetica,sans-serif;
  color:white;
  background:#000;
}

/* ===== LOADER ===== */
#loader{
  position:fixed;
  inset:0;
  background:#050505;
  display:flex;
  align-items:center;
  justify-content:center;
  z-index:9999;
}
.loader-ring{
  width:80px;height:80px;
  border:4px solid #222;
  border-top:4px solid #ff5e00;
  border-radius:50%;
  animation:spin 1s linear infinite;
}
@keyframes spin{to{transform:rotate(360deg);}}

/* ===== BACKGROUND ===== */
#bgCanvas{
  position:fixed;
  inset:0;
  z-index:-1;
  background:#0b0b0b;
}

/* ===== LAYOUT ===== */
.sidebar{
  width:220px;
  height:100vh;
  position:fixed;
  background:#111;
  padding:20px;
}
.sidebar h2{color:#ff5e00;}
.sidebar a{
  display:block;
  color:white;
  padding:10px;
  text-decoration:none;
  margin-top:5px;
}
.sidebar a:hover{
  background:#ff5e00;
  color:black;
  box-shadow:0 0 15px #ff5e00;
}

/* ===== MAIN ===== */
.main{
  margin-left:240px;
  padding:20px;
  animation:fadeIn 0.7s ease;
}
@keyframes fadeIn{
  from{opacity:0;transform:translateY(10px)}
  to{opacity:1}
}

/* ===== STATS ===== */
.stats{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(200px,1fr));
  gap:20px;
}
.card{
  background:#111;
  padding:20px;
  border-radius:10px;
  box-shadow:0 0 15px rgba(255,94,0,0.3);
  transition:0.3s;
}
.card:hover{
  transform:translateY(-5px);
  box-shadow:0 0 25px #ff5e00;
}
.card h3{color:#ff5e00;}

/* ===== PLAYER CARDS ===== */
.players{
  margin-top:30px;
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
  gap:20px;
}
.player{
  background:#0f0f0f;
  padding:15px;
  border-radius:10px;
  text-align:center;
  transition:0.3s;
}
.player:hover{
  box-shadow:0 0 25px #ff5e00;
  transform:scale(1.05);
}
.role{
  color:#ff5e00;
  font-size:14px;
}

/* ===== EXIT ===== */
.exit{
  background:#c0392b;
  padding:10px;
  border:none;
  border-radius:5px;
  color:white;
  cursor:pointer;
  margin-top:20px;
}
.exit:hover{
  box-shadow:0 0 15px red;
}
</style>
</head>

<body>

<!-- LOADER -->
<div id="loader">
  <div class="loader-ring"></div>
</div>

<!-- BACKGROUND -->
<canvas id="bgCanvas"></canvas>

<!-- SIDEBAR -->
<div class="sidebar">
  <h2>NSG ADMIN</h2>
  <a href="#">Dashboard</a>
  <a href="#">Players</a>
  <a href="#">Stats</a>
  <button class="exit" onclick="exitSite()">Exit</button>
</div>

<!-- MAIN -->
<div class="main">

<h1>NSG ESPORTS DASHBOARD</h1>

<!-- STATS -->
<div class="stats">
  <div class="card">
    <h3>Total Kills</h3>
    <h1 class="count" data-target="1248">0</h1>
  </div>
  <div class="card">
    <h3>Total Matches</h3>
    <h1 class="count" data-target="312">0</h1>
  </div>
  <div class="card">
    <h3>Avg KD</h3>
    <h1 class="count" data-target="3.8">0</h1>
  </div>
  <div class="card">
    <h3>Rifle Players</h3>
    <h1 class="count" data-target="12">0</h1>
  </div>
</div>

<!-- PLAYERS -->
<h2 style="margin-top:40px;color:#ff5e00;">Rifle Players</h2>
<div class="players">
  <div class="player">
    <h3>NSG Alpha</h3>
    <p class="role">Rifle Player</p>
    <p>Kills: 420</p>
  </div>
  <div class="player">
    <h3>NSG Blaze</h3>
    <p class="role">Rifle Player</p>
    <p>Kills: 390</p>
  </div>
  <div class="player">
    <h3>NSG Viper</h3>
    <p class="role">Rifle Player</p>
    <p>Kills: 438</p>
  </div>
</div>

</div>

<!-- SCRIPT -->
<script>
/* LOADER */
window.onload=()=>document.getElementById("loader").style.display="none";

/* EXIT */
function exitSite(){
  window.location.href="index.html";
}

/* COUNT ANIMATION */
document.querySelectorAll('.count').forEach(counter=>{
  let target=+counter.dataset.target;
  let current=0;
  let inc=target/80;
  function update(){
    current+=inc;
    if(current<target){
      counter.innerText=current.toFixed(1);
      requestAnimationFrame(update);
    }else{
      counter.innerText=target;
    }
  }
  update();
});

/* BACKGROUND */
const c=document.getElementById("bgCanvas"),x=c.getContext("2d");
function r(){c.width=innerWidth;c.height=innerHeight}
window.onresize=r;r();
let p=[];
for(let i=0;i<120;i++)p.push({x:Math.random()*c.width,y:Math.random()*c.height,vx:(Math.random()-0.5),vy:(Math.random()-0.5)});
function a(){
  x.clearRect(0,0,c.width,c.height);
  p.forEach(o=>{
    o.x+=o.vx;o.y+=o.vy;
    if(o.x<0)o.x=c.width;if(o.y<0)o.y=c.height;
    if(o.x>c.width)o.x=0;if(o.y>c.height)o.y=0;
    x.beginPath();x.arc(o.x,o.y,2,0,7);
    x.fillStyle="rgba(255,90,0,0.8)";
    x.fill();
  });
  requestAnimationFrame(a);
}
a();
</script>

</body>
</html>
tests.html

<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>NSG ESPORTS | Rapid Target Clash</title>

<style>
body{
  margin:0;
  font-family:Arial;
  background:#000;
  color:white;
  text-align:center;
}

h1{color:#ff5e00}
button{
  padding:12px 22px;
  background:#ff5e00;
  border:none;
  border-radius:6px;
  font-weight:bold;
  margin:5px;
}
button:hover{box-shadow:0 0 15px #ff5e00}

#arena{
  display:none;
  margin:20px auto;
  width:320px;
  display:flex;
  justify-content:space-between;
}

.target{
  width:90px;
  height:90px;
  border-radius:50%;
  display:flex;
  align-items:center;
  justify-content:center;
  font-weight:bold;
  font-size:18px;
  cursor:pointer;
  transition: all 0.2s ease;
}

.red{background:#ff0033; color:white; box-shadow:0 0 10px #ff0033;}
.yellow{background:#ffaa00; color:black; box-shadow:0 0 10px #ffaa00;}
.black{background:#111; border:2px solid #444; color:white;}

/* NEON TAP EFFECT */
@keyframes neonTap{
  0% {transform: scale(1); box-shadow:0 0 10px #fff;}
  50% {transform: scale(1.3); box-shadow:0 0 25px #0ff,0 0 50px #0ff;}
  100% {transform: scale(1); box-shadow:0 0 10px #fff;}
}
.tap{
  animation: neonTap 0.3s ease forwards;
}
</style>
</head>

<body>

<h1>Rapid Target Clash</h1>
<p>Tap the HIGHEST value target</p>

<button onclick="startGame()">Start Game</button>

<h2 id="info"></h2>

<div id="arena">
  <div class="target" onclick="hit(0)"></div>
  <div class="target" onclick="hit(1)"></div>
  <div class="target" onclick="hit(2)"></div>
</div>

<h2 id="final"></h2>

<button onclick="submit()">Submit Score</button>

<script>
let score=0, time=30, correctIndex=0, gameTimer, roundTimer;
const arena=document.getElementById("arena");
const targets=document.querySelectorAll(".target");

function startGame(){
  score=0; time=30;
  arena.style.display="flex";
  nextRound();
  update();

  gameTimer=setInterval(()=>{
    time--;
    update();
    if(time<=0) endGame();
  },1000);
}

function nextRound(){
  let values=[10,5,-5];
  values.sort(()=>Math.random()-0.5);
  correctIndex=values.indexOf(Math.max(...values));

  targets.forEach((t,i)=>{
    t.className="target";
    t.classList.add(values[i]===10?"red":values[i]===5?"yellow":"black");
    t.innerText=values[i];
  });

  clearTimeout(roundTimer);
  roundTimer=setTimeout(nextRound,1500);
}

function hit(i){
  // Neon tap effect
  targets[i].classList.add("tap");
  setTimeout(()=>targets[i].classList.remove("tap"),300);

  if(i===correctIndex){
    score+=10;
  }else{
    score=Math.max(0,score-5);
  }
  nextRound();
  update();
}

function update(){
  info.innerText=`Time: ${time}s | Score: ${score}`;
}

function endGame(){
  clearInterval(gameTimer);
  clearTimeout(roundTimer);
  arena.style.display="none";
  final.innerText=`Final Score: ${score}`;
  localStorage.setItem("rapidResult",score);
}

function submit(){
  let result=localStorage.getItem("rapidResult");
  if(!result){alert("Play first"); return;}

  fetch("https://formspree.io/f/FORM_ID_HERE",{
    method:"POST",
    headers:{'Content-Type':'application/json'},
    body:JSON.stringify({score:result,game:"Rapid Target Clash"})
  }).catch(()=>{});

  alert("Score submitted to NSG Admin!");
}
</script>

</body>
</html>

join.html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>NSG ESPORTS | Join Guild</title>
<style>
/* GLOBAL */
body{
  margin:0;
  font-family:Arial, sans-serif;
  background:#050505;
  color:white;
  text-align:center;
  overflow-x:hidden;
}

/* LOADER */
#loader{
  position:fixed; inset:0;
  display:flex; justify-content:center; align-items:center;
  background:#050505;
  z-index:9999;
}
.loader-ring{
  width:70px;height:70px;
  border:4px solid #222;
  border-top:4px solid #ff5e00;
  border-radius:50%;
  animation:spin 1s linear infinite;
}
@keyframes spin{to{transform:rotate(360deg);}}

/* BACKGROUND PARTICLES */
#bg{
  position:fixed;
  inset:0;
  z-index:-1;
  background:#000;
}
.particle{
  position:absolute;
  width:4px; height:4px;
  background:#ff5e00;
  border-radius:50%;
  opacity:0.8;
}

/* CONTAINER */
.container{
  max-width:400px;
  margin:80px auto;
  background:#0a0a0a;
  padding:30px;
  border-radius:15px;
  box-shadow:0 0 25px #ff5e00;
}
h1{
  color:#ff5e00;
  margin-bottom:20px;
  text-shadow:0 0 15px #ff5e00;
}

/* FORM */
input, select, textarea{
  width:100%;
  padding:12px;
  margin:8px 0;
  border:none;
  border-radius:8px;
  background:#111;
  color:white;
}
input:focus, select:focus, textarea:focus{
  outline:none;
  box-shadow:0 0 12px #ff5e00;
}

button{
  width:100%;
  padding:15px;
  margin-top:12px;
  background:#ff5e00;
  border:none;
  border-radius:10px;
  font-weight:bold;
  cursor:pointer;
  transition:0.3s;
  box-shadow:0 0 10px #ff5e00;
}
button:hover{
  box-shadow:0 0 25px #ff5e00, 0 0 50px #ff9a3d;
  transform:scale(1.05);
}

/* INFO TEXT */
#status, #result{
  margin-top:12px;
  color:#ff5e00;
  font-weight:bold;
}

/* NEON ANIMATION */
@keyframes glowPulse{
  0%{box-shadow:0 0 5px #ff5e00;}
  50%{box-shadow:0 0 20px #ff5e00, 0 0 40px #ff9a3d;}
  100%{box-shadow:0 0 5px #ff5e00;}
}
.glow{
  animation:glowPulse 1.2s infinite;
}
</style>
</head>
<body>

<!-- LOADER -->
<div id="loader"><div class="loader-ring"></div></div>

<!-- BACKGROUND PARTICLES -->
<div id="bg"></div>

<div class="container glow">
  <h1>Join NSG ESPORTS Guild</h1>
  <form id="joinForm">
    <input type="text" id="playerName" placeholder="Your Name" required>
    <input type="text" id="playerUID" placeholder="Game UID" required>
    <select id="role" required>
      <option value="">Select Role</option>
      <option value="Rifler">Rifler</option>
      <option value="Sniper">Sniper</option>
      <option value="Support">Support</option>
      <option value="Leader">Leader</option>
    </select>
    <textarea id="experience" placeholder="Gaming Experience"></textarea>
    <button type="submit">Submit Application</button>
  </form>
  <div id="status"></div>
</div>

<script>
/* LOADER */
window.onload=()=>document.getElementById("loader").style.display="none";

/* BACKGROUND PARTICLES */
const bg=document.getElementById("bg");
let particles=[];
for(let i=0;i<80;i++){
  let p=document.createElement("div");
  p.className="particle";
  p.style.left=Math.random()*window.innerWidth+"px";
  p.style.top=Math.random()*window.innerHeight+"px";
  p.style.width=p.style.height=(Math.random()*4+2)+"px";
  bg.appendChild(p);
  particles.push({el:p,x:p.offsetLeft,y:p.offsetTop,vx:(Math.random()-0.5),vy:(Math.random()-0.5)});
}

function animateParticles(){
  particles.forEach(p=>{
    p.x+=p.vx; p.y+=p.vy;
    if(p.x<0)p.x=window.innerWidth;
    if(p.y<0)p.y=window.innerHeight;
    if(p.x>window.innerWidth)p.x=0;
    if(p.y>window.innerHeight)p.y=0;
    p.el.style.left=p.x+"px";
    p.el.style.top=p.y+"px";
  });
  requestAnimationFrame(animateParticles);
}
animateParticles();

/* FORM SUBMISSION */
const form=document.getElementById("joinForm");
const status=document.getElementById("status");

form.addEventListener("submit",e=>{
  e.preventDefault();
  const data={
    name:document.getElementById("playerName").value,
    uid:document.getElementById("playerUID").value,
    role:document.getElementById("role").value,
    experience:document.getElementById("experience").value
  };

  fetch("https://formspree.io/f/FORM_ID_HERE",{
    method:"POST",
    headers:{'Content-Type':'application/json'},
    body:JSON.stringify(data)
  }).then(()=>{
    status.innerText="Application Submitted Successfully!";
    form.reset();
  }).catch(()=>{
    status.innerText="Error sending application.";
  });
});
</script>

</body>
</html>
login.html

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>NSG ESPORTS | Admin Login</title>
<style>
/* GLOBAL */
body{
  margin:0;
  font-family:Arial;
  background:#000;
  color:white;
  text-align:center;
  overflow-x:hidden;
}

/* LOADER */
#loader{
  position:fixed; inset:0;
  display:flex; justify-content:center; align-items:center;
  background:#050505;
  z-index:9999;
}
.loader-ring{
  width:70px;height:70px;
  border:4px solid #222;
  border-top:4px solid #ff5e00;
  border-radius:50%;
  animation:spin 1s linear infinite;
}
@keyframes spin{to{transform:rotate(360deg);}}

/* BACKGROUND PARTICLES */
#bg{
  position:fixed;
  inset:0;
  z-index:-1;
  background:#000;
}
.particle{
  position:absolute;
  width:4px; height:4px;
  background:#ff5e00;
  border-radius:50%;
  opacity:0.8;
}

/* CONTAINER */
.container{
  max-width:350px;
  margin:100px auto;
  background:#0a0a0a;
  padding:30px;
  border-radius:15px;
  box-shadow:0 0 25px #ff5e00;
}
h1{
  color:#ff5e00;
  margin-bottom:20px;
  text-shadow:0 0 15px #ff5e00;
}

/* FORM */
input{
  width:100%;
  padding:12px;
  margin:10px 0;
  border:none;
  border-radius:8px;
  background:#111;
  color:white;
  transition:0.3s;
}
input:focus{
  outline:none;
  box-shadow:0 0 12px #ff5e00;
}

button{
  width:100%;
  padding:15px;
  margin-top:12px;
  background:#ff5e00;
  border:none;
  border-radius:10px;
  font-weight:bold;
  cursor:pointer;
  transition:0.3s;
  box-shadow:0 0 10px #ff5e00;
}
button:hover{
  box-shadow:0 0 25px #ff5e00,0 0 50px #ff9a3d;
  transform:scale(1.05);
}

/* STATUS TEXT */
#status{
  margin-top:12px;
  color:#ff5e00;
  font-weight:bold;
}

/* NEON GLOW */
.glow{
  animation:glowPulse 1.2s infinite;
}
@keyframes glowPulse{
  0%{box-shadow:0 0 5px #ff5e00;}
  50%{box-shadow:0 0 20px #ff5e00,0 0 40px #ff9a3d;}
  100%{box-shadow:0 0 5px #ff5e00;}
}
</style>
</head>
<body>

<!-- LOADER -->
<div id="loader"><div class="loader-ring"></div></div>

<!-- BACKGROUND PARTICLES -->
<div id="bg"></div>

<div class="container glow">
  <h1>NSG ESPORTS Admin Login</h1>
  <form id="loginForm">
    <input type="password" id="pin" placeholder="Enter Admin PIN" required>
    <button type="submit">Login</button>
  </form>
  <div id="status"></div>
</div>

<script>
/* LOADER */
window.onload=()=>document.getElementById("loader").style.display="none";

/* BACKGROUND PARTICLES */
const bg=document.getElementById("bg");
let particles=[];
for(let i=0;i<80;i++){
  let p=document.createElement("div");
  p.className="particle";
  p.style.left=Math.random()*window.innerWidth+"px";
  p.style.top=Math.random()*window.innerHeight+"px";
  p.style.width=p.style.height=(Math.random()*4+2)+"px";
  bg.appendChild(p);
  particles.push({el:p,x:p.offsetLeft,y:p.offsetTop,vx:(Math.random()-0.5),vy:(Math.random()-0.5)});
}
function animateParticles(){
  particles.forEach(p=>{
    p.x+=p.vx; p.y+=p.vy;
    if(p.x<0)p.x=window.innerWidth;
    if(p.y<0)p.y=window.innerHeight;
    if(p.x>window.innerWidth)p.x=0;
    if(p.y>window.innerHeight)p.y=0;
    p.el.style.left=p.x+"px";
    p.el.style.top=p.y+"px";
  });
  requestAnimationFrame(animateParticles);
}
animateParticles();

/* LOGIN LOGIC */
const form=document.getElementById("loginForm");
const status=document.getElementById("status");

/* CHANGE THIS PIN */
const ADMIN_PIN="1234";

form.addEventListener("submit",e=>{
  e.preventDefault();
  let entered=document.getElementById("pin").value;
  if(entered===ADMIN_PIN){
    status.innerText="Access Granted! Redirecting...";
    setTimeout(()=>{window.location.href="admin.html";},1000);
  }else{
    status.innerText="Incorrect PIN!";
    document.getElementById("pin").value="";
  }
});
</script>

</body>
</html>
