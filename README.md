<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Neon Pac-Man AI Game</title>

<style>
*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Arial,sans-serif;
}

body{
background:#050816;
color:white;
display:flex;
justify-content:center;
align-items:center;
height:100vh;
overflow:hidden;
}

.container{
text-align:center;
width:100%;
max-width:500px;
padding:15px;
}

h1{
font-size:38px;
margin-bottom:10px;
color:#00ffff;
text-shadow:0 0 15px #00ffff;
}

.controls{
margin-bottom:15px;
}

select,button{
padding:10px 15px;
border:none;
border-radius:10px;
margin:5px;
font-size:16px;
font-weight:bold;
}

button{
background:#00ffff;
color:black;
cursor:pointer;
}

canvas{
background:#0f172a;
border:3px solid #00ffff;
border-radius:15px;
box-shadow:0 0 25px #00ffff;
width:100%;
max-width:420px;
height:auto;
}

.info{
margin-top:10px;
font-size:20px;
}

.mobile-controls{
margin-top:15px;
display:grid;
grid-template-columns:repeat(3,70px);
gap:10px;
justify-content:center;
}

.mobile-controls button{
height:60px;
font-size:20px;
}

@media(max-width:600px){
.mobile-controls{
display:grid;
}
}
</style>
</head>
<body>

<div class="container">
<h1>AI Pac-Man</h1>

<div class="controls">
<select id="difficulty">
<option value="easy">Easy</option>
<option value="medium">Medium</option>
<option value="hard">Hard</option>
</select>

<button onclick="restartGame()">Restart</button>
</div>

<canvas id="gameCanvas" width="420" height="420"></canvas>

<div class="info">
Score: <span id="score">0</span>
</div>

<div class="mobile-controls">
<div></div>
<button onclick="changeDirection('up')">⬆</button>
<div></div>

<button onclick="changeDirection('left')">⬅</button>
<button onclick="changeDirection('down')">⬇</button>
<button onclick="changeDirection('right')">➡</button>
</div>
</div>

<audio id="eatSound" src="https://assets.mixkit.co/active_storage/sfx/270/270-preview.mp3"></audio>
<audio id="loseSound" src="https://assets.mixkit.co/active_storage/sfx/2220/2220-preview.mp3"></audio>

<script>
const canvas=document.getElementById('gameCanvas');
const ctx=canvas.getContext('2d');
const scoreText=document.getElementById('score');
const difficulty=document.getElementById('difficulty');

const eatSound=document.getElementById('eatSound');
const loseSound=document.getElementById('loseSound');

const gridSize=21;
const tileSize=20;

let pacman={x:1,y:1};
let ghost={x:19,y:19};
let food=[];
let score=0;
let direction='right';
let gameOver=false;

function generateFood(){
food=[];
for(let i=0;i<40;i++){
food.push({
x:Math.floor(Math.random()*gridSize),
y:Math.floor(Math.random()*gridSize)
});
}
}

generateFood();

function drawBoard(){
ctx.clearRect(0,0,canvas.width,canvas.height);

ctx.fillStyle='#0f172a';
ctx.fillRect(0,0,canvas.width,canvas.height);

food.forEach(dot=>{
ctx.beginPath();
ctx.arc(dot.x*tileSize+10,dot.y*tileSize+10,4,0,Math.PI*2);
ctx.fillStyle='#ffff00';
ctx.shadowBlur=15;
ctx.shadowColor='#ffff00';
ctx.fill();
});

ctx.beginPath();
ctx.arc(pacman.x*tileSize+10,pacman.y*tileSize+10,9,0.2*Math.PI,1.8*Math.PI);
ctx.lineTo(pacman.x*tileSize+10,pacman.y*tileSize+10);
ctx.fillStyle='#00ffff';
ctx.shadowBlur=20;
ctx.shadowColor='#00ffff';
ctx.fill();

ctx.beginPath();
ctx.arc(ghost.x*tileSize+10,ghost.y*tileSize+10,9,0,Math.PI*2);
ctx.fillStyle='#ff0066';
ctx.shadowBlur=20;
ctx.shadowColor='#ff0066';
ctx.fill();
}

function movePacman(){
if(direction==='up'&&pacman.y>0) pacman.y--;
if(direction==='down'&&pacman.y<gridSize-1) pacman.y++;
if(direction==='left'&&pacman.x>0) pacman.x--;
if(direction==='right'&&pacman.x<gridSize-1) pacman.x++;
}

function moveGhost(){
let speed=difficulty.value;

if(speed==='easy'){
if(Math.random()<0.5){
randomGhostMove();
}else{
smartGhostMove();
}
}
else if(speed==='medium'){
smartGhostMove();
}
else{
smartGhostMove();
smartGhostMove();
}
}

function randomGhostMove(){
const moves=['up','down','left','right'];
const move=moves[Math.floor(Math.random()*moves.length)];

if(move==='up'&&ghost.y>0) ghost.y--;
if(move==='down'&&ghost.y<gridSize-1) ghost.y++;
if(move==='left'&&ghost.x>0) ghost.x--;
if(move==='right'&&ghost.x<gridSize-1) ghost.x++;
}

function smartGhostMove(){
if(ghost.x<pacman.x) ghost.x++;
else if(ghost.x>pacman.x) ghost.x--;

if(ghost.y<pacman.y) ghost.y++;
else if(ghost.y>pacman.y) ghost.y--;
}

function checkFood(){
food=food.filter(dot=>{
if(dot.x===pacman.x&&dot.y===pacman.y){
score+=10;
scoreText.innerText=score;
try{eatSound.play();}catch(e){}
return false;
}
return true;
});
}

function checkCollision(){
if(pacman.x===ghost.x&&pacman.y===ghost.y){
gameOver=true;
try{loseSound.play();}catch(e){}

setTimeout(()=>{
alert('Game Over! Final Score: '+score);
},100);
}

if(food.length===0){
gameOver=true;
setTimeout(()=>{
alert('You Win! Final Score: '+score);
},100);
}
}

function gameLoop(){
if(gameOver)return;

movePacman();
moveGhost();
checkFood();
checkCollision();
drawBoard();
}

function restartGame(){
pacman={x:1,y:1};
ghost={x:19,y:19};
score=0;
scoreText.innerText=0;
direction='right';
gameOver=false;
generateFood();
}

function changeDirection(dir){
direction=dir;
}

window.addEventListener('keydown',e=>{
if(e.key==='ArrowUp') direction='up';
if(e.key==='ArrowDown') direction='down';
if(e.key==='ArrowLeft') direction='left';
if(e.key==='ArrowRight') direction='right';
});

setInterval(gameLoop,250);
</script>

</body>
</html>
