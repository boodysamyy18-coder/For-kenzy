
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>For Kenzy ♡</title>

<style>
* {box-sizing:border-box;margin:0;padding:0}

body {
  background:radial-gradient(ellipse at center,#442034,#160c19 65%,#08060c);
  min-height:100vh;
  overflow:hidden;
  display:flex;
  align-items:center;
  justify-content:center;
  font-family:Georgia,serif;
  color:white;
}

.scene {
  width:100%;
  max-width:500px;
  height:750px;
  position:relative;
  display:flex;
  align-items:center;
  flex-direction:column;
}

h1 {
  margin-top:35px;
  color:#ffc4df;
  font-size:29px;
  font-weight:normal;
  letter-spacing:3px;
  text-shadow:0 0 20px #ff70b4;
}

.subtitle {
  margin-top:8px;
  color:#e9b4cd;
  font-size:13px;
  letter-spacing:3px;
}

.heart {
  position:absolute;
  top:135px;
  width:100px;
  height:100px;
  transform:rotate(-45deg);
  background:linear-gradient(135deg,#ffb1d4,#f32681,#a90050);
  box-shadow:0 0 30px #ff5caa,0 0 75px #f32681;
  animation:float 3s ease-in-out infinite;
  z-index:5;
}

.heart:before,.heart:after {
  content:"";
  position:absolute;
  width:100px;
  height:100px;
  background:linear-gradient(135deg,#ffb1d4,#f32681,#a90050);
  border-radius:50%;
}

.heart:before {top:-50px;left:0}
.heart:after {top:0;left:50px}

.heart span {
  position:absolute;
  z-index:8;
  transform:rotate(45deg);
  top:32px;
  left:28px;
  font-size:25px;
  color:#fff0f7;
}

@keyframes float {
  0%,100% {margin-top:0}
  50% {margin-top:-18px}
}

.bouquet {
  position:absolute;
  top:340px;
  width:310px;
  height:290px;
}

.flower {
  position:absolute;
  width:90px;
  height:90px;
  z-index:4;
  animation:sway 4s ease-in-out infinite alternate;
}

.flower:nth-child(2n) {animation-delay:-2s}

@keyframes sway {
  from {transform:rotate(-5deg)}
  to {transform:rotate(6deg)}
}

.petal {
  position:absolute;
  left:29px;
  top:0;
  width:32px;
  height:49px;
  border-radius:50% 50% 45% 45%;
  background:linear-gradient(135deg,#fff0f7,#ff8fbe,#dc3b83);
  transform-origin:16px 45px;
  box-shadow:inset -4px -4px 9px #c52c7044;
}

.flower .center {
  position:absolute;
  top:34px;
  left:34px;
  width:22px;
  height:22px;
  border-radius:50%;
  background:radial-gradient(#fff5a0,#e8a52b);
  box-shadow:0 0 12px #ffd879;
}

.stem {
  position:absolute;
  width:5px;
  height:160px;
  background:linear-gradient(90deg,#164d30,#65a75a);
  top:55px;
  left:43px;
  transform:rotate(8deg);
  z-index:1;
}

.leaf {
  position:absolute;
  width:35px;
  height:18px;
  border-radius:100% 0 100% 0;
  background:linear-gradient(135deg,#86bd70,#236b3d);
}

.wrap {
  position:absolute;
  bottom:0;
  left:27px;
  width:255px;
  height:175px;
  background:linear-gradient(120deg,#f9c0dc,#f5a5ca,#d975a6);
  clip-path:polygon(0 0,100% 0,82% 100%,18% 100%);
  z-index:6;
  filter:drop-shadow(0 5px 10px #000);
}

.wrap:after {
  content:"";
  position:absolute;
  inset:10px;
  border:1px solid #ffe1ef;
  opacity:.6;
}

.ribbon {
  position:absolute;
  bottom:75px;
  left:130px;
  width:55px;
  height:35px;
  border:7px solid #ffecf5;
  border-radius:50%;
  z-index:8;
}

.ribbon:after {
  content:"";
  position:absolute;
  left:13px;
  top:10px;
  width:9px;
  height:35px;
  background:#ffe7f2;
  transform:rotate(90deg);
}

.message {
  position:absolute;
  top:645px;
  width:88%;
  text-align:center;
  color:#ffe1ef;
  font-size:17px;
  line-height:1.8;
  text-shadow:0 0 12px #ff76b9;
}

.message strong {
  color:#ffacd2;
  font-size:23px;
  font-weight:normal;
}

.sparkle {
  position:absolute;
  color:#ffd3e8;
  text-shadow:0 0 12px #ff5eac;
  animation:twinkle 2s infinite alternate;
}

@keyframes twinkle {
  from {opacity:.2;transform:scale(.6)}
  to {opacity:1;transform:scale(1.3)}
}

</style>
</head>

<body>

<div class="scene">

<h1>For Kenzy ♡</h1>
<div class="subtitle">A LITTLE GIFT FROM MY HEART</div>

<div class="heart"><span>♡</span></div>

<div class="bouquet" id="bouquet">

  <div class="stem"></div>

  <div class="flower" style="left:105px;top:0px">
    <div class="center"></div>
  </div>

  <div class="flower" style="left:35px;top:60px">
    <div class="center"></div>
  </div>

  <div class="flower" style="left:190px;top:55px">
    <div class="center"></div>
  </div>

  <div class="flower" style="left:80px;top:115px">
    <div class="center"></div>
  </div>

  <div class="flower" style="left:155px;top:115px">
    <div class="center"></div>
  </div>

  <div class="wrap"></div>
  <div class="ribbon"></div>

</div>

<div class="message">
  <strong>I love you, Kenzy ♡</strong><br>
  You make my world a little brighter every day.
  I hope this little bouquet reminds you how special
  you are to me. No matter what happens, you will
  always have a special place in my heart.
  You deserve all the love and happiness in the world.
  <br>♡ Forever with love ♡
</div>

</div>

<script>
const scene=document.querySelector(".scene");

document.querySelectorAll(".flower").forEach(flower=>{
  for(let i=0;i<10;i++){
    let p=document.createElement("div");
    p.className="petal";
    p.style.transform=`rotate(${i*36}deg)`;
    flower.appendChild(p);
  }
});

for(let i=0;i<35;i++){
  let s=document.createElement("div");
  s.className="sparkle";
  s.innerHTML="✧";
  s.style.left=Math.random()*95+"%";
  s.style.top=Math.random()*95+"%";
  s.style.animationDelay=Math.random()*3+"s";
  s.style.fontSize=(10+Math.random()*15)+"px";
  scene.appendChild(s);
}
</script>

</body>
</html>
