<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>2D Araba Yarışı</title>
<style>
* { box-sizing: border-box; }
body {
  margin: 0;
  background: #151515;
  color: white;
  font-family: Arial;
  text-align: center;
  overflow: hidden;
}
h2 { margin: 8px; }
#game {
  display: block;
  margin: auto;
  background: #333;
  width: min(100vw, 420px);
  height: min(72vh, 620px);
  border: 3px solid white;
}
.info {
  display: flex;
  justify-content: space-around;
  margin: 8px;
  font-size: 18px;
}
button {
  background: #ffb000;
  border: none;
  border-radius: 12px;
  padding: 14px 25px;
  margin: 8px;
  font-size: 20px;
  font-weight: bold;
}
.controls {
  display: flex;
  justify-content: center;
  gap: 45px;
}
</style>
</head>
<body>

<h2>🏎️ TURBO ARABA</h2>

<div class="info">
  <span>Puan: <b id="score">0</b></span>
  <span>Rekor: <b id="best">0</b></span>
</div>

<canvas id="game" width="400" height="600"></canvas>

<button onclick="startGame()">BAŞLAT</button>

<div class="controls">
  <button id="left">⬅️</button>
  <button id="right">➡️</button>
</div>

<script>
const canvas = document.getElementById("game");
const ctx = canvas.getContext("2d");

let player = { x: 175, y: 490, w: 48, h: 85 };
let enemies = [];
let score = 0;
let speed = 4;
let roadLine = 0;
let playing = false;
let frame = 0;
let left = false;
let right = false;

let best = Number(localStorage.getItem("best") || 0);
document.getElementById("best").textContent = best;

function drawCar(x, y, color) {
  ctx.fillStyle = color;
  ctx.fillRect(x + 5, y + 12, 38, 65);

  ctx.fillStyle = "#111";
  ctx.fillRect(x, y + 20, 7, 20);
  ctx.fillRect(x + 41, y + 20, 7, 20);
  ctx.fillRect(x, y + 55, 7, 20);
  ctx.fillRect(x + 41, y + 55, 7, 20);

  ctx.fillStyle = "#8eeaff";
  ctx.fillRect(x + 10, y + 18, 28, 16);

  ctx.fillStyle = "#222";
  ctx.fillRect(x + 10, y + 47, 28, 17);

  ctx.fillStyle = "#fff";
  ctx.fillRect(x + 9, y + 76, 9, 5);
  ctx.fillRect(x + 30, y + 76, 9, 5);
}

function drawRoad() {
  ctx.fillStyle = "#287a36";
  ctx.fillRect(0, 0, 400, 600);

  ctx.fillStyle = "#444";
  ctx.fillRect(45, 0, 310, 600);

  ctx.fillStyle = "white";
  ctx.fillRect(45, 0, 5, 600);
  ctx.fillRect(350, 0, 5, 600);

  roadLine += speed;
  if (roadLine > 60) roadLine = 0;

  for (let y = -60; y < 600; y += 60) {
    ctx.fillRect(145, y + roadLine, 5, 30);
    ctx.fillRect(250, y + roadLine, 5, 30);
  }
}

function spawnEnemy() {
  let lanes = [75, 175, 275];
  let x = lanes[Math.floor(Math.random() * 3)];

  enemies.push({
    x: x,
    y: -100,
    color: ["red", "blue", "yellow", "purple"][
      Math.floor(Math.random() * 4)
    ]
  });
}

function collision(a, b) {
  return (
    a.x + 8 < b.x + 40 &&
    a.x + a.w - 8 > b.x + 8 &&
    a.y + 10 < b.y + 75 &&
    a.y + a.h - 10 > b.y + 10
  );
}

function update() {
  if (!playing) return;

  frame++;

  if (left && player.x > 52) player.x -= 6;
  if (right && player.x < 300) player.x += 6;

  if (frame % 75 === 0) spawnEnemy();

  enemies.forEach(e => {
    e.y += speed;

    if (collision(player, {
      x: e.x, y: e.y, w: 48, h: 85
    })) {
      endGame();
    }

    if (e.y > 610) {
      score += 10;
      enemies.splice(enemies.indexOf(e), 1);
    }
  });

  speed = Math.min(4 + score / 200, 12);

  document.getElementById("score").textContent = score;
}

function draw() {
  drawRoad();

  enemies.forEach(e => drawCar(e.x, e.y, e.color));
  drawCar(player.x, player.y, "#00bfff");

  if (!playing) {
    ctx.fillStyle = "rgba(0,0,0,0.65)";
    ctx.fillRect(45, 220, 310, 140);

    ctx.fillStyle = "white";
    ctx.font = "bold 27px Arial";
    ctx.textAlign = "center";
    ctx.fillText("TURBO ARABA", 200, 270);
    ctx.font = "18px Arial";
    ctx.fillText("Başlamak için butona bas!", 200, 315);
  }
}

function loop() {
  update();
  draw();
  requestAnimationFrame(loop);
}

function startGame() {
  player.x = 175;
  enemies = [];
  score = 0;
  speed = 4;
  frame = 0;
  playing = true;
}

function endGame() {
  playing = false;

  if (score > best) {
    best = score;
    localStorage.setItem("best", best);
    document.getElementById("best").textContent = best;
  }

  alert("OYUN BİTTİ! Puanın: " + score);
}

function control(btn, direction) {
  btn.addEventListener("pointerdown", e => {
    e.preventDefault();
    if (direction === "left") left = true;
    else right = true;
  });

  ["pointerup", "pointerleave", "pointercancel"].forEach(event => {
    btn.addEventListener(event, () => {
      if (direction === "left") left = false;
      else right = false;
    });
  });
}

control(document.getElementById("left"), "left");
control(document.getElementById("right"), "right");

document.addEventListener("keydown", e => {
  if (e.key === "ArrowLeft" || e.key === "a") left = true;
  if (e.key === "ArrowRight" || e.key === "d") right = true;
});

document.addEventListener("keyup", e => {
  if (e.key === "ArrowLeft" || e.key === "a") left = false;
  if (e.key === "ArrowRight" || e.key === "d") right = false;
});

loop();
</script>

</body>
</html>
