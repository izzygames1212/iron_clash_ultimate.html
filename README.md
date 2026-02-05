# iron_clash_ultimate.html
 best game i ever create it
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<title>IRON CLASH – CINEMATIC BATTLE</title>
<style>
html,body{margin:0;padding:0;background:black;color:white;font-family:Impact,Arial;height:100%;overflow:hidden}
canvas{display:block;margin:0 auto;background:#111;background-size:cover}
#ui{position:absolute;top:0;left:0;width:100%;height:100%;pointer-events:none}
.screen{position:absolute;width:100%;height:100%;display:none;align-items:center;justify-content:center;flex-direction:column}
.active{display:flex}
button{pointer-events:auto;background:#900;color:white;border:2px solid #f00;padding:14px 40px;font-size:20px;margin:10px;cursor:pointer}
button:hover{background:#c00}
.fade{animation:fade 2s infinite alternate}
.cutscene{text-align:center;animation:fadecut 3s forwards}
@keyframes fade{from{opacity:.4}to{opacity:1}}
@keyframes fadecut{from{opacity:0}to{opacity:1}}
</style>
</head>
<body>
<audio id="bgm" loop><source src="https://freesound.org/data/previews/566/566109_10540959-lq.mp3" type="audio/mpeg"></audio>
<audio id="hitSound"><source src="https://freesound.org/data/previews/256/256113_4486188-lq.mp3" type="audio/mpeg"></audio>
<canvas id="game" width="1100" height="600"></canvas>

<div id="ui">
  <div id="loading" class="screen active">
    <h1 class="fade">IRON CLASH</h1>
    <p>FATE IS FORGED IN BLOOD</p>
    <p class="fade">Loading...</p>
  </div>

  <div id="menu" class="screen">
    <h1>IRON CLASH</h1>
    <button onclick="startStory()">STORY MODE</button>
    <button onclick="startArcade()">ARCADE</button>
    <button onclick="showRoster()">FIGHTERS</button>
  </div>

  <div id="story" class="screen">
    <h2 id="chapterTitle">CHAPTER I</h2>
    <p id="chapterText" class="cutscene">The world is fractured. Fighters rise from ruin.</p>
    <button onclick="startFightStory()">BEGIN</button>
  </div>

  <div id="roster" class="screen"></div>
</div>

<script>
const canvas=document.getElementById('game');
const ctx=canvas.getContext('2d');
const bgm=document.getElementById('bgm');
const hitSound=document.getElementById('hitSound');
bgm.volume=0.3;bgm.play();

const screens={loading:document.getElementById('loading'),menu:document.getElementById('menu'),story:document.getElementById('story'),roster:document.getElementById('roster')};
function show(name){Object.values(screens).forEach(s=>s.classList.remove('active'));if(name)screens[name].classList.add('active');}
setTimeout(()=>show('menu'),3000);

const stages=[
 {bg:'https://i.imgur.com/3VJt5ZV.jpg',name:'Fire Arena'},
 {bg:'https://i.imgur.com/ah4kL6v.jpg',name:'Ice Temple'},
 {bg:'https://i.imgur.com/FZ6JzS3.jpg',name:'Shadow Ruins'}
];

const fightersData={
Blaze:{c:'#e74c3c',hp:110,atk:8,spd:6,fatality:true,desc:'Fire rushdown fighter, fast and fierce, uses combos to overwhelm.'},
Titan:{c:'#3498db',hp:160,atk:12,spd:4,fatality:true,desc:'Heavy grappler, can throw enemies and absorb hits.'},
Viper:{c:'#2ecc71',hp:95,atk:6,spd:7,desc:'Poison specialist, agile and deceptive.'},
Nova:{c:'#9b59b6',hp:100,atk:7,spd:5,desc:'Energy zoner, controls the battlefield with ranged attacks.'},
Reaper:{c:'#c0392b',hp:105,atk:9,spd:6,desc:'Lifesteal assassin, deadly and precise.'},
Atlas:{c:'#7f8c8d',hp:180,atk:11,spd:3,desc:'Tank powerhouse, can endure heavy damage.'},
Phantom:{c:'#8e44ad',hp:100,atk:7,spd:7,desc:'Teleporting trickster, unpredictable in combat.'},
Shock:{c:'#f1c40f',hp:95,atk:6,spd:8,desc:'Lightning-fast fighter, hard to hit.'},
Frost:{c:'#5dade2',hp:110,atk:7,spd:5,desc:'Ice wielder, can slow and freeze opponents.'},
Pyro:{c:'#e67e22',hp:105,atk:8,spd:5,desc:'Burn DOT specialist, ignites the battlefield.'},
Monk:{c:'#f5cba7',hp:120,atk:7,spd:5,desc:'Counter-based fighter, defensive and precise.'},
Rogue:{c:'#34495e',hp:100,atk:9,spd:7,desc:'Stealthy burst damage, excels in sneak attacks.'},
Cyclone:{c:'#48c9b0',hp:105,atk:7,spd:6,desc:'Air control specialist, dominates aerial combat.'},
Grim:{c:'#2c3e50',hp:115,atk:9,spd:4,desc:'Debuff expert, curses enemies with dark powers.'},
Rift:{c:'#af7ac5',hp:100,atk:7,spd:6,desc:'Time manipulator, slows opponents and creates openings.'},
Sentinel:{c:'#1abc9c',hp:170,atk:8,spd:3,desc:'Defensive monster, shields allies and absorbs damage.'},
Void:{c:'#000',hp:85,atk:12,spd:7,desc:'Glass cannon, high damage but fragile.'},
Obsidian:{c:'#111',hp:280,atk:15,spd:3,boss:true,fatality:true,desc:'Final boss, unstoppable force of darkness.'}
};

class Fighter{
 constructor(name,x){const d=fightersData[name];this.name=name;this.x=x;this.y=450;this.w=60;this.h=120;this.hp=d.hp;this.max=d.hp;this.atk=d.atk;this.c=d.c;this.desc=d.desc;this.specialCD=0;this.ultCD=0;this.comboTimer=0;this.comboCount=0;this.fatality=d.fatality||false;this.glow=0;}
 draw(){ctx.fillStyle=this.c;ctx.fillRect(this.x,this.y,this.w,this.h);
 if(this.glow>0){ctx.strokeStyle='gold';ctx.lineWidth=3;ctx.strokeRect(this.x-3,this.y-3,this.w+6,this.h+6);this.glow--;}
 ctx.fillStyle='white';ctx.font='14px Impact';ctx.fillText(this.name,this.x,this.y-8);
 if(this.comboCount>1){ctx.fillStyle='orange';ctx.fillText(this.comboCount+' HIT COMBO',this.x,this.y-25);} }
 hit(enemy){enemy.hp-=this.atk;this.comboCount++;this.comboTimer=30;this.glow=10;hitSound.play();}
 specialMove(enemy){if(this.specialCD<=0){enemy.hp-=this.atk*2;this.specialCD=180;this.glow=30;screenShake();}}
 ultimateMove(enemy){if(this.ultCD<=0){enemy.hp-=this.atk*5;this.ultCD=600;this.glow=60;cinematicZoom();}}
 fatalityMove(enemy){if(this.fatality && enemy.hp<=0){finishHim(this.name);}}
 update(enemy){if(this.specialCD>0)this.specialCD--; if(this.ultCD>0)this.ultCD--;
 if(this.comboTimer>0)this.comboTimer--; else this.comboCount=0;}
}
 draw(){ctx.fillStyle=this.c;ctx.fillRect(this.x,this.y,this.w,this.h);
 if(this.glow>0){ctx.strokeStyle='yellow';ctx.lineWidth=3;ctx.strokeRect(this.x-2,this.y-2,this.w+4,this.h+4);this.glow--;}
 ctx.fillStyle='white';ctx.font='12px Arial';ctx.fillText(this.name,this.x,this.y-5);}
 specialMove(e){if(this.specialCD<=0){e.hp-=this.atk*2;this.specialCD=180;this.glow=30;hitSound.play();}}
 ultimateMove(e){if(this.ultCD<=0){e.hp-=this.atk*5;this.ultCD=600;this.glow=60;hitSound.play();}}
 fatalityMove(e){if(this.fatality && e.hp<=0){ctx.fillStyle='red';ctx.fillRect(e.x,e.y,e.w,e.h);alert(this.name+' executes FATALITY!');}}
 update(e){if(this.specialCD>0)this.specialCD--; if(this.ultCD>0)this.ultCD--;}
}

let p1,p2,gameOn=false,storyIndex=0,stageIndex=0;
const storyChapters=[
 {title:'CHAPTER I',text:'The world is fractured. Fighters rise from ruin.',fight:['Blaze','Titan']},
 {title:'CHAPTER II',text:'Darkness spreads. Shadows challenge heroes.',fight:['Viper','Reaper']},
 {title:'CHAPTER III',text:'Chaos reigns. Only one can survive.',fight:['Nova','Obsidian']}
];

function startFight(a,b){show(null);gameOn=true;stageIndex=Math.floor(Math.random()*stages.length);canvas.style.backgroundImage='url('+stages[stageIndex].bg+')';p1=new Fighter(a,200);p2=new Fighter(b,800);}
function startFightStory(){const c=storyChapters[storyIndex];document.getElementById('chapterTitle').textContent=c.title;document.getElementById('chapterText').textContent=c.text;startFight(c.fight[0],c.fight[1]);}
function startStory(){show('story');}
function startArcade(){startFight('Blaze','Reaper');}
function showRoster(){show('roster');screens.roster.innerHTML='<h2>FIGHTERS</h2>';Object.keys(fightersData).forEach(n=>{let btn=document.createElement('button');btn.textContent=n+' – '+fightersData[n].desc;btn.onclick=()=>startFight(n,'Obsidian');screens.roster.appendChild(btn);});}

function loop(){ctx.clearRect(0,0,canvas.width,canvas.height);
 ctx.fillStyle='rgba(255,255,255,0.03)';ctx.fillRect(0,0,canvas.width,canvas.height); // cinematic overlay
 if(gameOn){p1.update(p2);p2.update(p1);p1.draw();p2.draw();
 if(p1.hp<=0)p2.fatalityMove(p1); else if(p2.hp<=0)p1.fatalityMove(p2);
}
 // optimized game loop with delta time + polish effects
let last=0,shake=0,zoom=1,finishState=false;
function screenShake(){shake=20}
function cinematicZoom(){zoom=1.2;setTimeout(()=>zoom=1,300)}
function finishHim(name){if(!finishState){finishState=true;setTimeout(()=>{alert('FINISH HIM!');},50)}}
function loop(ts){const dt=ts-last;last=ts;ctx.setTransform(zoom,0,0,zoom,0,0);
 ctx.clearRect(0,0,canvas.width,canvas.height);
 if(shake>0){ctx.translate(Math.random()*8-4,Math.random()*8-4);shake--;}
 ctx.fillStyle='rgba(0,0,0,0.3)';ctx.fillRect(0,0,canvas.width,canvas.height);
 if(gameOn){p1.update(p2,dt);p2.update(p1,dt);p1.draw();p2.draw();
 // health bars
 ctx.fillStyle='darkred';ctx.fillRect(50,40,300,18);
 ctx.fillStyle='red';ctx.fillRect(50,40,300*(p1.hp/p1.max),18);
 ctx.fillStyle='darkred';ctx.fillRect(750,40,300,18);
 ctx.fillStyle='red';ctx.fillRect(750,40,300*(p2.hp/p2.max),18);
 if(p1.hp<=0){p2.fatalityMove(p1)} else if(p2.hp<=0){p1.fatalityMove(p2)}
 }
 requestAnimationFrame(loop);}
requestAnimationFrame(loop);}
requestAnimationFrame(loop);}
loop();
</script>
</body>
</html>
