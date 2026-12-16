<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>A Birthday Surprise for Aamir</title>
<style>
@import url('https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700;800&family=Playfair+Display:wght@700&display=swap');
*{box-sizing:border-box}body{margin:0;min-height:100vh;color:#fff;font-family:Poppins,sans-serif;background:radial-gradient(ellipse at 50% 0%,#39266f,#17112f 48%,#080916);overflow-x:hidden}
#stars,#confetti{position:fixed;inset:0;pointer-events:none}#stars{z-index:0}#confetti{z-index:5;overflow:hidden}
.wrap{position:relative;z-index:1;width:min(760px,92%);margin:auto;min-height:100vh;display:flex;align-items:center;justify-content:center;padding:32px 0}
.page{display:none;width:100%;text-align:center;animation:enter .65s ease both}.page.active{display:block}
@keyframes enter{from{opacity:0;transform:translateY(22px) scale(.98)}to{opacity:1;transform:none}}
.tag{display:inline-block;padding:8px 16px;border:1px solid #ffffff40;border-radius:30px;background:#ffffff10;color:#ffdf91;letter-spacing:2px;font-size:10px}
h1{font:700 clamp(42px,9vw,76px)/1.08 "Playfair Display",serif;margin:22px 0 12px;text-shadow:0 0 25px #b78aff80}h1 span,.gold{color:#ffdf91}
h2{font:700 clamp(25px,5vw,34px) "Playfair Display",serif;color:#ffdf91;margin:0 0 14px}
p{color:#e5defb;line-height:1.85}.sub{font-size:15px;color:#d7d0f5}
.glass{background:linear-gradient(135deg,#ffffff19,#ffffff08);border:1px solid #ffffff26;border-radius:24px;padding:clamp(20px,5vw,32px);box-shadow:0 18px 50px #0005,inset 0 1px #ffffff22;backdrop-filter:blur(12px);margin:20px auto}
button{border:0;cursor:pointer;color:#24133f;font:700 14px Poppins,sans-serif;padding:14px 24px;border-radius:40px;background:linear-gradient(100deg,#ffe59a,#ff9acb);box-shadow:0 8px 25px #ff91c655;margin:8px;transition:.2s}
button:hover{transform:translateY(-3px) scale(1.02)}button.secondary{background:#ffffff16;color:#fff;border:1px solid #ffffff40;box-shadow:none}
.step{font-size:12px;color:#bdb2e4;letter-spacing:2px;margin-bottom:18px}
.hero-icon{font-size:76px;filter:drop-shadow(0 10px 20px #ff8ac855);animation:bob 2.8s ease-in-out infinite}@keyframes bob{50%{transform:translateY(-10px) rotate(4deg)}}
.cake-stage{height:245px;display:grid;place-items:center;perspective:900px}.cake{position:relative;width:230px;height:210px;animation:float 4s ease-in-out infinite;filter:drop-shadow(0 25px 22px #0008)}
@keyframes float{0%,100%{transform:translateY(5px) rotateY(-9deg)}50%{transform:translateY(-12px) rotateY(9deg)}}
.plate{position:absolute;width:260px;height:28px;left:-15px;bottom:0;border-radius:50%;background:linear-gradient(#fff5d7,#b7a6d9 55%,#68538f)}
.layer{position:absolute;left:15px;width:200px;border-radius:12px 12px 18px 18px;background:linear-gradient(90deg,#9e3d89,#f38ac0 45%,#9d3c89);box-shadow:inset -12px 0 20px #5d1d63aa,inset 8px 0 12px #fff5}
.bottom{height:72px;bottom:18px}.top{height:62px;bottom:83px;width:174px;left:28px;background:linear-gradient(90deg,#e7a0d5,#fff0f8 48%,#c46ab4)}
.icing{position:absolute;left:28px;bottom:125px;width:174px;height:20px;border-radius:50%;background:linear-gradient(#fff,#f7c9ee)}
.drip{position:absolute;bottom:108px;left:42px;width:15px;height:24px;background:#f7c9ee;border-radius:0 0 10px 10px;box-shadow:43px 4px #f7c9ee,87px -1px #f7c9ee,128px 3px #f7c9ee}
.candle{position:absolute;bottom:143px;left:108px;width:13px;height:48px;border-radius:4px;background:repeating-linear-gradient(135deg,#fff 0 7px,#ff79ad 7px 14px)}
.flame{position:absolute;left:105px;bottom:190px;width:19px;height:27px;border-radius:50%;background:radial-gradient(circle at 50% 65%,#fff 0 15%,#ffe77c 30%,#ff8a36 70%);filter:drop-shadow(0 0 12px #ffb43b);animation:flicker .7s infinite alternate}
@keyframes flicker{to{transform:rotate(7deg) scale(.88)}}
.wish-grid{display:grid;grid-template-columns:1fr 1fr;gap:10px;text-align:left;margin-top:18px}
.wish-item{padding:12px;border-radius:14px;background:#ffffff0d;border:1px solid #ffffff18;color:#eee8ff;font-size:13px}
.scratch-wrap{position:relative;width:min(360px,100%);height:250px;margin:18px auto;border-radius:22px;overflow:hidden;border:1px solid #ffffff45;background:#ffd9eb;touch-action:none}
.reveal{position:absolute;inset:0;display:flex;flex-direction:column;align-items:center;justify-content:center;padding:18px;color:#7b245b;background:radial-gradient(circle at 50% 35%,#fff8fc,#ffd9eb 70%,#f6a9d0)}
.rose{font-size:82px;animation:bob 2.8s ease-in-out infinite}.reveal strong{font:700 22px "Playfair Display",serif;margin:7px}
#scratchCanvas{position:absolute;inset:0;width:100%;height:100%;touch-action:none;cursor:crosshair}
.progress{display:flex;justify-content:center;gap:7px;margin:0 0 22px}.dot{width:8px;height:8px;border-radius:50%;background:#ffffff35}.dot.on{background:#ffdf91;box-shadow:0 0 10px #ffdf91}
footer{font-size:11px;color:#aaa2ca;margin-top:25px}
.piece{position:absolute;top:-20px;width:9px;height:14px;animation:fall linear forwards}@keyframes fall{to{transform:translateY(110vh) rotate(720deg)}}
@media(max-width:520px){.wish-grid{grid-template-columns:1fr}.cake-stage{height:225px}.glass{padding:21px 16px}}
</style>
</head>
<body>
<canvas id="stars"></canvas><div id="confetti"></div>
<main class="wrap">
<section class="page active" id="p1">
 <div class="progress"><i class="dot on"></i><i class="dot"></i><i class="dot"></i><i class="dot"></i></div>
 <div class="tag">A SPECIAL SURPRISE FOR A SPECIAL BROTHER</div>
 <div class="hero-icon" style="margin-top:28px">🎁</div>
 <h1>Hey Aamir!<br><span>Something Special</span><br>Is Waiting For You</h1>
 <p class="sub">A little birthday surprise made with lots of love. Are you ready, Bhai?</p>
 <button onclick="go(2)">Open Your Surprise ✨</button>
 <footer>Made with ❤️ especially for Aamir Hussain</footer>
</section>

<section class="page" id="p2">
 <div class="progress"><i class="dot"></i><i class="dot on"></i><i class="dot"></i><i class="dot"></i></div>
 <div class="step">STEP 1 OF 3 · THE BIRTHDAY CELEBRATION</div>
 <div class="tag">TODAY IS YOUR DAY</div>
 <h1>Happy Birthday<br><span>Aamir Hussain!</span></h1>
 <p class="sub">Wishing you a day as wonderful and special as you are! 🎉</p>
 <div class="cake-stage"><div class="cake"><div class="plate"></div><div class="layer bottom"></div><div class="layer top"></div><div class="icing"></div><div class="drip"></div><div class="candle"></div><div class="flame"></div></div></div>
 <div class="glass"><h2>Dear Aamir, My Brother ❤️</h2><p>You're not just my best friend; you're like a real brother to me. Thank you for being there, sharing laughs and making life more memorable. May your birthday bring you endless happiness, good health, success and peace. Keep smiling, keep growing and always stay amazing. Happy Birthday, Bhai!</p></div>
 <button class="secondary" onclick="go(1)">← Back</button><button onclick="go(3)">Next Surprise →</button>
</section>

<section class="page" id="p3">
 <div class="progress"><i class="dot"></i><i class="dot"></i><i class="dot on"></i><i class="dot"></i></div>
 <div class="step">STEP 2 OF 3 · EXTRA WISHES</div>
 <div class="hero-icon">🌟</div>
 <h2>Some Extra Wishes Just for You</h2>
 <p class="sub">A few wishes from my heart, Bhai!</p>
 <div class="glass">
  <div class="wish-grid">
   <div class="wish-item">💙 May your life always be filled with happiness.</div>
   <div class="wish-item">🚀 May you achieve every dream and goal.</div>
   <div class="wish-item">🌈 May every new day bring new opportunities.</div>
   <div class="wish-item">💪 May you always stay healthy, strong and confident.</div>
   <div class="wish-item">😊 Never lose your smile or your wonderful spirit.</div>
   <div class="wish-item">🤝 May our brother-like bond stay strong forever.</div>
  </div>
 </div>
 <p>No matter where life takes us, I hope we always support each other and keep making unforgettable memories. You deserve the very best, today and always! ❤️</p>
 <button class="secondary" onclick="go(2)">← Back</button><button onclick="go(4)">One Last Surprise →</button>
</section>

<section class="page" id="p4">
 <div class="progress"><i class="dot"></i><i class="dot"></i><i class="dot"></i><i class="dot on"></i></div>
 <div class="step">STEP 3 OF 3 · SCRATCH TO REVEAL</div>
 <div class="hero-icon">🌹</div>
 <h2>A Little Surprise for You!</h2>
 <p class="sub">Scratch the purple cover with your finger or mouse. A rose and a hidden message are waiting underneath.</p>
 <div class="scratch-wrap" id="scratchWrap">
  <div class="reveal"><div class="rose">🌹</div><strong>Love you, Bhai Aamir!</strong><span>May your life bloom with happiness, success and beautiful memories. Always keep smiling! ❤️</span></div>
  <canvas id="scratchCanvas"></canvas>
 </div>
 <p class="sub" style="font-size:12px">☝️ Keep scratching to reveal the full message.</p>
 <button class="secondary" onclick="setupScratch()">↻ Reset Rose Card</button>
 <div class="glass"><h2>Happy Birthday, Bhai! 🎂</h2><p>Thank you for being a wonderful part of my life. Stay blessed, stay happy and keep shining. Lots of love! ❤️</p></div>
 <button class="secondary" onclick="go(3)">← Back</button><button onclick="celebrate()">🎉 Celebrate!</button>
</section>
</main>
<script>
// Starry night background
const starCanvas=document.getElementById('stars'),ctx=starCanvas.getContext('2d');let stars=[];
function resize(){starCanvas.width=innerWidth;starCanvas.height=innerHeight;stars=Array.from({length:100},()=>({x:Math.random()*starCanvas.width,y:Math.random()*starCanvas.height,r:Math.random()*1.6+.3,a:Math.random()}))}
function draw(){ctx.clearRect(0,0,starCanvas.width,starCanvas.height);stars.forEach(s=>{s.a=Math.max(.15,Math.min(1,s.a+(Math.random()-.5)*.08));ctx.beginPath();ctx.arc(s.x,s.y,s.r,0,Math.PI*2);ctx.fillStyle=`rgba(255,255,255,${s.a})`;ctx.fill()});requestAnimationFrame(draw)}
addEventListener('resize',resize);resize();draw();

// Show one page at a time
function go(n){document.querySelectorAll('.page').forEach(p=>p.classList.remove('active'));document.getElementById('p'+n).classList.add('active');window.scrollTo({top:0,behavior:'smooth'});if(n===4)setupScratch()}

// Scratch-off rose reveal card
const sc=document.getElementById('scratchCanvas'),sctx=sc.getContext('2d'),scratchWrap=document.getElementById('scratchWrap');let drawing=false,marks=0;
function setupScratch(){
 const r=scratchWrap.getBoundingClientRect(),dpr=window.devicePixelRatio||1;
 sc.width=r.width*dpr;sc.height=r.height*dpr;sc.style.width=r.width+'px';sc.style.height=r.height+'px';sctx.setTransform(dpr,0,0,dpr,0,0);sctx.globalCompositeOperation='source-over';
 const g=sctx.createLinearGradient(0,0,r.width,r.height);g.addColorStop(0,'#c8b9e8');g.addColorStop(.5,'#8873b8');g.addColorStop(1,'#55447f');sctx.fillStyle=g;sctx.fillRect(0,0,r.width,r.height);
 sctx.textAlign='center';sctx.fillStyle='#fff';sctx.font='700 19px Poppins';sctx.fillText('SCRATCH HERE ✨',r.width/2,r.height/2-5);sctx.font='12px Poppins';sctx.fillStyle='#eee7ff';sctx.fillText('A rose is waiting for you...',r.width/2,r.height/2+22);
 sctx.globalCompositeOperation='destination-out';marks=0;
}
function erase(e){if(!drawing)return;e.preventDefault();const r=sc.getBoundingClientRect(),x=e.clientX-r.left,y=e.clientY-r.top;sctx.beginPath();sctx.arc(x,y,25,0,Math.PI*2);sctx.fill();marks++;if(marks>70){sctx.clearRect(0,0,sc.width,sc.height)}}
sc.addEventListener('pointerdown',e=>{drawing=true;sc.setPointerCapture(e.pointerId);erase(e)});sc.addEventListener('pointermove',erase);sc.addEventListener('pointerup',()=>drawing=false);sc.addEventListener('pointercancel',()=>drawing=false);
function celebrate(){const box=document.getElementById('confetti'),colors=['#ffdf91','#ff83bd','#a58bff','#7ce8ff','#fff'];for(let i=0;i<150;i++){const b=document.createElement('i');b.className='piece';b.style.left=Math.random()*100+'vw';b.style.background=colors[Math.floor(Math.random()*colors.length)];b.style.animationDuration=(2.5+Math.random()*3)+'s';b.style.animationDelay=Math.random()*.8+'s';b.style.borderRadius=Math.random()>.5?'50%':'2px';box.appendChild(b);setTimeout(()=>b.remove(),6500)}}
</script>
</body></html>
