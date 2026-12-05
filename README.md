# -infinity-rush
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>INFINITY RUSH</title>
<style>
*{box-sizing:border-box}
body{
margin:0;min-height:100vh;overflow:hidden;
display:flex;align-items:center;justify-content:center;
font-family:Arial,sans-serif;color:white;
background:radial-gradient(ellipse at center,#28105b,#080318 75%);
}
.stars{
position:fixed;inset:0;pointer-events:none;
background-image:
radial-gradient(2px 2px at 20px 30px,#fff,transparent),
radial-gradient(2px 2px at 100px 150px,#d8aaff,transparent),
radial-gradient(2px 2px at 200px 80px,#fff,transparent),
radial-gradient(2px 2px at 300px 250px,#d8aaff,transparent);
background-size:350px 300px;
animation:twinkle 4s infinite alternate;
}
@keyframes twinkle{from{opacity:.3}to{opacity:1}}
.game{position:relative;width:94%;max-width:430px;text-align:center}
h1{
font-size:36px;color:#e3b4ff;
text-shadow:0 0 10px #a000ff,0 0 30px #a000ff;
letter-spacing:3px;
}
.subtitle{color:#c8a9ff;letter-spacing:4px;font-size:12px}
.machine{
padding:22px 15px;background:linear-gradient(145deg,#241044,#09051c);
border:2px solid #b65aff;border-radius:22px;
box-shadow:0 0 25px #9d35ff, inset 0 0 20px #481276;
}
.balance{font-size:19px;margin-bottom:20px}
.balance span{color:#ffd86b;font-weight:bold}
.slots{display:flex;gap:9px;justify-content:center}
.slot{
width:33%;height:100px;display:flex;align-items:center;
justify-content:center;background:linear-gradient(#fff,#d5c7ff);
border:3px solid #b77aff;border-radius:14px;
font-size:48px;color:#180b30;
box-shadow:0 0 15px #ae51ff;
}
.spinning{animation:roll .12s infinite alternate}
@keyframes roll{from{transform:translateY(-5px)}to{transform:translateY(5px)}}
button{
width:85%;padding:17px;margin-top:24px;
border:0;border-radius:14px;
background:linear-gradient(90deg,#8c26ff,#ef45ff);
color:white;font-size:21px;font-weight:bold;
letter-spacing:3px;box-shadow:0 0 20px #b33dff;
}
button:active{transform:scale(.96)}
button:disabled{opacity:.5}
#message{min-height:35px;margin-top:18px;font-weight:bold;color:#f5d5ff}
.footer{font-size:10px;color:#a78bc9;margin-top:15px}
</style>
</head>
<body>
<div class="stars"></div>
<div class="game">
<h1>INFINITY RUSH</h1>
<div class="subtitle">ENTER THE COSMIC WORLD</div>
<br>
<div class="machine">
<div class="balance">CREDITS: <span id="credits">1000</span></div>
<div class="slots">
<div class="slot" id="s1">⭐</div>
<div class="slot" id="s2">🌙</div>
<div class="slot" id="s3">💎</div>
</div>
<button id="spin" onclick="spin()">SPIN</button>
<div id="message">WELCOME TO INFINITY RUSH</div>
</div>
<div class="footer">ZENTRIXGAMING • COSMIC CLASSIC</div>
</div>
<script>
let credits=1000;
let busy=false;
const symbols=["⭐","🌙","💎","🚀","👑","🔮"];
const sleep=ms=>new Promise(resolve=>setTimeout(resolve,ms));

async function spin(){
if(busy)return;
if(credits<10){
document.getElementById("message").textContent="NOT ENOUGH CREDITS";
return;
}
busy=true;
const btn=document.getElementById("spin");
const slots=[s1,s2,s3];
credits-=10;
update();
btn.disabled=true;
document.getElementById("message").textContent="THE COSMOS IS SPINNING...";
slots.forEach(s=>s.classList.add("spinning"));

for(let i=0;i<slots.length;i++){
await sleep(650+i*350);
slots[i].classList.remove("spinning");
slots[i].textContent=symbols[Math.floor(Math.random()*symbols.length)];
}
const a=s1.textContent,b=s2.textContent,c=s3.textContent;
if(a===b&&b===c){
credits+=100;
document.getElementById("message").textContent="✨ JACKPOT! +100 CREDITS! ✨";
}else if(a===b||b===c||a===c){
credits+=20;
document.getElementById("message").textContent="NICE! +20 CREDITS!";
}else{
document.getElementById("message").textContent="TRY AGAIN, COSMIC EXPLORER!";
}
update();
btn.disabled=false;
busy=false;
}
function update(){
document.getElementById("credits").textContent=credits;
}
</script>
</body>
</html>
