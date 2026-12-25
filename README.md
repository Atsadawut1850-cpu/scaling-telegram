<!DOCTYPE html>
<html lang="th">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no">
<title>AR Snooker 3D</title>
<style>
*{box-sizing:border-box;user-select:none;-webkit-user-select:none;font-family:sans-serif}
body,html{margin:0;padding:0;width:100%;height:100dvh;overflow:hidden;background:#0c1a12;color:#fff}
#camera-bg{position:fixed;inset:0;width:100%;height:100%;object-fit:cover;z-index:0;display:none}
#game-canvas{position:fixed;inset:0;width:100%;height:100%;z-index:1}
.ui{position:fixed;inset:0;z-index:10;pointer-events:none;display:flex;flex-direction:column;justify-content:space-between;padding:max(env(safe-area-inset-top),12px) 12px max(env(safe-area-inset-bottom),14px) 12px}
.on{pointer-events:auto}
.top{display:flex;justify-content:space-between;align-items:flex-start;gap:6px;margin-top:4px}
.badge{background:rgba(20,25,22,.85);border:1px solid rgba(255,255,255,.15);border-radius:20px;padding:4px 12px;font-size:12px;color:#f5c542;display:inline-flex;align-items:center;gap:6px;margin-bottom:6px}
.dot{width:8px;height:8px;border-radius:50%;background:#f5c542}
.board{background:rgba(18,22,20,.88);border:1px solid rgba(255,255,255,.15);border-radius:16px;padding:8px 14px;display:flex;gap:16px;align-items:center}
.col{display:flex;flex-direction:column;align-items:center}
.lbl{font-size:11px;color:#a8b5ad}
.val{font-size:20px;font-weight:700}
.tbox{display:flex;align-items:center;gap:6px;margin-top:2px}
.tdot{width:14px;height:14px;border-radius:50%;background:#d92626}
.rbtns{display:flex;gap:6px}
.pbtn{background:rgba(18,22,20,.88);border:1px solid rgba(255,255,255,.2);color:#fff;border-radius:14px;padding:8px 12px;font-size:13px;font-weight:600;cursor:pointer}
.pbtn.active{background:#227a4b;border-color:#4ade80}
.sctrl{position:absolute;right:12px;top:115px;display:flex;flex-direction:column;gap:10px}
.lctrl{position:absolute;left:12px;top:115px}
.sbtn{width:64px;height:64px;border-radius:16px;background:rgba(18,22,20,.88);border:1px solid rgba(255,255,255,.18);color:#fff;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:4px;font-size:11px;cursor:pointer}
.sbtn.active{border-color:#f5c542;color:#f5c542;background:rgba(45,40,20,.9)}
.bot{display:flex;flex-direction:column;gap:8px;width:100%;max-width:480px;margin:0 auto}
.tune{background:rgba(18,22,20,.88);border:1px solid rgba(255,255,255,.15);border-radius:16px;padding:6px 12px;display:flex;align-items:center;justify-content:space-between}
.abtn{background:none;border:none;color:#f5c542;font-size:18px;font-weight:700;padding:4px 12px;cursor:pointer}
.ticks{flex:1;display:flex;justify-content:space-between;align-items:center;padding:0 10px;color:#7a857e;font-size:10px;letter-spacing:3px}
.act{display:flex;gap:8px;height:64px}
.spin{width:64px;background:rgba(18,22,20,.9);border:1px solid rgba(255,255,255,.18);border-radius:16px;display:flex;flex-direction:column;align-items:center;justify-content:center;cursor:pointer}
.cball{width:38px;height:38px;border-radius:50%;background:#fff;position:relative}
.sdot{width:8px;height:8px;border-radius:50%;background:#e11d48;position:absolute;top:50%;left:50%;transform:translate(-50%,-50%)}
.pwr{flex:1;background:rgba(18,22,20,.9);border:1px solid rgba(255,255,255,.18);border-radius:16px;padding:6px 12px;display:flex;flex-direction:column;justify-content:center}
.phdr{display:flex;justify-content:space-between;font-size:12px;margin-bottom:4px}
input[type=range]{-webkit-appearance:none;width:100%;background:transparent}
input[type=range]::-webkit-slider-runnable-track{width:100%;height:8px;background:linear-gradient(90deg,#22c55e,#eab308,#ef4444);border-radius:4px}
input[type=range]::-webkit-slider-thumb{height:22px;width:22px;border-radius:50%;background:#fff;-webkit-appearance:none;margin-top:-7px}
.shoot{width:96px;background:linear-gradient(135deg,#f59e0b,#d97706);border:none;border-radius:16px;color:#111;font-size:17px;font-weight:800;cursor:pointer}
.modal{position:fixed;inset:0;background:rgba(0,0,0,.8);z-index:50;display:none;align-items:center;justify-content:center;padding:20px}
.mcard{background:#18201c;border:1px solid rgba(255,255,255,.2);border-radius:20px;padding:20px;width:100%;max-width:340px}
.pbtns{display:flex;gap:8px;margin:8px 0 14px}
.popt{flex:1;padding:8px;background:#26302b;border:1px solid #3f4f47;color:#fff;border-radius:10px;text-align:center;cursor:pointer;font-weight:700}
.popt.selected{background:#227a4b;border-color:#4ade80}
.cbtn{width:100%;padding:10px;background:#f5c542;color:#111;border:none;border-radius:12px;font-weight:700;font-size:15px;margin-top:8px;cursor:pointer}
</style>
<script src="https://cloudflare.com"></script>
</head>
<body>
<video id="camera-bg" autoplay playsinline muted></video>
<canvas id="game-canvas"></canvas>
<div class="ui">
  <div>
    <div class="badge on"><span class="dot"></span><span id="pturn">ถึงคิวผู้เล่น 1</span></div>
    <div class="top">
      <div class="board on">
        <div class="col"><span class="lbl" id="plbl">ของฉัน</span><span class="val" id="sval">0</span></div>
        <div class="col"><span class="lbl">เบรก</span><span class="val" id="bval">0</span></div>
        <div class="col"><span class="lbl">ลูกเป้าหมาย</span><div class="tbox"><span class="tdot" id="tdot"></span><span style="font-size:14px;font-weight:700" id="tname">แดง</span></div></div>
      </div>
      <div class="rbtns on">
        <button class="pbtn" id="bar" onclick="toggleAR()">📷 AR</button>
        <button class="pbtn" onclick="openSet()">☰</button>
      </div>
    </div>
  </div>
  <div class="lctrl on"><button class="sbtn" id="btop" onclick="toggleTop()"><span>⬜</span><span>มุมสูง</span></button></div>
  <div class="sctrl on">
    <button class="sbtn active" id="baim" onclick="toggleAim()"><span>⊕</span><span>เส้นเล็ง</span></button>
    <button class="sbtn" id="block" onclick="toggleLock()"><span>🔒</span><span id="ltxt">ล็อกแนว</span></button>
  </div>
  <div class="bot on">
    <div class="tune">
      <button class="abtn" onclick="adj(-0.015)">&lt;</button>
      <div class="ticks"><span>||||</span><span style="color:#ddd">ปรับมุม</span><span style="color:#f5c542">|</span><span>||||</span></div>
      <button class="abtn" onclick="adj(0.015)">&gt;</button>
    </div>
    <div class="act">
      <div class="spin" onclick="setSpin(event)"><div class="cball"><div class="sdot" id="sdot"></div></div><span style="font-size:9px;color:#a8b5ad;margin-top:2px">จุดแทง</span></div>
      <div class="pwr">
        <div class="phdr"><span style="color:#a8b5ad">แรงแทง</span><span id="ptxt" style="font-weight:700">68%</span></div>
        <input type="range" min="10" max="100" value="68" oninput="updPwr(this.value)">
      </div>
      <button class="shoot" onclick="shoot()">🎱 แทง</button>
    </div>
  </div>
</div>
<div class="modal" id="smodal">
  <div class="mcard">
    <div style="font-size:18px;font-weight:700;color:#f5c542;margin-bottom:12px">ตั้งค่าเกมสนุกเกอร์ AR</div>
    <label style="font-size:13px;color:#ccc">จำนวนผู้เล่น</label>
    <div class="pbtns">
      <div class="popt selected" onclick="setP(1,this)">1 คน</div>
      <div class="popt" onclick="setP(2,this)">2 คน</div>
      <div class="popt" onclick="setP(3,this)">3 คน</div>
      <div class="popt" onclick="setP(4,this)">4 คน</div>
    </div>
    <button class="pbtn" style="width:100%;margin-bottom:8px;background:#2b4c7e" onclick="recenter()">🎯 ตั้งศูนย์กลางมุมกล้องใหม่</button>
    <button class="pbtn" style="width:100%;margin-bottom:8px;background:#7f1d1d" onclick="resetAll()">🔄 ตั้งลูกใหม่ทั้งหมด</button>
    <button class="cbtn" onclick="closeSet()">กลับเข้าสู่เกม</button>
  </div>
</div>
<script>
let totP=1,curP=0,scores=new Array(4).fill(0),curB=0,tRed=true;
let ang=0,locked=false,showAim=true,topV=false,arM=false,pwr=68,sx=0,sy=0,moving=false,gyroOn=false,lastA=null;
const canvas=document.getElementById('game-canvas'),renderer=new THREE.WebGLRenderer({canvas,antialias:true,alpha:true});
renderer.setSize(window.innerWidth,window.innerHeight);renderer.setPixelRatio(Math.min(window.devicePixelRatio,2));
const scene=new THREE.Scene(),camera=new THREE.PerspectiveCamera(48,window.innerWidth/window.innerHeight,0.1,100);
scene.add(new THREE.AmbientLight(0xffffff,0.75));const dl=new THREE.DirectionalLight(0xfff8e7,0.85);dl.position.set(2,8,4);scene.add(dl);
const TW=3.6,TL=7.2,BR=0.085;
const cloth=new THREE.Mesh(new THREE.BoxGeometry(TW,0.1,TL),new THREE.MeshStandardMaterial({color:0x166534,roughness:0.8}));cloth.position.y=-0.05;scene.add(cloth);
const rMat=new THREE.MeshStandardMaterial({color:0x5c2c16,roughness:0.4});
const addR=(w,d,x,z)=>{const m=new THREE.Mesh(new THREE.BoxGeometry(w,0.16,d),rMat);m.position.set(x,0.06,z);scene.add(m)};
addR(TW+0.44,0.22,0,-TL/2-0.11);addR(TW+0.44,0.22,0,TL/2+0.11);addR(0.22,TL,-TW/2-0.11,0);addR(0.22,TL,TW/2+0.11,0);
const pockets=[{x:-TW/2,z:-TL/2},{x:TW/2,z:-TL/2},{x:-TW/2,z:0},{x:TW/2,z:0},{x:-TW/2,z:TL/2},{x:TW/2,z:TL/2}];
pockets.forEach(p=>{const m=new THREE.Mesh(new THREE.CylinderGeometry(0.16,0.16,0.02,16),new THREE.MeshBasicMaterial({color:0x050505}));m.position.set(p.x,0.005,p.z);scene.add(m)});
let balls=new Array(),cue;const bGeo=new THREE.SphereGeometry(BR,20,20);
function mkB(x,z,c,pts,nm,ic=false){const m=new THREE.Mesh(bGeo,new THREE.MeshStandardMaterial({color:c,roughness:0.15}));m.position.set(x,BR,z);scene.add(m);const o={m,x,z,vx:0,vz:0,pts,nm,c,ic,act:true,ix:x,iz:z};balls.push(o);return o}
function initB(){
  balls.forEach(b=>scene.remove(b.m));balls.length=0;
  cue=mkB(0,2.0,0xf8fafc,0,'ขาว',true);
  mkB(0,1.8,0x15803d,3,'เขียว');mkB(0.58,1.8,0x78350f,4,'น้ำตาล');mkB(-0.58,1.8,0xeab308,2,'เหลือง');
  mkB(0,0,0x1d4ed8,5,'น้ำเงิน');mkB(0,-1.6,0xf472b6,6,'ชมพู');mkB(0,-2.9,0x111827,7,'ดำ');
