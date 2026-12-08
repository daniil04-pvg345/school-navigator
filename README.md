[index.html](https://github.com/user-attachments/files/36036532/index.html)
<!doctype html>
<html lang="ru">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<title>Школьный навигатор</title>
<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
<script src="https://cdn.jsdelivr.net/npm/tesseract.js@5/dist/tesseract.min.js"></script>
<style>
:root{--accent:#2563eb;--bg:#f4f7fb;--card:#fff;--text:#142033;--muted:#667085;--radius:18px}
*{box-sizing:border-box}body{margin:0;font-family:Inter,Arial,sans-serif;background:var(--bg);color:var(--text)}
button,input,select,textarea{font:inherit}button{cursor:pointer;border:0}
.top{position:sticky;top:0;z-index:20;background:rgba(255,255,255,.92);backdrop-filter:blur(12px);border-bottom:1px solid #e5e7eb}
.nav{max-width:1200px;margin:auto;padding:14px 18px;display:flex;align-items:center;gap:14px}
.logo{font-weight:800;font-size:20px;flex:1}.pill{padding:9px 13px;border-radius:12px;background:#eef2ff;color:#3448a5}
.container{max-width:1200px;margin:auto;padding:20px}
.hero{background:linear-gradient(135deg,var(--accent),#111827);color:white;border-radius:var(--radius);padding:28px;display:grid;grid-template-columns:1.5fr .8fr;gap:20px;overflow:hidden}
.hero img{width:100%;height:220px;object-fit:cover;border-radius:14px}.hero h1{font-size:clamp(28px,5vw,48px);margin:0 0 10px}.hero p{opacity:.9}
.grid{display:grid;grid-template-columns:1fr 1fr;gap:18px;margin-top:18px}.card{background:var(--card);border-radius:var(--radius);padding:18px;box-shadow:0 5px 25px #1f29370d}
.row{display:flex;gap:10px;flex-wrap:wrap;align-items:center}.grow{flex:1}
input,select,textarea{width:100%;border:1px solid #d8dee8;border-radius:12px;padding:11px 12px;background:white}textarea{min-height:90px}
label{font-size:13px;font-weight:700;color:#475467;display:block;margin:10px 0 6px}
.btn{padding:11px 14px;border-radius:12px;background:var(--accent);color:white;font-weight:700}.btn.secondary{background:#eef2f6;color:#233044}.btn.danger{background:#dc2626}.btn.small{padding:8px 10px;font-size:13px}
.tabs{display:flex;gap:8px;overflow:auto;padding:10px 0}.tab{white-space:nowrap;padding:9px 13px;border-radius:11px;background:#e8edf5}.tab.active{background:var(--accent);color:white}
.planwrap{position:relative;background:#eef1f5;border-radius:16px;overflow:hidden;min-height:350px}.planwrap img{display:block;width:100%;height:auto}.routeSvg{position:absolute;inset:0;width:100%;height:100%;pointer-events:none}
.rooms{display:grid;grid-template-columns:repeat(auto-fill,minmax(130px,1fr));gap:10px}.room{padding:14px;border:1px solid #e5e7eb;border-radius:14px;background:white}.room b{display:block;font-size:18px}.muted{color:var(--muted);font-size:13px}
.admin{display:none}.admin.open{display:block}.hidden{display:none!important}.list{display:grid;gap:10px}.item{border:1px solid #e5e7eb;border-radius:14px;padding:12px}.itemhead{display:flex;gap:8px;align-items:center}.itemhead strong{flex:1}
.modal{position:fixed;inset:0;background:#0008;z-index:50;display:none;align-items:center;justify-content:center;padding:18px}.modal.open{display:flex}.modalbox{background:white;border-radius:20px;padding:20px;width:min(560px,100%);max-height:90vh;overflow:auto}
.notice{padding:12px;border-radius:12px;background:#fff7d6;color:#6b5200;margin-top:10px}.ok{background:#e8fff1;color:#176b3a}
footer{text-align:center;color:#98a2b3;padding:30px}
@media(max-width:800px){.hero,.grid{grid-template-columns:1fr}.hero img{height:170px}.container{padding:12px}.nav{padding:11px 12px}.admin .grid{grid-template-columns:1fr}}
</style>
</head>
<body>
<header class="top"><div class="nav"><div class="logo" id="navTitle">Школьный навигатор</div><button class="btn secondary" onclick="openAdmin()">⚙ Администратор</button></div></header>
<main class="container">
<section class="hero"><div><h1 id="heroTitle">Найди кабинет без ошибок</h1><p id="heroText">Выбери этаж, точку старта и кабинет назначения. Навигатор покажет маршрут прямо на плане школы.</p></div><img id="schoolPhoto" class="hidden"></section>

<section class="card" style="margin-top:18px">
<h2>🧭 Навигация</h2>
<div class="grid">
<div><label>Откуда</label><select id="start"></select></div>
<div><label>Куда</label><select id="dest"></select></div>
</div>
<div class="row" style="margin-top:12px"><button class="btn" onclick="showRoute()">Построить кратчайший маршрут</button><button class="btn secondary" onclick="clearRoute()">Сбросить</button></div>
<div id="routeInfo" class="notice hidden"></div>
</section>

<section class="card" style="margin-top:18px">
<h2>План школы</h2><div id="floorTabs" class="tabs"></div><div id="plan" class="planwrap"><div class="muted" style="padding:30px">Загрузите план этажа в админ-панели.</div></div>
</section>

<section class="card" style="margin-top:18px"><h2>Кабинеты</h2><div id="rooms" class="rooms"></div></section>

<section id="admin" class="admin">
<div class="card" style="margin-top:18px"><div class="row"><h2 class="grow">⚙ Панель администратора</h2><button class="btn secondary" onclick="closeAdmin()">Закрыть</button></div>
<div id="adminContent"></div></div>
</section>
</main><footer>Школьный навигатор • данные синхронизируются через Supabase</footer>

<div id="loginModal" class="modal"><div class="modalbox"><h2>Вход администратора</h2><p class="muted">Введите пароль администратора.</p><input id="adminPass" type="password" inputmode="numeric" placeholder="Пароль"><div class="row" style="margin-top:12px"><button class="btn" onclick="loginAdmin()">Войти</button><button class="btn secondary" onclick="closeLogin()">Отмена</button></div><div id="loginErr" class="notice hidden"></div></div></div>

<script>
const SUPABASE_URL = "https://mbrauloiokivlbscbkuk.supabase.co";
const SUPABASE_ANON_KEY = "sb_publishable_ks_8k4bLj934kwMpGZy53g_KYs9geRM";
const sb = supabase.createClient(SUPABASE_URL,SUPABASE_ANON_KEY);
const ADMIN_PASSWORD = "969704"; // Для настоящей защиты замените на Supabase Auth.
let state={settings:{title:"Школьный навигатор",school:"",hero:"Найди кабинет без ошибок",heroText:"Выбери этаж, точку старта и кабинет назначения.",accent:"#2563eb",style:"1",radius:18,photo:""},floors:[],rooms:[],routes:[],points:[]};
let currentFloor=null, admin=false;

const styles=[
["1","Синий классический","#2563eb","#f4f7fb"],["2","Фиолетовый","#7c3aed","#f7f5ff"],["3","Изумрудный","#059669","#f2fbf7"],["4","Оранжевый","#ea580c","#fff8f2"],["5","Розовый","#db2777","#fff5fa"],["6","Тёмный","#38bdf8","#0f172a"],["7","Графит","#111827","#f3f4f6"],["8","Бирюзовый","#0891b2","#f0fbff"],["9","Красный","#dc2626","#fff5f5"],["10","Лайм","#65a30d","#f7fee7"]
];

async function load(){
  const {data,error}=await sb.from("school_data").select("*").eq("id",1).maybeSingle();
  if(error){console.error(error); showCloudError(error); return;}
  if(data){state={settings:data.settings||state.settings,floors:data.floors||[],rooms:data.rooms||[],routes:data.routes||[],points:data.points||[]};}
  if(!state.floors.length) state.floors=[{id:crypto.randomUUID(),name:"1 этаж",plan:""}];
  currentFloor=currentFloor||state.floors[0]?.id;
  render();
}
async function save(){
  const {error}=await sb.from("school_data").upsert({id:1,settings:state.settings,floors:state.floors,rooms:state.rooms,routes:state.routes,points:state.points,updated_at:new Date().toISOString()});
  if(error) alert("Не удалось сохранить: "+error.message);
}
function showCloudError(e){document.getElementById("routeInfo").className="notice";document.getElementById("routeInfo").textContent="Нет связи с облачной базой. Проверьте Supabase и SQL из файла README."}
function esc(s){return String(s??"").replace(/[&<>"']/g,m=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#039;"}[m]))}
function render(){
 document.documentElement.style.setProperty("--accent",state.settings.accent||"#2563eb");
 document.documentElement.style.setProperty("--radius",(state.settings.radius||18)+"px");
 document.getElementById("navTitle").textContent=state.settings.title;
 document.getElementById("heroTitle").textContent=state.settings.hero;
 document.getElementById("heroText").textContent=state.settings.heroText;
 const ph=document.getElementById("schoolPhoto"); if(state.settings.photo){ph.src=state.settings.photo;ph.classList.remove("hidden")}else ph.classList.add("hidden");
 const ft=document.getElementById("floorTabs");ft.innerHTML=state.floors.map(f=>`<button class="tab ${f.id===currentFloor?'active':''}" onclick="selectFloor('${f.id}')">${esc(f.name)}</button>`).join("");
 const rooms=state.rooms.filter(r=>r.floor===currentFloor);
 document.getElementById("rooms").innerHTML=rooms.length?rooms.map(r=>`<div class="room"><b>${esc(r.number)}</b><span>${esc(r.name||"Кабинет")}</span></div>`).join(""):"<div class='muted'>На этом этаже пока нет кабинетов.</div>";
 const opts=state.rooms.map(r=>`<option value="${r.id}">${esc(r.number)} — ${esc(r.name||"кабинет")} (${esc(floorName(r.floor))})</option>`).join("");
 document.getElementById("start").innerHTML=`<option value="">Выберите старт</option>`+opts;
 document.getElementById("dest").innerHTML=`<option value="">Выберите кабинет</option>`+opts;
 renderPlan();
 if(admin) renderAdmin();
}
function floorName(id){return state.floors.find(f=>f.id===id)?.name||"этаж"}
function selectFloor(id){currentFloor=id;render()}
function renderPlan(){
 const f=state.floors.find(x=>x.id===currentFloor), p=document.getElementById("plan");
 if(!f?.plan){p.innerHTML="<div class='muted' style='padding:30px'>План этого этажа не загружен.</div>";return}
 p.innerHTML=`<img id="planImg" src="${f.plan}"><svg id="routeSvg" class="routeSvg" viewBox="0 0 1000 700" preserveAspectRatio="none"></svg>`;
 drawRoomMarkers();
}
function drawRoomMarkers(){
 const f=state.floors.find(x=>x.id===currentFloor); if(!f?.plan)return;
 const svg=document.getElementById("routeSvg"); if(!svg)return;
 state.rooms.filter(r=>r.floor===currentFloor && r.x!=null && r.y!=null).forEach(r=>{
   const x=r.x*10,y=r.y*7; svg.insertAdjacentHTML("beforeend",`<circle cx="${x}" cy="${y}" r="8" fill="white" stroke="var(--accent)" stroke-width="3"/><text x="${x+12}" y="${y+5}" font-size="16" font-weight="700" fill="#111">${esc(r.number)}</text>`);
 });
}
function clearRoute(){document.getElementById("routeInfo").className="notice hidden";renderPlan()}
function showRoute(){
 const a=state.rooms.find(r=>r.id===document.getElementById("start").value), b=state.rooms.find(r=>r.id===document.getElementById("dest").value);
 if(!a||!b){alert("Выберите точку старта и назначения.");return}
 if(a.id===b.id){document.getElementById("routeInfo").className="notice ok";document.getElementById("routeInfo").textContent="Вы уже в этом кабинете.";return}
 let route=state.routes.find(x=>x.from===a.id&&x.to===b.id);
 if(!route) route=autoRoute(a,b);
 document.getElementById("routeInfo").className="notice ok";
 document.getElementById("routeInfo").innerHTML="<b>Маршрут:</b> "+esc(route.steps.join(" → "));
 if(a.floor===b.floor && a.x!=null&&a.y!=null&&b.x!=null&&b.y!=null) drawLine(a,b);
}
function autoRoute(a,b){
 if(a.floor!==b.floor) return {steps:[`выйдите из ${a.number}`,`следуйте к ближайшей лестнице`, `перейдите на ${floorName(b.floor)}`,`идите к кабинету ${b.number}`]};
 return {steps:[`от кабинета ${a.number} двигайтесь к кабинету ${b.number}`],auto:true};
}
function drawLine(a,b){
 const svg=document.getElementById("routeSvg");if(!svg)return;
 svg.innerHTML=`<line x1="${a.x*10}" y1="${a.y*7}" x2="${b.x*10}" y2="${b.y*7}" stroke="var(--accent)" stroke-width="8" stroke-linecap="round" stroke-dasharray="14 8"/>`;
}
function openAdmin(){document.getElementById("loginModal").classList.add("open");document.getElementById("adminPass").focus()}
function closeLogin(){document.getElementById("loginModal").classList.remove("open")}
function loginAdmin(){if(document.getElementById("adminPass").value===ADMIN_PASSWORD){admin=true;closeLogin();document.getElementById("admin").classList.add("open");renderAdmin();window.scrollTo({top:document.getElementById("admin").offsetTop,behavior:"smooth"})}else{document.getElementById("loginErr").textContent="Неверный пароль.";document.getElementById("loginErr").className="notice"}}
function closeAdmin(){admin=false;document.getElementById("admin").classList.remove("open")}
function renderAdmin(){
 const a=document.getElementById("adminContent");
 a.innerHTML=`
 <div class="grid">
 <div class="card"><h3>🎨 Название и стиль</h3>
 <label>Название сайта</label><input id="setTitle" value="${esc(state.settings.title)}">
 <label>Название школы</label><input id="setSchool" value="${esc(state.settings.school)}">
 <label>Заголовок</label><input id="setHero" value="${esc(state.settings.hero)}">
 <label>Описание</label><textarea id="setHeroText">${esc(state.settings.heroText)}</textarea>
 <label>Стиль</label><select id="setStyle">${styles.map(s=>`<option value="${s[0]}" ${state.settings.style===s[0]?'selected':''}>${s[0]}. ${s[1]}</option>`).join("")}</select>
 <label>Цвет</label><input id="setAccent" type="color" value="${state.settings.accent}">
 <label>Скругление</label><input id="setRadius" type="range" min="4" max="30" value="${state.settings.radius}">
 <button class="btn" onclick="saveDesign()">Сохранить дизайн</button></div>
 <div class="card"><h3>🏫 Фото школы</h3><input type="file" accept="image/*" onchange="uploadPhoto(this)">
 <div class="muted" style="margin-top:8px">Фото хранится в облачных данных сайта.</div></div>
 </div>
 <div class="card" style="margin-top:18px"><h3>🏢 Этажи и схемы</h3><div class="list">${state.floors.map(f=>`
 <div class="item"><div class="itemhead"><strong>${esc(f.name)}</strong><button class="btn small danger" onclick="deleteFloor('${f.id}')">Удалить</button></div>
 <label>Название этажа</label><input value="${esc(f.name)}" onchange="renameFloor('${f.id}',this.value)">
 <label>План этажа</label><input type="file" accept="image/*" onchange="uploadPlan('${f.id}',this)">
 <div class="row" style="margin-top:8px"><button class="btn small secondary" onclick="removePlan('${f.id}')">Удалить схему</button></div></div>`).join("")}</div>
 <button class="btn" style="margin-top:10px" onclick="addFloor()">＋ Добавить этаж</button></div>
 <div class="card" style="margin-top:18px"><h3>🚪 Кабинеты</h3><div class="list">${state.rooms.map(r=>`
 <div class="item"><div class="itemhead"><strong>${esc(r.number)} — ${esc(r.name||"")}</strong><button class="btn small danger" onclick="deleteRoom('${r.id}')">Удалить</button></div>
 <div class="grid"><input value="${esc(r.number)}" onchange="editRoom('${r.id}','number',this.value)"><input value="${esc(r.name||"")}" placeholder="Название" onchange="editRoom('${r.id}','name',this.value)"></div>
 <label>Этаж</label><select onchange="editRoom('${r.id}','floor',this.value)">${state.floors.map(f=>`<option value="${f.id}" ${r.floor===f.id?'selected':''}>${esc(f.name)}</option>`).join("")}</select>
 <div class="grid"><input type="number" min="0" max="100" step=".1" value="${r.x??''}" placeholder="X % на плане" onchange="editRoom('${r.id}','x',this.value)"><input type="number" min="0" max="100" step=".1" value="${r.y??''}" placeholder="Y % на плане" onchange="editRoom('${r.id}','y',this.value)"></div></div>`).join("")}</div>
 <button class="btn" style="margin-top:10px" onclick="addRoom()">＋ Добавить кабинет</button></div>
 <div class="card" style="margin-top:18px"><h3>🛣️ Маршруты</h3><p class="muted">Для точного маршрута можно задать текстовые шаги вручную. Координаты кабинетов используются для рисования линии на плане.</p>
 <div class="list">${state.routes.map(r=>`<div class="item"><b>${esc(roomLabel(r.from))} → ${esc(roomLabel(r.to))}</b><textarea id="steps-${r.id}">${esc((r.steps||[]).join("\\n"))}</textarea><button class="btn small" onclick="saveRoute('${r.id}')">Сохранить</button> <button class="btn small danger" onclick="deleteRoute('${r.id}')">Удалить</button></div>`).join("")}</div>
 <div class="grid" style="margin-top:10px"><select id="routeFrom">${state.rooms.map(r=>`<option value="${r.id}">${esc(roomLabel(r.id))}</option>`).join("")}</select><select id="routeTo">${state.rooms.map(r=>`<option value="${r.id}">${esc(roomLabel(r.id))}</option>`).join("")}</select></div><textarea id="newSteps" placeholder="Каждый шаг с новой строки"></textarea><button class="btn" onclick="addRoute()">＋ Создать маршрут</button></div>
 <div class="card" style="margin-top:18px"><h3>📱 QR-коды</h3><p class="muted">QR ведёт на текущий сайт с параметром start. После публикации в интернете QR можно сканировать телефоном.</p><button class="btn" onclick="addQR()">＋ Создать QR для кабинета</button><div class="list" style="margin-top:10px">${state.points.map(p=>`<div class="item"><b>${esc(p.name)}</b><div class="muted">${esc(p.url)}</div><button class="btn small danger" onclick="deleteQR('${p.id}')">Удалить</button></div>`).join("")}</div></div>
 <div class="card" style="margin-top:18px"><h3>🤖 Автоматический поиск кабинетов на схеме</h3><p class="muted">Загрузите план. OCR попробует распознать номера кабинетов и сохранить их координаты. Для сложных схем результат нужно проверить вручную.</p><button class="btn" onclick="autoDetectRooms()">🔎 Распознать кабинеты на текущем плане</button><div id="ocrStatus" class="notice hidden"></div></div>
 <div class="card" style="margin-top:18px"><h3>💾 Облако и резервная копия</h3><p class="muted">Все изменения сохраняются в Supabase и доступны с других устройств, если они открывают тот же опубликованный сайт.</p><button class="btn secondary" onclick="exportData()">Экспорт JSON</button> <label style="display:inline-block"><span class="btn secondary">Импорт JSON<input type="file" accept="application/json" style="display:none" onchange="importData(this)"></span></label></div>`;
}
function roomLabel(id){const r=state.rooms.find(x=>x.id===id);return r?`${r.number} (${floorName(r.floor)})`:"—"}
async function saveDesign(){state.settings.title=setTitle.value;state.settings.school=setSchool.value;state.settings.hero=setHero.value;state.settings.heroText=setHeroText.value;state.settings.style=setStyle.value;state.settings.accent=setAccent.value;state.settings.radius=+setRadius.value;const s=styles.find(x=>x[0]===state.settings.style);if(s){state.settings.accent=s[2];state.settings.bg=s[3]}await save();render()}
async function uploadPhoto(i){const f=i.files[0];if(!f)return;state.settings.photo=await dataUrl(f);await save();render()}
async function uploadPlan(id,i){const f=i.files[0];if(!f)return;state.floors.find(x=>x.id===id).plan=await dataUrl(f);await save();render()}
function dataUrl(f){return new Promise((res,rej)=>{const r=new FileReader();r.onload=()=>res(r.result);r.onerror=rej;r.readAsDataURL(f)})}
async function addFloor(){state.floors.push({id:crypto.randomUUID(),name:`${state.floors.length+1} этаж`,plan:""});await save();render()}
async function deleteFloor(id){if(state.floors.length<=1)return alert("Должен остаться хотя бы один этаж.");if(!confirm("Удалить этаж вместе с кабинетами?"))return;state.floors=state.floors.filter(f=>f.id!==id);state.rooms=state.rooms.filter(r=>r.floor!==id);currentFloor=state.floors[0].id;await save();render()}
async function renameFloor(id,v){state.floors.find(f=>f.id===id).name=v;await save();render()}
async function removePlan(id){state.floors.find(f=>f.id===id).plan="";await save();render()}
async function addRoom(){const floor=state.floors[0].id;state.rooms.push({id:crypto.randomUUID(),number:"Новый",name:"",floor,x:50,y:50});await save();render()}
async function deleteRoom(id){state.rooms=state.rooms.filter(r=>r.id!==id);state.routes=state.routes.filter(r=>r.from!==id&&r.to!==id);await save();render()}
async function editRoom(id,k,v){const r=state.rooms.find(x=>x.id===id);r[k]=(k==="x"||k==="y")?(v===""?null:+v):v;await save();render()}
async function addRoute(){const from=routeFrom.value,to=routeTo.value;if(from===to)return alert("Старт и финиш должны отличаться.");const steps=newSteps.value.split(/\n+/).map(x=>x.trim()).filter(Boolean);if(!steps.length)return alert("Введите шаги.");state.routes.push({id:crypto.randomUUID(),from,to,steps});await save();render()}
async function saveRoute(id){const r=state.routes.find(x=>x.id===id);r.steps=document.getElementById("steps-"+id).value.split(/\n+/).map(x=>x.trim()).filter(Boolean);await save();render()}
async function deleteRoute(id){state.routes=state.routes.filter(r=>r.id!==id);await save();render()}
async function addQR(){const r=state.rooms[0];if(!r)return alert("Сначала создайте кабинет.");const base=location.href.split("?")[0];const url=base+"?start="+encodeURIComponent(r.id);state.points.push({id:crypto.randomUUID(),name:`Старт: ${r.number}`,url});await save();render()}
async function deleteQR(id){state.points=state.points.filter(x=>x.id!==id);await save();render()}
function exportData(){const a=document.createElement("a");a.href=URL.createObjectURL(new Blob([JSON.stringify(state,null,2)],{type:"application/json"}));a.download="school-navigator-backup.json";a.click()}
async function importData(i){const f=i.files[0];if(!f)return;try{const d=JSON.parse(await f.text());if(!d.floors||!d.rooms)throw Error("Неверный файл");state=d;await save();render()}catch(e){alert("Не удалось импортировать: "+e.message)}}
async function autoDetectRooms(){
 const f=state.floors.find(x=>x.id===currentFloor);if(!f?.plan)return alert("Сначала загрузите схему текущего этажа.");
 const st=document.getElementById("ocrStatus");st.className="notice";st.textContent="Распознаю схему… это может занять несколько минут.";
 try{
  const result=await Tesseract.recognize(f.plan,"rus+eng",{logger:m=>{if(m.status)st.textContent=`OCR: ${m.status} ${m.progress?Math.round(m.progress*100):""}%`}});
  const words=result.data.words||[];let found=0;
  for(const w of words){
   const t=(w.text||"").trim();if(!/^\d{2,4}[А-ЯA-Za-z]?$/.test(t))continue;
   if(state.rooms.some(r=>r.floor===currentFloor&&r.number.toLowerCase()===t.toLowerCase()))continue;
   const bb=w.bbox;state.rooms.push({id:crypto.randomUUID(),number:t,name:"",floor:currentFloor,x:(bb.x0+bb.x1)/2/result.data.image.width*100,y:(bb.y0+bb.y1)/2/result.data.image.height*100});found++;
  }
  await save();st.className="notice ok";st.textContent=`Готово. Найдено новых кабинетов: ${found}. Проверьте номера и координаты в списке кабинетов.`;
  render();
 }catch(e){st.textContent="Ошибка OCR: "+e.message}
}
function applyStartParam(){const id=new URLSearchParams(location.search).get("start");if(id&&state.rooms.some(r=>r.id===id)){document.getElementById("start").value=id}}
load().then(()=>setTimeout(applyStartParam,200));
</script>
</body></html>
