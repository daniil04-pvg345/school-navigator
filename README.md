<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1.0">
<title>Школьный навигатор</title>

<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
<script src="https://cdn.jsdelivr.net/npm/tesseract.js@5/dist/tesseract.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/qrcodejs@1.0.0/qrcode.min.js"></script>

<style>
:root{
 --bg:#f4f7fb;
 --card:#fff;
 --text:#172033;
 --muted:#697386;
 --primary:#2563eb;
 --primary2:#1d4ed8;
 --border:#dce3ee;
 --danger:#dc2626;
 --success:#16a34a;
 --shadow:0 10px 30px rgba(20,35,60,.09);
}
*{box-sizing:border-box}
body{
 margin:0;
 font-family:Arial,Helvetica,sans-serif;
 background:var(--bg);
 color:var(--text);
}
button,input,select,textarea{font:inherit}
button{
 border:0;
 border-radius:10px;
 padding:10px 14px;
 cursor:pointer;
 background:var(--primary);
 color:white;
 font-weight:600;
}
button:hover{background:var(--primary2)}
button.secondary{background:#e8edf5;color:#182235}
button.danger{background:var(--danger)}
button.success{background:var(--success)}
button.small{padding:7px 10px;font-size:13px}
input,select,textarea{
 width:100%;
 padding:11px 12px;
 border:1px solid var(--border);
 border-radius:10px;
 background:white;
 color:var(--text);
}
textarea{min-height:90px;resize:vertical}
label{
 display:block;
 font-weight:600;
 margin-bottom:6px;
}
.field{margin-bottom:14px}
.container{
 max-width:1200px;
 margin:auto;
 padding:18px;
}
header{
 background:var(--card);
 box-shadow:var(--shadow);
 position:sticky;
 top:0;
 z-index:20;
}
.header-inner{
 max-width:1200px;
 margin:auto;
 padding:12px 18px;
 display:flex;
 align-items:center;
 justify-content:space-between;
 gap:15px;
}
.logo{
 display:flex;
 align-items:center;
 gap:12px;
}
.logo-icon{
 width:45px;
 height:45px;
 border-radius:12px;
 background:var(--primary);
 color:white;
 display:flex;
 align-items:center;
 justify-content:center;
 font-size:24px;
}
.logo h1{margin:0;font-size:20px}
.logo small{color:var(--muted)}
.hero{
 margin-top:20px;
 min-height:240px;
 border-radius:22px;
 overflow:hidden;
 background:linear-gradient(135deg,var(--primary),#7c3aed);
 color:white;
 display:flex;
 align-items:center;
 position:relative;
}
.hero.has-photo{
 background-size:cover;
 background-position:center;
}
.hero-overlay{
 position:absolute;
 inset:0;
 background:linear-gradient(90deg,rgba(0,0,0,.7),rgba(0,0,0,.18));
}
.hero-content{
 position:relative;
 z-index:2;
 padding:35px;
 max-width:700px;
}
.hero h2{font-size:38px;margin:0 0 12px}
.hero p{font-size:18px;line-height:1.5;margin:0}
.card{
 background:var(--card);
 border:1px solid var(--border);
 border-radius:16px;
 padding:20px;
 box-shadow:var(--shadow);
 margin-top:18px;
}
.grid{
 display:grid;
 grid-template-columns:repeat(auto-fit,minmax(230px,1fr));
 gap:15px;
}
.actions{
 display:flex;
 flex-wrap:wrap;
 gap:8px;
 margin-top:12px;
}
.status{
 padding:10px 13px;
 border-radius:10px;
 background:#eef2f7;
 margin-top:12px;
}
.status.ok{background:#dcfce7;color:#166534}
.status.err{background:#fee2e2;color:#991b1b}
.tabs{
 display:flex;
 flex-wrap:wrap;
 gap:7px;
 margin:18px 0;
}
.tabs button{background:#e8edf5;color:#1e293b}
.tabs button.active{background:var(--primary);color:white}
.admin{display:none}
.admin.show{display:block}
.hidden{display:none!important}
.item{
 border:1px solid var(--border);
 border-radius:12px;
 padding:14px;
 margin-bottom:10px;
 background:#fff;
}
.item-title{
 font-size:17px;
 font-weight:700;
 margin-bottom:7px;
}
.muted{color:var(--muted)}
.plan-wrap{
 position:relative;
 display:inline-block;
 max-width:100%;
 overflow:hidden;
 border:1px solid var(--border);
 border-radius:12px;
 background:#eef2f7;
}
.plan-wrap img{
 display:block;
 max-width:100%;
 height:auto;
}
.plan-svg{
 position:absolute;
 inset:0;
 width:100%;
 height:100%;
 pointer-events:none;
}
.plan-marker{
 position:absolute;
 transform:translate(-50%,-50%);
 width:30px;
 height:30px;
 border-radius:50%;
 background:var(--primary);
 color:#fff;
 display:flex;
 justify-content:center;
 align-items:center;
 font-size:11px;
 font-weight:bold;
 border:3px solid white;
 box-shadow:0 2px 8px #0005;
 cursor:pointer;
 z-index:5;
}
.node-marker{
 position:absolute;
 transform:translate(-50%,-50%);
 width:16px;
 height:16px;
 border-radius:50%;
 background:#f59e0b;
 border:3px solid white;
 box-shadow:0 2px 7px #0005;
 z-index:6;
}
.plan-editor{
 margin-top:15px;
}
.room-list{
 max-height:350px;
 overflow:auto;
}
.qr-box{
 display:flex;
 justify-content:center;
 align-items:center;
 padding:20px;
 background:#fff;
 border-radius:12px;
}
table{
 width:100%;
 border-collapse:collapse;
}
td,th{
 border-bottom:1px solid var(--border);
 padding:9px;
 text-align:left;
}
footer{
 text-align:center;
 padding:30px;
 color:var(--muted);
}
.toast{
 position:fixed;
 bottom:20px;
 left:50%;
 transform:translateX(-50%);
 background:#172033;
 color:white;
 padding:12px 18px;
 border-radius:12px;
 z-index:100;
 box-shadow:var(--shadow);
}
.style-picker{
 display:grid;
 grid-template-columns:repeat(5,1fr);
 gap:8px;
}
.style-btn{
 min-height:65px;
 border:3px solid transparent;
}
.style-btn.selected{border-color:#111827}
.style-1{background:#2563eb}
.style-2{background:#16a34a}
.style-3{background:#7c3aed}
.style-4{background:#ea580c}
.style-5{background:#0891b2}
.style-6{background:#db2777}
.style-7{background:#475569}
.style-8{background:#ca8a04}
.style-9{background:#059669}
.style-10{background:#dc2626}

@media(max-width:700px){
 .container{padding:10px}
 .header-inner{padding:10px}
 .hero h2{font-size:28px}
 .hero-content{padding:25px}
 .style-picker{grid-template-columns:repeat(2,1fr)}
 .grid{grid-template-columns:1fr}
 button{width:auto}
}
</style>
</head>

<body data-style="1">

<header>
 <div class="header-inner">
  <div class="logo">
   <div class="logo-icon">🏫</div>
   <div>
    <h1 id="siteTitle">Школьный навигатор</h1>
    <small id="schoolName">Навигация по школе</small>
   </div>
  </div>
  <button onclick="openAdmin()">⚙️ Администратор</button>
 </div>
</header>

<main class="container">

<section class="hero" id="hero">
 <div class="hero-overlay"></div>
 <div class="hero-content">
  <h2 id="heroTitle">Добро пожаловать!</h2>
  <p id="heroText">Найдите нужный кабинет и постройте маршрут по школе.</p>
 </div>
</section>

<section class="card">
 <h2>🧭 Навигация</h2>

 <div class="grid">
  <div class="field">
   <label>Откуда</label>
   <select id="startRoom"></select>
  </div>

  <div class="field">
   <label>Куда</label>
   <select id="finishRoom"></select>
  </div>
 </div>

 <div class="actions">
  <button onclick="buildRoute()">Построить маршрут</button>
  <button class="secondary" onclick="clearRoute()">Очистить</button>
 </div>

 <div id="routeInfo" class="status">
  Выберите начальную и конечную точки.
 </div>

 <div id="routeMap"></div>
</section>

<section class="card">
 <h2>🏢 Этажи</h2>
 <div id="floorButtons" class="actions"></div>
</section>

<section class="admin" id="adminPanel">

 <div class="card">
  <h2>🔐 Панель администратора</h2>

  <div id="loginBox">
   <div class="field">
    <label>Пароль администратора</label>
    <input id="adminPassword" type="password" placeholder="Введите пароль">
   </div>
   <button onclick="loginAdmin()">Войти</button>
  </div>

  <div id="adminContent" class="hidden">

   <div class="tabs">
    <button class="active" onclick="showTab('settings',this)">⚙️ Основные</button>
    <button onclick="showTab('floors',this)">🏢 Этажи</button>
    <button onclick="showTab('rooms',this)">🚪 Кабинеты</button>
    <button onclick="showTab('routes',this)">🧭 Маршруты</button>
    <button onclick="showTab('points',this)">📱 QR-коды</button>
    <button onclick="showTab('plans',this)">🗺️ Планы</button>
    <button onclick="showTab('data',this)">💾 Данные</button>
   </div>

   <!-- SETTINGS -->
   <div id="tab-settings" class="tab-content">

    <div class="card">
     <h3>Название сайта</h3>

     <div class="field">
      <label>Название</label>
      <input id="setSiteTitle">
     </div>

     <div class="field">
      <label>Название школы</label>
      <input id="setSchoolName">
     </div>

     <div class="field">
      <label>Заголовок</label>
      <input id="setHeroTitle">
     </div>

     <div class="field">
      <label>Описание</label>
      <textarea id="setHeroText"></textarea>
     </div>

     <div class="field">
      <label>Фото школы</label>
      <input id="schoolPhoto" type="file" accept="image/*">
     </div>

     <button onclick="saveSettings()">Сохранить</button>
     <button class="secondary" onclick="removePhoto()">Удалить фото</button>
    </div>

    <div class="card">
     <h3>🎨 Внешний вид — 10 стилей</h3>
     <div class="style-picker" id="stylePicker">
      <button class="style-btn style-1" onclick="chooseStyle(1)">1</button>
      <button class="style-btn style-2" onclick="chooseStyle(2)">2</button>
      <button class="style-btn style-3" onclick="chooseStyle(3)">3</button>
      <button class="style-btn style-4" onclick="chooseStyle(4)">4</button>
      <button class="style-btn style-5" onclick="chooseStyle(5)">5</button>
      <button class="style-btn style-6" onclick="chooseStyle(6)">6</button>
      <button class="style-btn style-7" onclick="chooseStyle(7)">7</button>
      <button class="style-btn style-8" onclick="chooseStyle(8)">8</button>
      <button class="style-btn style-9" onclick="chooseStyle(9)">9</button>
      <button class="style-btn style-10" onclick="chooseStyle(10)">10</button>
     </div>
    </div>

    <div class="card">
     <h3>🔑 Пароль администратора</h3>
     <div class="field">
      <label>Новый пароль</label>
      <input id="newPassword" type="password">
     </div>
     <button onclick="changePassword()">Изменить пароль</button>
     <p class="muted">
      В этой версии пароль хранится в браузерном коде. Для настоящей защиты позже подключим Supabase Auth.
     </p>
    </div>

   </div>

   <!-- FLOORS -->
   <div id="tab-floors" class="tab-content hidden">

    <div class="card">
     <h3>Добавить этаж</h3>
     <div class="grid">
      <input id="newFloorName" placeholder="Например: 1 этаж">
      <button onclick="addFloor()">Добавить этаж</button>
     </div>
    </div>

    <div class="card">
     <h3>Этажи школы</h3>
     <div id="floorAdminList"></div>
    </div>

   </div>

   <!-- ROOMS -->
   <div id="tab-rooms" class="tab-content hidden">

    <div class="card">
     <h3>Добавить кабинет</h3>

     <div class="grid">
      <input id="newRoomName" placeholder="Например: 205">

      <select id="newRoomFloor"></select>

      <input id="newRoomX" type="number" value="50" min="0" max="100" placeholder="X %">

      <input id="newRoomY" type="number" value="50" min="0" max="100" placeholder="Y %">
     </div>

     <div class="actions">
      <button onclick="addRoom()">Добавить кабинет</button>
     </div>

     <p class="muted">
      X и Y задаются в процентах от плана этажа.
     </p>
    </div>

    <div class="card">
     <h3>Кабинеты</h3>
     <div id="roomsAdminList"></div>
    </div>

   </div>

   <!-- ROUTES -->
   <div id="tab-routes" class="tab-content hidden">

    <div class="card">
     <h3>Создать ручной маршрут</h3>

     <div class="grid">
      <select id="routeFrom"></select>
      <select id="routeTo"></select>
     </div>

     <div class="field">
      <label>Инструкция</label>
      <textarea id="routeText"
       placeholder="Например: войдите через главный вход, поднимитесь на второй этаж и поверните направо."></textarea>
     </div>

     <button onclick="addManualRoute()">Добавить маршрут</button>
    </div>

    <div class="card">
     <h3>Сохранённые маршруты</h3>
     <div id="routesAdminList"></div>
    </div>

   </div>

   <!-- POINTS -->
   <div id="tab-points" class="tab-content hidden">

    <div class="card">
     <h3>QR-код для кабинета</h3>

     <div class="grid">
      <select id="qrRoom"></select>
      <button onclick="createQR()">Создать QR-код</button>
     </div>

     <div id="qrResult" class="qr-box"></div>
    </div>

    <div class="card">
     <h3>QR-коды</h3>
     <div id="pointsAdminList"></div>
    </div>

   </div>

   <!-- PLANS -->
   <div id="tab-plans" class="tab-content hidden">

    <div class="card">
     <h3>🗺️ План этажа</h3>

     <div class="field">
      <label>Выберите этаж</label>
      <select id="planFloorSelect" onchange="renderPlanEditor()"></select>
     </div>

     <div class="field">
      <label>Загрузить план</label>
      <input id="planFile" type="file" accept="image/*">
     </div>

     <div class="actions">
      <button onclick="uploadPlan()">Загрузить план</button>
      <button class="danger" onclick="deletePlan()">Удалить план</button>
      <button class="secondary" onclick="runOCR()">🔎 Автоматически найти кабинеты</button>
     </div>

     <p class="muted">
      После загрузки плана можно нажимать на него для установки позиции кабинета или добавления точек маршрута.
     </p>

     <div id="planEditor" class="plan-editor"></div>
    </div>

    <div class="card">
     <h3>🚶 Сеть маршрута</h3>

     <p>
      Добавляй точки по коридорам. Затем соединяй их между собой.
      По этим соединениям сайт сможет искать кратчайший путь.
     </p>

     <div class="grid">
      <select id="nodeA"></select>
      <select id="nodeB"></select>
     </div>

     <div class="actions">
      <button onclick="connectNodes()">Соединить точки</button>
      <button class="danger" onclick="clearNodes()">Удалить точки этажа</button>
     </div>

     <div id="edgesList"></div>
    </div>

   </div>

   <!-- DATA -->
   <div id="tab-data" class="tab-content hidden">

    <div class="card">
     <h3>💾 Резервная копия</h3>

     <div class="actions">
      <button onclick="exportData()">Скачать данные</button>

      <label style="display:inline-block">
       <input id="importFile" type="file" accept=".json">
      </label>

      <button onclick="importData()">Загрузить данные</button>
     </div>
    </div>

    <div class="card">
     <h3>☁️ Облако</h3>
     <div id="cloudStatus" class="status">
      Проверка облачной базы...
     </div>

     <div class="actions">
      <button onclick="saveCloud()">Сохранить в облако</button>
      <button class="secondary" onclick="loadCloud()">Загрузить из облака</button>
     </div>
    </div>

   </div>

  </div>
 </div>
</section>

<footer>
 Школьный навигатор • работает на компьютере и телефоне
</footer>

</main>

<script>
/* =========================
   SUPABASE
========================= */

const SUPABASE_URL =
"https://mbrauloiokivlbscbkuk.supabase.co";

const SUPABASE_KEY =
"sb_publishable_ks_8k4bLj934kwMpGZy53g_KYs9geRM";

const sb = supabase.createClient(
 SUPABASE_URL,
 SUPABASE_KEY
);

/* =========================
   ADMIN
========================= */

let ADMIN_PASSWORD =
 localStorage.getItem("school_admin_password") || "969704";

/* =========================
   STATE
========================= */

let state = {
 settings:{
  siteTitle:"Школьный навигатор",
  schoolName:"Навигация по школе",
  heroTitle:"Добро пожаловать!",
  heroText:"Найдите нужный кабинет и постройте маршрут по школе.",
  style:1,
  photo:""
 },

 floors:[],
 rooms:[],
 routes:[],
 points:[],
 nodes:[],
 edges:[]
};

let currentPlanFloor = null;
let routeLayer = null;

/* =========================
   HELPERS
========================= */

function $(id){
 return document.getElementById(id);
}

function uid(prefix="id"){
 return prefix+"_"+Date.now()+"_"+Math.random().toString(36).slice(2,8);
}

function toast(text){
 const d=document.createElement("div");
 d.className="toast";
 d.textContent=text;
 document.body.appendChild(d);
 setTimeout(()=>d.remove(),2500);
}

function esc(value){
 return String(value??"")
  .replaceAll("&","&amp;")
  .replaceAll("<","&lt;")
  .replaceAll(">","&gt;")
  .replaceAll('"',"&quot;");
}

function compressImage(file,maxSize=1600,quality=.78){
 return new Promise((resolve,reject)=>{
  const reader=new FileReader();

  reader.onload=e=>{
   const img=new Image();

   img.onload=()=>{
    let w=img.width;
    let h=img.height;

    if(w>maxSize || h>maxSize){
     const k=Math.min(maxSize/w,maxSize/h);
     w=Math.round(w*k);
     h=Math.round(h*k);
    }

    const canvas=document.createElement("canvas");
    canvas.width=w;
    canvas.height=h;

    const ctx=canvas.getContext("2d");
    ctx.drawImage(img,0,0,w,h);

    resolve(canvas.toDataURL("image/jpeg",quality));
   };

   img.onerror=reject;
   img.src=e.target.result;
  };

  reader.onerror=reject;
  reader.readAsDataURL(file);
 });
}

/* =========================
   CLOUD
========================= */

async function saveCloud(show=true){

 const payload={
  id:1,
  settings:state.settings,
  floors:state.floors,
  rooms:state.rooms,
  routes:state.routes,
  points:state.points,
  nodes:state.nodes,
  edges:state.edges,
  updated_at:new Date().toISOString()
 };

 const {error}=await sb
  .from("school_data")
  .upsert(payload,{onConflict:"id"});

 if(error){
  console.error(error);
  $("cloudStatus").className="status err";
  $("cloudStatus").textContent=
   "Ошибка облака: "+error.message;

  if(show) toast("Ошибка сохранения");
  return false;
 }

 $("cloudStatus").className="status ok";
 $("cloudStatus").textContent=
  "Облачные данные подключены ✓";

 if(show) toast("Сохранено в облако ✓");

 return true;
}

async function loadCloud(show=true){

 const {data,error}=await sb
  .from("school_data")
  .select("*")
  .eq("id",1)
  .maybeSingle();

 if(error || !data){

  console.error(error);

  $("cloudStatus").className="status err";
  $("cloudStatus").textContent=
   "Нет связи с облачными данными";

  return;
 }

 state.settings=data.settings || state.settings;
 state.floors=data.floors || [];
 state.rooms=data.rooms || [];
 state.routes=data.routes || [];
 state.points=data.points || [];
 state.nodes=data.nodes || [];
 state.edges=data.edges || [];

 renderAll();

 $("cloudStatus").className="status ok";
 $("cloudStatus").textContent=
  "Облачные данные подключены ✓";

 if(show) toast("Данные загружены ✓");
}

/* =========================
   PERIODIC CLOUD SYNC
========================= */

let lastCloudUpdate="";

async function backgroundSync(){

 const {data,error}=await sb
  .from("school_data")
  .select("settings,floors,rooms,routes,points,nodes,edges,updated_at")
  .eq("id",1)
  .maybeSingle();

 if(error || !data) return;

 if(data.updated_at && data.updated_at!==lastCloudUpdate){

  lastCloudUpdate=data.updated_at;

  state.settings=data.settings || state.settings;
  state.floors=data.floors || [];
  state.rooms=data.rooms || [];
  state.routes=data.routes || [];
  state.points=data.points || [];
  state.nodes=data.nodes || [];
  state.edges=data.edges || [];

  renderAll();
 }
}

setInterval(backgroundSync,7000);

/* =========================
   SETTINGS
========================= */

function renderSettings(){

 $("setSiteTitle").value=
  state.settings.siteTitle || "";

 $("setSchoolName").value=
  state.settings.schoolName || "";

 $("setHeroTitle").value=
  state.settings.heroTitle || "";

 $("setHeroText").value=
  state.settings.heroText || "";

 document.body.dataset.style=
  state.settings.style || 1;

 $("siteTitle").textContent=
  state.settings.siteTitle || "Школьный навигатор";

 $("schoolName").textContent=
  state.settings.schoolName || "";

 $("heroTitle").textContent=
  state.settings.heroTitle || "";

 $("heroText").textContent=
  state.settings.heroText || "";

 const hero=$("hero");

 if(state.settings.photo){
  hero.classList.add("has-photo");
  hero.style.backgroundImage=
   `url("${state.settings.photo}")`;
 }else{
  hero.classList.remove("has-photo");
  hero.style.backgroundImage="";
 }

 document.querySelectorAll(".style-btn")
  .forEach(b=>b.classList.remove("selected"));

 const selected=
  document.querySelector(".style-"+(state.settings.style||1));

 if(selected) selected.classList.add("selected");
}

async function saveSettings(){

 state.settings.siteTitle=
  $("setSiteTitle").value.trim() ||
  "Школьный навигатор";

 state.settings.schoolName=
  $("setSchoolName").value.trim() ||
  "Навигация по школе";

 state.settings.heroTitle=
  $("setHeroTitle").value.trim() ||
  "Добро пожаловать!";

 state.settings.heroText=
  $("setHeroText").value.trim();

 const file=$("schoolPhoto").files[0];

 if(file){
  state.settings.photo=
   await compressImage(file,1400,.78);
 }

 renderSettings();
 await saveCloud();
 toast("Настройки сохранены ✓");
}

function removePhoto(){
 state.settings.photo="";
 renderSettings();
 saveCloud();
}

/* =========================
   STYLES
========================= */

function chooseStyle(n){
 state.settings.style=n;
 document.body.dataset.style=n;
 renderSettings();
 saveCloud();
}

/* Dynamic themes */
const styleObserver=new MutationObserver(()=>{
 const s=Number(document.body.dataset.style||1);

 const themes={
  1:["#2563eb","#1d4ed8"],
  2:["#16a34a","#15803d"],
  3:["#7c3aed","#5b21b6"],
  4:["#ea580c","#c2410c"],
  5:["#0891b2","#0e7490"],
  6:["#db2777","#be185d"],
  7:["#475569","#334155"],
  8:["#ca8a04","#a16207"],
  9:["#059669","#047857"],
  10:["#dc2626","#b91c1c"]
 };

 const t=themes[s]||themes[1];

 document.documentElement.style.setProperty(
  "--primary",t[0]
 );

 document.documentElement.style.setProperty(
  "--primary2",t[1]
 );
});

styleObserver.observe(
 document.body,
 {attributes:true}
);

/* =========================
   ADMIN
========================= */

function openAdmin(){
 $("adminPanel").classList.toggle("show");

 if($("adminPanel").classList.contains("show")){
  window.scrollTo({
   top:$("adminPanel").offsetTop-80,
   behavior:"smooth"
  });
 }
}

function loginAdmin(){

 if($("adminPassword").value===ADMIN_PASSWORD){

  $("loginBox").classList.add("hidden");
  $("adminContent").classList.remove("hidden");

  renderAdmin();
  toast("Добро пожаловать в панель администратора ✓");

 }else{
  toast("Неверный пароль");
 }
}

function changePassword(){

 const p=$("newPassword").value.trim();

 if(p.length<4){
  toast("Пароль должен быть не короче 4 символов");
  return;
 }

 ADMIN_PASSWORD=p;

 localStorage.setItem(
  "school_admin_password",
  p
 );

 $("newPassword").value="";

 toast("Пароль изменён");
}

/* =========================
   TABS
========================= */

function showTab(name,btn){

 document.querySelectorAll(".tab-content")
  .forEach(x=>x.classList.add("hidden"));

 $("tab-"+name).classList.remove("hidden");

 document.querySelectorAll(".tabs button")
  .forEach(x=>x.classList.remove("active"));

 btn.classList.add("active");

 if(name==="plans"){
  fillPlanFloorSelect();
  renderPlanEditor();
 }
}

/* =========================
   FLOORS
========================= */

async function addFloor(){

 const name=$("newFloorName").value.trim();

 if(!name){
  toast("Введите название этажа");
  return;
 }

 state.floors.push({
  id:uid("floor"),
  name:name,
  plan:""
 });

 $("newFloorName").value="";

 renderAll();
 await saveCloud();
}

async function renameFloor(id){

 const f=state.floors.find(x=>x.id===id);
 if(!f)return;

 const n=prompt("Новое название этажа:",f.name);

 if(n && n.trim()){
  f.name=n.trim();
  renderAll();
  await saveCloud();
 }
}

async function deleteFloor(id){

 const f=state.floors.find(x=>x.id===id);

 if(!f)return;

 if(!confirm(
  "Удалить этаж "+f.name+
  "? Кабинеты и точки этого этажа тоже будут удалены."
 )) return;

 state.floors=
  state.floors.filter(x=>x.id!==id);

 state.rooms=
  state.rooms.filter(x=>x.floorId!==id);

 state.nodes=
  state.nodes.filter(x=>x.floorId!==id);

 const nodeIds=
  new Set(
   state.nodes.map(x=>x.id)
  );

 state.edges=
  state.edges.filter(e=>
   nodeIds.has(e.a)&&nodeIds.has(e.b)
  );

 renderAll();
 await saveCloud();
}

function renderFloorsAdmin(){

 const box=$("floorAdminList");

 if(!state.floors.length){
  box.innerHTML=
   '<p class="muted">Этажей пока нет.</p>';
  return;
 }

 box.innerHTML=state.floors.map(f=>{

  const count=
   state.rooms.filter(r=>r.floorId===f.id).length;

  return `
   <div class="item">
    <div class="item-title">${esc(f.name)}</div>
    <div class="muted">
     Кабинетов: ${count}
     • План: ${f.plan?"загружен":"нет"}
    </div>

    <div class="actions">
     <button class="small"
      onclick="renameFloor('${f.id}')">
      Переименовать
     </button>

     <button class="small danger"
      onclick="deleteFloor('${f.id}')">
      Удалить
     </button>
    </div>
   </div>
  `;
 }).join("");
}

/* =========================
   ROOMS
========================= */

function fillFloorSelects(){

 const selects=[
  $("newRoomFloor"),
  $("routeFrom"),
  $("routeTo"),
  $("qrRoom")
 ];

 const floorOptions=
  state.floors.map(f=>
   `<option value="${f.id}">
    ${esc(f.name)}
   </option>`
  ).join("");

 $("newRoomFloor").innerHTML=
  floorOptions ||
  '<option value="">Нет этажей</option>';

 $("routeFrom").innerHTML=
  state.rooms.map(r=>
   `<option value="${r.id}">
    ${esc(r.name)}
   </option>`
  ).join("");

 $("routeTo").innerHTML=
  state.rooms.map(r=>
   `<option value="${r.id}">
    ${esc(r.name)}
   </option>`
  ).join("");

 $("qrRoom").innerHTML=
  state.rooms.map(r=>
   `<option value="${r.id}">
    ${esc(r.name)}
   </option>`
  ).join("");
}

async function addRoom(){

 const name=$("newRoomName").value.trim();
 const floorId=$("newRoomFloor").value;

 if(!name || !floorId){
  toast("Укажите кабинет и этаж");
  return;
 }

 state.rooms.push({
  id:uid("room"),
  name:name,
  floorId:floorId,
  x:Number($("newRoomX").value)||50,
  y:Number($("newRoomY").value)||50
 });

 $("newRoomName").value="";

 renderAll();
 await saveCloud();
}

async function renameRoom(id){

 const r=state.rooms.find(x=>x.id===id);
 if(!r)return;

 const n=prompt("Новое название кабинета:",r.name);

 if(n && n.trim()){
  r.name=n.trim();
  renderAll();
  await saveCloud();
 }
}

async function deleteRoom(id){

 if(!confirm("Удалить кабинет?"))return;

 state.rooms=
  state.rooms.filter(r=>r.id!==id);

 renderAll();
 await saveCloud();
}

function renderRoomsAdmin(){

 const box=$("roomsAdminList");

 if(!state.rooms.length){
  box.innerHTML=
   '<p class="muted">Кабинетов пока нет.</p>';
  return;
 }

 box.innerHTML=state.rooms.map(r=>{

  const f=
   state.floors.find(x=>x.id===r.floorId);

  return `
   <div class="item">
    <div class="item-title">
     🚪 ${esc(r.name)}
    </div>

    <div class="muted">
     Этаж: ${esc(f?.name||"неизвестно")}
     • X: ${r.x}% • Y: ${r.y}%
    </div>

    <div class="actions">
     <button class="small"
      onclick="renameRoom('${r.id}')">
      Переименовать
     </button>

     <button class="small danger"
      onclick="deleteRoom('${r.id}')">
      Удалить
     </button>
    </div>
   </div>
  `;
 }).join("");
}

/* =========================
   MANUAL ROUTES
========================= */

async function addManualRoute(){

 const from=$("routeFrom").value;
 const to=$("routeTo").value;
 const text=$("routeText").value.trim();

 if(!from || !to || !text){
  toast("Заполните все поля");
  return;
 }

 state.routes.push({
  id:uid("route"),
  from,
  to,
  text
 });

 $("routeText").value="";

 renderAll();
 await saveCloud();
}

async function deleteManualRoute(id){

 state.routes=
  state.routes.filter(x=>x.id!==id);

 renderAll();
 await saveCloud();
}

function renderRoutesAdmin(){

 const box=$("routesAdminList");

 if(!state.routes.length){
  box.innerHTML=
   '<p class="muted">Ручных маршрутов пока нет.</p>';
  return;
 }

 box.innerHTML=state.routes.map(r=>{

  const a=
   state.rooms.find(x=>x.id===r.from);

  const b=
   state.rooms.find(x=>x.id===r.to);

  return `
   <div class="item">
    <div class="item-title">
     ${esc(a?.name||"?")} → ${esc(b?.name||"?")}
    </div>

    <div>${esc(r.text)}</div>

    <div class="actions">
     <button class="small danger"
      onclick="deleteManualRoute('${r.id}')">
      Удалить
     </button>
    </div>
   </div>
  `;
 }).join("");
}

/* =========================
   QR
========================= */

function createQR(){

 const roomId=$("qrRoom").value;
 const room=
  state.rooms.find(r=>r.id===roomId);

 if(!room){
  toast("Нет кабинета");
  return;
 }

 const url=
  location.href.split("?")[0]+
  "?start="+encodeURIComponent(room.id);

 $("qrResult").innerHTML="";

 new QRCode(
  $("qrResult"),
  {
   text:url,
   width:230,
   height:230
  }
 );

 state.points=
  state.points.filter(x=>x.roomId!==room.id);

 state.points.push({
  id:uid("point"),
  name:room.name,
  roomId:room.id
 });

 saveCloud();

 toast("QR-код создан");
}

function renderPoints(){

 const box=$("pointsAdminList");

 if(!state.points.length){
  box.innerHTML=
   '<p class="muted">QR-кодов пока нет.</p>';
  return;
 }

 box.innerHTML=state.points.map(p=>{

  const r=
   state.rooms.find(x=>x.id===p.roomId);

  const url=
   location.href.split("?")[0]+
   "?start="+encodeURIComponent(p.roomId);

  return `
   <div class="item">
    <div class="item-title">
     📱 ${esc(p.name)}
    </div>

    <div class="muted">
     ${esc(url)}
    </div>

    <div class="actions">
     <button class="small"
      onclick="showPointQR('${p.roomId}')">
      Показать QR
     </button>

     <button class="small danger"
      onclick="deletePoint('${p.id}')">
      Удалить
     </button>
    </div>
   </div>
  `;
 }).join("");
}

function showPointQR(roomId){

 const room=
  state.rooms.find(x=>x.id===roomId);

 if(!room)return;

 $("qrResult").innerHTML="";

 const url=
  location.href.split("?")[0]+
  "?start="+encodeURIComponent(room.id);

 new QRCode(
  $("qrResult"),
  {
   text:url,
   width:230,
   height:230
  }
 );

 $("qrResult").scrollIntoView({
  behavior:"smooth"
 });
}

async function deletePoint(id){

 state.points=
  state.points.filter(x=>x.id!==id);

 renderPoints();
 await saveCloud();
}

/* =========================
   PLAN UPLOAD
========================= */

function fillPlanFloorSelect(){

 $("planFloorSelect").innerHTML=
  state.floors.map(f=>
   `<option value="${f.id}">
    ${esc(f.name)}
   </option>`
  ).join("");

 if(currentPlanFloor &&
    state.floors.some(f=>f.id===currentPlanFloor)){

  $("planFloorSelect").value=currentPlanFloor;

 }else{

  currentPlanFloor=
   state.floors[0]?.id||null;

  if(currentPlanFloor)
   $("planFloorSelect").value=currentPlanFloor;
 }
}

async function uploadPlan(){

 const fid=$("planFloorSelect").value;
 const file=$("planFile").files[0];

 if(!fid || !file){
  toast("Выберите этаж и файл");
  return;
 }

 const plan=
  await compressImage(file,1800,.76);

 const floor=
  state.floors.find(f=>f.id===fid);

 if(!floor)return;

 floor.plan=plan;

 currentPlanFloor=fid;

 $("planFile").value="";

 renderAll();
 await saveCloud();

 toast("План загружен ✓");
}

async function deletePlan(){

 const fid=$("planFloorSelect").value;

 const floor=
  state.floors.find(f=>f.id===fid);

 if(!floor)return;

 if(!confirm("Удалить план этого этажа?"))return;

 floor.plan="";

 renderAll();
 await saveCloud();
}

/* =========================
   PLAN EDITOR
========================= */

function renderPlanEditor(){

 const fid=$("planFloorSelect").value;

 currentPlanFloor=fid;

 const floor=
  state.floors.find(f=>f.id===fid);

 const box=$("planEditor");

 if(!floor){
  box.innerHTML=
   '<p class="muted">Сначала создайте этаж.</p>';
  return;
 }

 if(!floor.plan){
  box.innerHTML=
   '<p class="muted">План ещё не загружен.</p>';
  updateNodeSelects();
  return;
 }

 const rooms=
  state.rooms.filter(r=>r.floorId===fid);

 const nodes=
  state.nodes.filter(n=>n.floorId===fid);

 box.innerHTML=`
  <div class="plan-wrap" id="editorPlanWrap">
   <img id="editorPlanImg"
    src="${floor.plan}">

   <svg class="plan-svg"
    id="editorSvg"
    viewBox="0 0 100 100"
    preserveAspectRatio="none">
   </svg>

   ${rooms.map(r=>`
    <div
     class="plan-marker"
     title="Кабинет ${esc(r.name)}"
     style="left:${r.x}%;top:${r.y}%"
     data-room="${r.id}">
     ${esc(r.name)}
    </div>
   `).join("")}

   ${nodes.map(n=>`
    <div
     class="node-marker"
     title="Точка маршрута"
     style="left:${n.x}%;top:${n.y}%">
    </div>
   `).join("")}
  </div>

  <div class="actions">
   <button class="secondary"
    onclick="setPlanMode('room')">
    🚪 Режим кабинетов
   </button>

   <button class="secondary"
    onclick="setPlanMode('node')">
    🚶 Режим точек маршрута
   </button>

   <span id="planModeText" class="muted">
    Сейчас: режим кабинетов
   </span>
  </div>
 `;

 drawEditorEdges();

 const wrap=$("editorPlanWrap");

 wrap.addEventListener("click",planClick);

 updateNodeSelects();
}

let planMode="room";

function setPlanMode(mode){

 planMode=mode;

 const text=
  mode==="room"
  ?"Сейчас: режим кабинетов"
  :"Сейчас: режим точек маршрута";

 $("planModeText").textContent=text;
}

async function planClick(ev){

 if(ev.target.classList.contains("plan-marker")){

  if(planMode!=="room")return;

  const id=ev.target.dataset.room;
  const room=state.rooms.find(r=>r.id===id);

  if(!room)return;

  const wrap=$("editorPlanWrap");
  const rect=wrap.getBoundingClientRect();

  const x=
   ((ev.clientX-rect.left)/rect.width)*100;

  const y=
   ((ev.clientY-rect.top)/rect.height)*100;

  room.x=Math.max(0,Math.min(100,x));
  room.y=Math.max(0,Math.min(100,y));

  renderPlanEditor();
  await saveCloud();

  return;
 }

 if(planMode!=="node")return;

 const wrap=$("editorPlanWrap");
 const rect=wrap.getBoundingClientRect();

 const x=
  ((ev.clientX-rect.left)/rect.width)*100;

 const y=
  ((ev.clientY-rect.top)/rect.height)*100;

 state.nodes.push({
  id:uid("node"),
  floorId:currentPlanFloor,
  x:Math.max(0,Math.min(100,x)),
  y:Math.max(0,Math.min(100,y))
 });

 renderPlanEditor();
 await saveCloud();
}

/* =========================
   NODES / EDGES
========================= */

function updateNodeSelects(){

 const fid=$("planFloorSelect")?.value;

 const nodes=
  state.nodes.filter(n=>n.floorId===fid);

 const html=nodes.map((n,i)=>
  `<option value="${n.id}">
   Точка ${i+1}
  </option>`
 ).join("");

 $("nodeA").innerHTML=
  html || '<option value="">Нет точек</option>';

 $("nodeB").innerHTML=
  html || '<option value="">Нет точек</option>';

 renderEdgesList();
}

async function connectNodes(){

 const a=$("nodeA").value;
 const b=$("nodeB").value;

 if(!a || !b){
  toast("Добавьте точки маршрута");
  return;
 }

 if(a===b){
  toast("Нельзя соединить точку саму с собой");
  return;
 }

 const exists=
  state.edges.some(e=>
   (e.a===a&&e.b===b) ||
   (e.a===b&&e.b===a)
  );

 if(exists){
  toast("Эти точки уже соединены");
  return;
 }

 state.edges.push({a,b});

 renderPlanEditor();
 await saveCloud();

 toast("Точки соединены ✓");
}

async function deleteEdge(index){

 state.edges.splice(index,1);

 renderPlanEditor();
 await saveCloud();
}

function renderEdgesList(){

 const fid=$("planFloorSelect")?.value;

 const nodes=
  state.nodes.filter(n=>n.floorId===fid);

 const nodeMap=
  Object.fromEntries(
   nodes.map((n,i)=>[n.id,i+1])
  );

 const edges=
  state.edges.filter(e=>
   nodes.some(n=>n.id===e.a) &&
   nodes.some(n=>n.id===e.b)
  );

 $("edgesList").innerHTML=
  edges.length
  ? edges.map(e=>`
    <div class="item">
     Точка ${nodeMap[e.a]}
     ↔
     Точка ${nodeMap[e.b]}

     <button class="small danger"
      onclick="deleteEdge(${state.edges.indexOf(e)})">
      Удалить
     </button>
    </div>
   `).join("")
  : '<p class="muted">Соединений пока нет.</p>';
}

async function clearNodes(){

 const fid=$("planFloorSelect").value;

 if(!confirm("Удалить все точки маршрута этого этажа?"))
  return;

 const ids=
  new Set(
   state.nodes
    .filter(n=>n.floorId===fid)
    .map(n=>n.id)
  );

 state.nodes=
  state.nodes.filter(n=>n.floorId!==fid);

 state.edges=
  state.edges.filter(e=>
   !ids.has(e.a)&&!ids.has(e.b)
  );

 renderPlanEditor();
 await saveCloud();
}

function drawEditorEdges(){

 const svg=$("editorSvg");

 if(!svg)return;

 const fid=$("planFloorSelect").value;

 const nodes=
  state.nodes.filter(n=>n.floorId===fid);

 const map=
  Object.fromEntries(
   nodes.map(n=>[n.id,n])
  );

 svg.innerHTML=
  state.edges
   .filter(e=>map[e.a]&&map[e.b])
   .map(e=>`
    <line
     x1="${map[e.a].x}"
     y1="${map[e.a].y}"
     x2="${map[e.b].x}"
     y2="${map[e.b].y}"
     stroke="#ef4444"
     stroke-width="0.7"
     vector-effect="non-scaling-stroke"
    />
   `).join("");
}

/* =========================
   OCR
========================= */

async function runOCR(){

 const fid=$("planFloorSelect").value;

 const floor=
  state.floors.find(f=>f.id===fid);

 if(!floor || !floor.plan){
  toast("Сначала загрузите план");
  return;
 }

 toast("Распознаю номера кабинетов...");

 try{

  const result=
   await Tesseract.recognize(
    floor.plan,
    "eng",
    {
     logger:m=>{
      if(m.status==="recognizing text"){
       console.log(
        Math.round(m.progress*100)+"%"
       );
      }
     }
    }
   );

  const text=result.data.text;

  const numbers=
   [...new Set(
    (text.match(/\b\d{2,4}\b/g)||[])
   )];

  let added=0;

  numbers.forEach(num=>{

   const exists=
    state.rooms.some(r=>
     r.floorId===fid &&
     r.name===num
    );

   if(!exists){

    state.rooms.push({
     id:uid("room"),
     name:num,
     floorId:fid,
     x:50,
     y:50
    });

    added++;
   }
  });

  renderAll();
  await saveCloud();

  toast(
   added
   ? "Найдено кабинетов: "+added
   : "Номера не найдены"
  );

 }catch(e){

  console.error(e);
  toast("Ошибка распознавания");
 }
}

/* =========================
   SHORTEST PATH
========================= */

function distance(a,b){

 return Math.hypot(
  a.x-b.x,
  a.y-b.y
 );
}

function nearestNode(room){

 const nodes=
  state.nodes.filter(n=>
   n.floorId===room.floorId
  );

 if(!nodes.length)return null;

 let best=null;
 let bestD=Infinity;

 nodes.forEach(n=>{

  const d=
   Math.hypot(
    n.x-room.x,
    n.y-room.y
   );

  if(d<bestD){
   bestD=d;
   best=n;
  }
 });

 return best;
}

function dijkstra(start,end,floorId){

 const nodes=
  state.nodes.filter(n=>n.floorId===floorId);

 const ids=
  new Set(nodes.map(n=>n.id));

 const dist={};
 const prev={};
 const visited=new Set();

 nodes.forEach(n=>{
  dist[n.id]=Infinity;
  prev[n.id]=null;
 });

 dist[start.id]=0;

 while(visited.size<nodes.length){

  let current=null;
  let best=Infinity;

  nodes.forEach(n=>{
   if(!visited.has(n.id)&&dist[n.id]<best){
    best=dist[n.id];
    current=n;
   }
  });

  if(!current)break;

  if(current.id===end.id)break;

  visited.add(current.id);

  state.edges.forEach(e=>{

   let other=null;

   if(e.a===current.id)other=e.b;
   if(e.b===current.id)other=e.a;

   if(!other || !ids.has(other))return;

   const otherNode=
    nodes.find(n=>n.id===other);

   const nd=
    dist[current.id]+
    distance(current,otherNode);

   if(nd<dist[other]){
    dist[other]=nd;
    prev[other]=current.id;
   }
  });
 }

 if(dist[end.id]===Infinity)return null;

 const path=[];
 let cur=end.id;

 while(cur){

  const n=
   nodes.find(x=>x.id===cur);

  if(n)path.unshift(n);

  cur=prev[cur];
 }

 return path;
}

/* =========================
   PUBLIC NAVIGATION
========================= */

function fillNavigation(){

 $("startRoom").innerHTML=
  state.rooms.map(r=>
   `<option value="${r.id}">
    ${esc(r.name)}
   </option>`
  ).join("");

 $("finishRoom").innerHTML=
  state.rooms.map(r=>
   `<option value="${r.id}">
    ${esc(r.name)}
   </option>`
  ).join("");
}

function clearRoute(){

 $("routeMap").innerHTML="";

 $("routeInfo").className="status";
 $("routeInfo").textContent=
  "Выберите начальную и конечную точки.";
}

function buildRoute(){

 const start=
  state.rooms.find(
   r=>r.id===$("startRoom").value
  );

 const finish=
  state.rooms.find(
   r=>r.id===$("finishRoom").value
  );

 if(!start||!finish){
  toast("Выберите кабинеты");
  return;
 }

 if(start.id===finish.id){
  $("routeInfo").className="status ok";
  $("routeInfo").textContent=
   "Вы уже находитесь в этом кабинете.";
  return;
 }

 const manual=
  state.routes.find(r=>
   r.from===start.id &&
   r.to===finish.id
  );

 if(manual){

  $("routeInfo").className="status ok";
  $("routeInfo").innerHTML=
   "<b>Маршрут:</b> "+
   esc(manual.text);

  return;
 }

 if(start.floorId!==finish.floorId){

  const reverse=
   state.routes.find(r=>
    r.from===finish.id &&
    r.to===start.id
   );

  $("routeInfo").className="status";

  $("routeInfo").innerHTML=
   "<b>Разные этажи.</b><br>"+
   "Для такого маршрута добавьте ручную инструкцию "+
   "в разделе «Маршруты».";

  if(reverse){
   $("routeInfo").innerHTML+=
    "<br><br>"+esc(reverse.text);
  }

  return;
 }

 const a=nearestNode(start);
 const b=nearestNode(finish);

 if(!a||!b){

  $("routeInfo").className="status";

  $("routeInfo").textContent=
   "Для автоматического маршрута добавьте точки маршрута на плане этажа.";

  return;
 }

 const path=
  dijkstra(
   a,
   b,
   start.floorId
  );

 if(!path){

  $("routeInfo").className="status";

  $("routeInfo").textContent=
   "Не найден соединённый путь. Проверьте точки и соединения.";

  return;
 }

 renderRoute(start,finish,path);

 $("routeInfo").className="status ok";

 $("routeInfo").innerHTML=
  "<b>Маршрут построен ✓</b><br>"+
  "Использовано точек: "+path.length;
}

function renderRoute(start,finish,path){

 const floor=
  state.floors.find(f=>f.id===start.floorId);

 if(!floor||!floor.plan)return;

 const html=`
  <h3>${esc(floor.name)}</h3>

  <div class="plan-wrap">

   <img src="${floor.plan}">

   <svg
    class="plan-svg"
    viewBox="0 0 100 100"
    preserveAspectRatio="none">

    <polyline
     points="${
      [
       `${start.x},${start.y}`,
       ...path.map(n=>`${n.x},${n.y}`),
       `${finish.x},${finish.y}`
      ].join(" ")
     }"
     fill="none"
     stroke="#ef4444"
     stroke-width="1.2"
     vector-effect="non-scaling-stroke"
     stroke-linecap="round"
     stroke-linejoin="round"
    />

   </svg>

   <div
    class="plan-marker"
    style="left:${start.x}%;top:${start.y}%">
    ${esc(start.name)}
   </div>

   <div
    class="plan-marker"
    style="left:${finish.x}%;top:${finish.y}%">
    ${esc(finish.name)}
   </div>

   ${path.map(n=>`
    <div
     class="node-marker"
     style="left:${n.x}%;top:${n.y}%">
    </div>
   `).join("")}

  </div>
 `;

 $("routeMap").innerHTML=html;

 $("routeMap").scrollIntoView({
  behavior:"smooth",
  block:"center"
 });
}

/* =========================
   ADMIN RENDER
========================= */

function renderAdmin(){

 renderSettings();
 renderFloorsAdmin();
 renderRoomsAdmin();
 renderRoutesAdmin();
 renderPoints();

 fillFloorSelects();
 fillPlanFloorSelect();
 renderPlanEditor();
}

function renderAll(){

 renderSettings();
 renderFloorsAdmin();
 renderRoomsAdmin();
 renderRoutesAdmin();
 renderPoints();

 fillFloorSelects();
 fillNavigation();
 fillPlanFloorSelect();

 if($("planEditor"))
  renderPlanEditor();
}

/* =========================
   EXPORT / IMPORT
========================= */

function exportData(){

 const blob=
  new Blob(
   [JSON.stringify(state,null,2)],
   {type:"application/json"}
  );

 const url=
  URL.createObjectURL(blob);

 const a=document.createElement("a");

 a.href=url;
 a.download="school-navigator-backup.json";

 a.click();

 URL.revokeObjectURL(url);
}

async function importData(){

 const file=
  $("importFile").files[0];

 if(!file){
  toast("Выберите JSON-файл");
  return;
 }

 try{

  const text=
   await file.text();

  const data=
   JSON.parse(text);

  if(!data.floors||
     !data.rooms||
     !data.settings){

   throw new Error("Неверный файл");
  }

  state=data;

  state.routes ||= [];
  state.points ||= [];
  state.nodes ||= [];
  state.edges ||= [];

  renderAll();

  await saveCloud();

  toast("Данные импортированы ✓");

 }catch(e){

  console.error(e);
  toast("Ошибка файла");
 }
}

/* =========================
   QR START PARAMETER
========================= */

function checkStartParameter(){

 const params=
  new URLSearchParams(location.search);

 const id=params.get("start");

 if(!id)return;

 const room=
  state.rooms.find(r=>r.id===id);

 if(!room)return;

 $("startRoom").value=id;

 $("routeInfo").className="status ok";

 $("routeInfo").textContent=
  "QR-код установил начальную точку: кабинет "+
  room.name;
}

/* =========================
   START
========================= */

async function init(){

 await loadCloud(false);

 renderAll();

 checkStartParameter();

 $("cloudStatus").className="status ok";

 $("cloudStatus").textContent=
  "Облачные данные подключены ✓";
}

init();
</script>

</body>
</html>
