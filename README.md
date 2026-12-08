[index.html](https://github.com/user-attachments/files/36029577/index.html)
<!doctype html>
<html lang="ru">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<meta name="theme-color" content="#111827">
<title>Школьный навигатор</title>
<style>
:root{--accent:#5b7cfa;--bg:#0b1020;--card:#111827;--card2:#172033;--text:#f7f8fb;--muted:#a9b2c5;--line:#263247;--radius:18px}
*{box-sizing:border-box}body{margin:0;font-family:Inter,system-ui,-apple-system,Segoe UI,Roboto,Arial,sans-serif;background:linear-gradient(180deg,#0b1020,#0e1424);color:var(--text);min-height:100vh}
button,input,select,textarea{font:inherit}button{cursor:pointer}
a{color:inherit}.wrap{max-width:1180px;margin:auto;padding:20px}
header{display:flex;gap:16px;align-items:center;justify-content:space-between;margin-bottom:18px}
.brand{display:flex;gap:12px;align-items:center}.logo{width:48px;height:48px;border-radius:14px;object-fit:cover;background:#202a3d;display:grid;place-items:center;font-size:23px}
h1,h2,h3{margin:0 0 8px}.sub{color:var(--muted);font-size:14px}
.btn{border:1px solid var(--line);background:#151e30;color:var(--text);padding:11px 15px;border-radius:12px}.btn.primary{background:var(--accent);border-color:transparent}.btn.danger{background:#5b1d2b}.btn:disabled{opacity:.5;cursor:not-allowed}
.hero{background:linear-gradient(135deg,#16213a,#111827);border:1px solid var(--line);border-radius:calc(var(--radius) + 4px);padding:24px;display:grid;grid-template-columns:1.5fr .8fr;gap:20px;align-items:center;overflow:hidden}
.hero img{width:100%;height:220px;object-fit:cover;border-radius:16px;border:1px solid var(--line)}
.grid{display:grid;grid-template-columns:1.2fr .8fr;gap:18px;margin-top:18px}.card{background:rgba(17,24,39,.92);border:1px solid var(--line);border-radius:var(--radius);padding:18px}
.tabs{display:flex;gap:8px;overflow:auto;padding-bottom:5px}.tab{white-space:nowrap}.tab.active{background:var(--accent);border-color:transparent}
.plan{min-height:380px;background:#0a0f1b;border:1px dashed #34425b;border-radius:16px;display:grid;place-items:center;overflow:hidden}.plan img{max-width:100%;max-height:620px;display:block}.empty{color:var(--muted);text-align:center;padding:35px}
.roomlist{display:grid;grid-template-columns:repeat(auto-fill,minmax(150px,1fr));gap:10px;margin-top:12px}.room{background:#141d2d;border:1px solid var(--line);padding:13px;border-radius:14px;text-align:left}.room b{display:block;font-size:18px}.route{white-space:pre-line;background:#0a0f1b;border-radius:14px;border:1px solid var(--line);padding:16px;min-height:100px}
label{display:block;font-size:13px;color:var(--muted);margin:10px 0 6px}input,select,textarea{width:100%;background:#0d1524;border:1px solid var(--line);color:var(--text);padding:11px 12px;border-radius:11px;outline:none}textarea{min-height:90px;resize:vertical}
.row{display:grid;grid-template-columns:1fr 1fr;gap:10px}.actions{display:flex;gap:8px;flex-wrap:wrap;margin-top:12px}
.admin{margin-top:18px}.admin-grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:14px}.item{padding:12px;background:#0e1625;border:1px solid var(--line);border-radius:14px;margin-top:8px}
.small{font-size:12px;color:var(--muted)}.status{margin-top:10px;padding:10px 12px;border-radius:10px;background:#111b2c;color:#b9c4d9}.ok{color:#8ce3ae}.err{color:#ff9da8}
.hidden{display:none!important}.modal{position:fixed;inset:0;background:#0009;display:grid;place-items:center;padding:18px;z-index:20}.modalbox{max-width:480px;width:100%;background:#111827;border:1px solid var(--line);border-radius:20px;padding:20px;box-shadow:0 20px 70px #0008}
footer{padding:28px 0;color:#7f8ba3;text-align:center;font-size:12px}
@media(max-width:850px){.hero,.grid{grid-template-columns:1fr}.hero img{height:180px}.admin-grid{grid-template-columns:1fr}.wrap{padding:12px}.card{padding:14px}.plan{min-height:280px}.row{grid-template-columns:1fr}}
</style>
</head>
<body>
<div class="wrap">
<header>
  <div class="brand"><div class="logo" id="logo">🏫</div><div><h1 id="siteTitle">Школьный навигатор</h1><div class="sub" id="schoolName">Навигация по школе</div></div></div>
  <button class="btn" id="adminBtn">Администратор</button>
</header>

<section class="hero">
  <div><h2 id="heroTitle">Найди нужный кабинет быстро</h2><p class="sub">Выбери этаж, кабинет и построй маршрут от выбранной точки.</p>
    <div class="actions"><button class="btn primary" onclick="scrollTo({top:document.getElementById('navigator').offsetTop-10,behavior:'smooth'})">Открыть навигатор</button></div>
  </div>
  <img id="schoolPhoto" class="hidden" alt="Фото школы">
</section>

<section id="navigator" class="grid">
  <div class="card">
    <h2>План школы</h2>
    <div class="tabs" id="floorTabs"></div>
    <div class="plan" id="plan"><div class="empty">Добавь план этажа в админ-панели.</div></div>
    <h3 style="margin-top:18px">Кабинеты</h3>
    <div class="roomlist" id="roomList"></div>
  </div>
  <div class="card">
    <h2>Маршрут</h2>
    <label>Откуда</label><select id="start"></select>
    <label>Куда</label><select id="dest"></select>
    <div class="actions"><button class="btn primary" id="routeBtn">Построить маршрут</button></div>
    <div class="route" id="routeBox" style="margin-top:12px">Выбери начало и кабинет назначения.</div>
  </div>
</section>

<section class="card admin hidden" id="adminPanel">
  <div style="display:flex;justify-content:space-between;gap:10px;align-items:center"><div><h2>Панель администратора</h2><div class="small">Изменения сохраняются в облаке и видны на других устройствах.</div></div><button class="btn" id="logoutBtn">Выйти</button></div>
  <div class="status" id="cloudStatus">Подключение...</div>

  <div class="admin-grid" style="margin-top:14px">
    <div class="card">
      <h3>Оформление</h3>
      <label>Название сайта</label><input id="cfgTitle">
      <label>Название школы</label><input id="cfgSchool">
      <label>Заголовок</label><input id="cfgHero">
      <div class="row"><div><label>Цвет</label><input type="color" id="cfgAccent"></div><div><label>Радиус</label><input type="number" id="cfgRadius" min="8" max="32"></div></div>
      <label>Фото школы</label><input type="file" id="photoFile" accept="image/*">
      <div class="actions"><button class="btn primary" id="saveDesign">Сохранить оформление</button><button class="btn danger" id="removePhoto">Удалить фото</button></div>
    </div>

    <div class="card">
      <h3>Этажи</h3>
      <div class="row"><input id="newFloorName" placeholder="Например: 4 этаж"><button class="btn primary" id="addFloor">Добавить этаж</button></div>
      <div id="floorAdminList"></div>
    </div>

    <div class="card">
      <h3>Кабинеты</h3>
      <div class="row"><input id="roomNumber" placeholder="101"><input id="roomName" placeholder="Математика"></div>
      <label>Этаж</label><select id="roomFloor"></select>
      <label>Маршрут из этой точки / дополнительные шаги</label><textarea id="roomSteps" placeholder="Иди к лестнице → поднимись на 2 этаж → поверни направо"></textarea>
      <div class="actions"><button class="btn primary" id="addRoom">Добавить кабинет</button></div>
      <div id="roomAdminList"></div>
    </div>

    <div class="card">
      <h3>Резервная копия</h3>
      <p class="small">Можно скачать настройки JSON. Это полезно перед большими изменениями.</p>
      <div class="actions"><button class="btn" id="exportBtn">Скачать резервную копию</button><input type="file" id="importFile" accept=".json,application/json"><button class="btn primary" id="importBtn">Импортировать</button></div>
    </div>
  </div>
</section>
<footer>Школьный навигатор • облачное сохранение</footer>
</div>

<div class="modal hidden" id="loginModal"><div class="modalbox">
<h2>Вход администратора</h2><p class="sub">Используется аккаунт Supabase. Пароль больше не хранится в HTML сайта.</p>
<label>Email администратора</label><input id="loginEmail" type="email" autocomplete="username">
<label>Пароль</label><input id="loginPassword" type="password" autocomplete="current-password">
<div class="actions"><button class="btn primary" id="loginBtn">Войти</button><button class="btn" id="closeLogin">Отмена</button></div>
<div class="status" id="loginStatus"></div>
</div></div>

<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
<script>
/*
  1) Open this file and replace SUPABASE_URL and SUPABASE_ANON_KEY with your project's
     Project URL and Publishable/Anon key.
  2) Run setup.sql in Supabase SQL Editor.
*/
const SUPABASE_URL = "https://mbrauloiokivlbscbkuk.supabase.co";
const SUPABASE_ANON_KEY = "sb_publishable_ks_8k4bLj934kwMpGZy53g_KYs9geRM";
const supa = (SUPABASE_URL.startsWith("http") && !SUPABASE_ANON_KEY.startsWith("PASTE_"))
  ? window.supabase.createClient(SUPABASE_URL, SUPABASE_ANON_KEY) : null;

const defaultState = {
  title:"Школьный навигатор", school:"Навигация по школе", hero:"Найди нужный кабинет быстро",
  accent:"#5b7cfa", radius:18, schoolPhoto:"",
  floors:[{id:"f1",name:"1 этаж",plan:""},{id:"f2",name:"2 этаж",plan:""},{id:"f3",name:"3 этаж",plan:""}],
  rooms:[
    {id:"r101",number:"101",name:"Кабинет",floor:"f1",steps:""},
    {id:"r201",number:"201",name:"Кабинет",floor:"f2",steps:""},
    {id:"r301",number:"301",name:"Кабинет",floor:"f3",steps:""}
  ]
};
let state = structuredClone(defaultState), currentFloor = null;

const $ = id => document.getElementById(id);
function esc(s){return String(s??"").replace(/[&<>"']/g,m=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#039;"}[m]))}
function applyStyle(){document.documentElement.style.setProperty("--accent",state.accent||"#5b7cfa");document.documentElement.style.setProperty("--radius",(state.radius||18)+"px");$("siteTitle").textContent=state.title||"Школьный навигатор";$("schoolName").textContent=state.school||"";$("heroTitle").textContent=state.hero||""; if(state.schoolPhoto){$("schoolPhoto").src=state.schoolPhoto;$("schoolPhoto").classList.remove("hidden")}else $("schoolPhoto").classList.add("hidden")}
function floorById(id){return state.floors.find(f=>f.id===id)}
function renderFloors(){
  if(!state.floors.length){$("floorTabs").innerHTML="";$("plan").innerHTML='<div class="empty">Добавь хотя бы один этаж в админ-панели.</div>';return}
  if(!currentFloor || !floorById(currentFloor)) currentFloor=state.floors[0].id;
  $("floorTabs").innerHTML=state.floors.map(f=>`<button class="btn tab ${f.id===currentFloor?'active':''}" onclick="selectFloor('${f.id}')">${esc(f.name)}</button>`).join("");
  const f=floorById(currentFloor);
  $("plan").innerHTML=f.plan?`<img src="${f.plan}" alt="${esc(f.name)}">`:'<div class="empty">Для этого этажа план ещё не загружен.</div>';
  const rooms=state.rooms.filter(r=>r.floor===currentFloor);
  $("roomList").innerHTML=rooms.length?rooms.map(r=>`<button class="room" onclick="chooseDest('${r.id}')"><b>${esc(r.number)}</b><span class="small">${esc(r.name)}</span></button>`).join(""):'<div class="empty">На этом этаже кабинетов пока нет.</div>';
}
window.selectFloor=id=>{currentFloor=id;renderFloors();renderSelects()}
window.chooseDest=id=>{$("dest").value=id;buildRoute()}
function renderSelects(){
  $("start").innerHTML='<option value="">Выберите начало</option>'+state.rooms.map(r=>`<option value="${r.id}">${esc(r.number)} — ${esc(r.name)}</option>`).join("");
  $("dest").innerHTML='<option value="">Выберите кабинет</option>'+state.rooms.map(r=>`<option value="${r.id}">${esc(r.number)} — ${esc(r.name)}</option>`).join("");
}
function buildRoute(){
  const s=state.rooms.find(r=>r.id===$("start").value), d=state.rooms.find(r=>r.id===$("dest").value);
  if(!d){$("routeBox").textContent="Выбери кабинет назначения.";return}
  const steps=[];
  if(s) steps.push(`Старт: кабинет ${s.number}.`);
  if(s && s.floor!==d.floor) steps.push(`Перейди с этажа «${floorById(s.floor)?.name||s.floor}» на «${floorById(d.floor)?.name||d.floor}».`);
  if(d.steps) steps.push(d.steps);
  steps.push(`Пункт назначения: кабинет ${d.number}${d.name?` — ${d.name}`:""}.`);
  $("routeBox").textContent=steps.join("\n");
}
$("routeBtn").onclick=buildRoute;

function fillAdmin(){
  $("cfgTitle").value=state.title||"";$("cfgSchool").value=state.school||"";$("cfgHero").value=state.hero||"";$("cfgAccent").value=state.accent||"#5b7cfa";$("cfgRadius").value=state.radius||18;
  $("floorAdminList").innerHTML=state.floors.map(f=>`<div class="item"><b>${esc(f.name)}</b><div class="actions"><input type="file" accept="image/*" onchange="uploadPlan('${f.id}',this.files[0])"><button class="btn danger" onclick="deleteFloor('${f.id}')">Удалить этаж</button></div><div class="small">${f.plan?"План загружен":"Плана нет"}</div></div>`).join("");
  $("roomFloor").innerHTML=state.floors.map(f=>`<option value="${f.id}">${esc(f.name)}</option>`).join("");
  $("roomAdminList").innerHTML=state.rooms.map(r=>`<div class="item"><b>${esc(r.number)} — ${esc(r.name)}</b><div class="small">${esc(floorById(r.floor)?.name||"")}</div><div class="actions"><button class="btn" onclick="editRoom('${r.id}')">Изменить</button><button class="btn danger" onclick="deleteRoom('${r.id}')">Удалить</button></div></div>`).join("");
}
async function saveCloud(){
  if(!supa) throw new Error("Сначала укажи SUPABASE_URL и SUPABASE_ANON_KEY в index.html.");
  const {data:{user}}=await supa.auth.getUser(); if(!user) throw new Error("Нужно войти как администратор.");
  const {error}=await supa.from("site_state").upsert({id:true,data:state});
  if(error) throw error;
  $("cloudStatus").innerHTML='<span class="ok">✓ Сохранено в облако</span>';
}
async function loadCloud(){
  if(!supa){$("cloudStatus").innerHTML='<span class="err">Supabase ещё не подключён. Выполни настройку из README.</span>';return}
  const {data,error}=await supa.from("site_state").select("data").eq("id",true).maybeSingle();
  if(error){$("cloudStatus").innerHTML='<span class="err">'+esc(error.message)+'</span>';return}
  if(data?.data) state={...structuredClone(defaultState),...data.data};
  applyStyle();renderFloors();renderSelects();
  $("cloudStatus").innerHTML='<span class="ok">✓ Данные загружены из облака</span>';
}
$("saveDesign").onclick=async()=>{
  state.title=$("cfgTitle").value.trim();state.school=$("cfgSchool").value.trim();state.hero=$("cfgHero").value.trim();state.accent=$("cfgAccent").value;state.radius=Number($("cfgRadius").value)||18;
  const file=$("photoFile").files[0];
  if(file) state.schoolPhoto=await uploadImage(file,"school");
  applyStyle();renderFloors();await saveCloud();fillAdmin();
};
async function uploadImage(file,folder){
  if(!supa) throw new Error("Supabase не подключён");
  if(file.size>6*1024*1024) throw new Error("Файл больше 6 МБ. Для обычной загрузки лучше использовать изображение до 6 МБ.");
  const ext=(file.name.split(".").pop()||"jpg").toLowerCase().replace(/[^a-z0-9]/g,"")||"jpg";
  const path=`${folder}/${crypto.randomUUID()}.${ext}`;
  const {error}=await supa.storage.from("site-assets").upload(path,file,{upsert:false,contentType:file.type||"image/jpeg"});
  if(error) throw error;
  return supa.storage.from("site-assets").getPublicUrl(path).data.publicUrl;
}
window.uploadPlan=async(floorId,file)=>{
  if(!file)return;
  try{const url=await uploadImage(file,"plans");state.floors.find(f=>f.id===floorId).plan=url;await saveCloud();renderFloors();fillAdmin()}catch(e){alert(e.message)}
};
$("removePhoto").onclick=async()=>{state.schoolPhoto="";applyStyle();await saveCloud();fillAdmin()};
$("addFloor").onclick=async()=>{const name=$("newFloorName").value.trim()||`Этаж ${state.floors.length+1}`;state.floors.push({id:"f"+crypto.randomUUID(),name,plan:""});$("newFloorName").value="";await saveCloud();renderFloors();fillAdmin()};
window.deleteFloor=async id=>{if(state.floors.length<=1)return alert("Нельзя удалить последний этаж.");if(!confirm("Удалить этаж и кабинеты на нём?"))return;state.floors=state.floors.filter(f=>f.id!==id);state.rooms=state.rooms.filter(r=>r.floor!==id);await saveCloud();currentFloor=state.floors[0].id;renderFloors();renderSelects();fillAdmin()};
$("addRoom").onclick=async()=>{const number=$("roomNumber").value.trim();if(!number)return alert("Укажи номер кабинета.");state.rooms.push({id:"r"+crypto.randomUUID(),number,name:$("roomName").value.trim()||"Кабинет",floor:$("roomFloor").value,steps:$("roomSteps").value.trim()});$("roomNumber").value="";$("roomName").value="";$("roomSteps").value="";await saveCloud();renderFloors();renderSelects();fillAdmin()};
window.deleteRoom=async id=>{if(!confirm("Удалить кабинет?"))return;state.rooms=state.rooms.filter(r=>r.id!==id);await saveCloud();renderFloors();renderSelects();fillAdmin()};
window.editRoom=async id=>{const r=state.rooms.find(x=>x.id===id);if(!r)return;const n=prompt("Номер кабинета",r.number);if(n===null)return;const nm=prompt("Название",r.name);if(nm===null)return;const st=prompt("Маршрут/шаги",r.steps||"");if(st===null)return;r.number=n.trim()||r.number;r.name=nm.trim()||r.name;r.steps=st.trim();await saveCloud();renderFloors();renderSelects();fillAdmin()};
$("exportBtn").onclick=()=>{const blob=new Blob([JSON.stringify(state,null,2)],{type:"application/json"});const a=document.createElement("a");a.href=URL.createObjectURL(blob);a.download="school-navigator-backup.json";a.click();URL.revokeObjectURL(a.href)};
$("importBtn").onclick=async()=>{const file=$("importFile").files[0];if(!file)return alert("Выбери JSON-файл.");try{const x=JSON.parse(await file.text());if(!Array.isArray(x.floors)||!Array.isArray(x.rooms))throw new Error("Неверный файл.");state={...structuredClone(defaultState),...x};await saveCloud();applyStyle();renderFloors();renderSelects();fillAdmin();alert("Импорт завершён.")}catch(e){alert(e.message)}};

$("adminBtn").onclick=()=>{$("loginModal").classList.remove("hidden");$("loginStatus").textContent=""};
$("closeLogin").onclick=()=>$("loginModal").classList.add("hidden");
$("loginBtn").onclick=async()=>{
  if(!supa){$("loginStatus").innerHTML='<span class="err">Supabase ещё не подключён. Сначала выполни настройку.</span>';return}
  $("loginStatus").textContent="Вход...";
  const {error}=await supa.auth.signInWithPassword({email:$("loginEmail").value.trim(),password:$("loginPassword").value});
  if(error){$("loginStatus").innerHTML='<span class="err">'+esc(error.message)+'</span>';return}
  $("loginModal").classList.add("hidden");$("adminPanel").classList.remove("hidden");fillAdmin();await loadCloud();
};
$("logoutBtn").onclick=async()=>{await supa.auth.signOut();$("adminPanel").classList.add("hidden")};

(async()=>{applyStyle();await loadCloud();renderFloors();renderSelects()})();
</script>
</body>
</html>
