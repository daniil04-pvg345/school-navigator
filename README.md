[index.html](https://github.com/user-attachments/files/36037584/index.html)
<!doctype html>
<html lang="ru">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Школьный навигатор</title>
<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
<style>
*{box-sizing:border-box}body{margin:0;font-family:Arial,sans-serif;background:#f4f6fb;color:#172033}
header{background:#fff;padding:18px 22px;display:flex;gap:14px;align-items:center;justify-content:space-between;box-shadow:0 2px 10px #0001;position:sticky;top:0;z-index:5}
h1{font-size:22px;margin:0}.wrap{max-width:1100px;margin:24px auto;padding:0 16px}.card{background:#fff;border-radius:16px;padding:20px;margin-bottom:16px;box-shadow:0 3px 14px #0000000d}
button,input,select,textarea{font:inherit}button{border:0;border-radius:10px;padding:11px 15px;cursor:pointer;background:#315efb;color:#fff}button.secondary{background:#e9edf7;color:#172033}button.danger{background:#d83b4f}
input,select,textarea{width:100%;padding:11px;border:1px solid #d5daea;border-radius:10px;background:#fff}.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(240px,1fr));gap:14px}.row{display:flex;gap:10px;align-items:center;flex-wrap:wrap}.muted{color:#69738a}.status{padding:10px 12px;border-radius:10px;background:#fff3cd;color:#705b00;margin-bottom:15px}.ok{background:#dff7e7;color:#146b35}.err{background:#ffe3e6;color:#9a1f2c}.hidden{display:none}.plan{position:relative;overflow:auto;border:1px solid #dce1ec;border-radius:12px;background:#f8f9fc;min-height:300px}.plan img{display:block;max-width:100%;height:auto}.room-dot{position:absolute;transform:translate(-50%,-50%);background:#315efb;color:#fff;border-radius:50%;width:30px;height:30px;display:flex;align-items:center;justify-content:center;font-size:10px;border:2px solid #fff}.route-line{position:absolute;height:4px;background:#e33b55;transform-origin:left center;z-index:2}.small{font-size:13px}.list{display:grid;gap:8px}.item{padding:12px;border:1px solid #e1e5ef;border-radius:10px}.tabs{display:flex;gap:8px;flex-wrap:wrap;margin-bottom:15px}
</style>
</head>
<body>
<header><h1 id="siteTitle">Школьный навигатор</h1><div class="row"><button onclick="showAdmin()">Администратор</button></div></header>
<div class="wrap">
<div id="status" class="status">Подключение к облачным данным…</div>

<section id="public" class="card">
<h2>Маршрут по школе</h2>
<div class="grid">
<div><label>Откуда</label><select id="start"></select></div>
<div><label>Куда</label><select id="dest"></select></div>
</div>
<br><button onclick="buildRoute()">Построить маршрут</button>
<div id="routeResult" style="margin-top:16px"></div>
</section>

<section id="admin" class="card hidden">
<div class="row" style="justify-content:space-between"><h2>Панель администратора</h2><button class="secondary" onclick="hideAdmin()">Закрыть</button></div>
<div class="tabs">
<button onclick="tab('settings')">Настройки</button><button onclick="tab('floors')">Этажи</button>
<button onclick="tab('rooms')">Кабинеты</button><button onclick="tab('routes')">Маршруты</button>
<button onclick="tab('qr')">QR-точки</button><button onclick="tab('data')">Данные</button>
</div>
<div id="tab-settings"></div><div id="tab-floors" class="hidden"></div><div id="tab-rooms" class="hidden"></div>
<div id="tab-routes" class="hidden"></div><div id="tab-qr" class="hidden"></div><div id="tab-data" class="hidden"></div>
</section>
</div>

<script>
const SUPABASE_URL="https://mbrauloiokivlbscbkuk.supabase.co";
const SUPABASE_KEY="sb_publishable_ks_8k4bLj934kwMpGZy53g_KYs9geRM";
const sb=supabase.createClient(SUPABASE_URL,SUPABASE_KEY);
const ADMIN_PASSWORD="969704";
let state={settings:{title:"Школьный навигатор",school:"",style:"1"},floors:[],rooms:[],routes:[],points:[]};

const $=id=>document.getElementById(id);
function esc(v){return String(v??"").replace(/[&<>"']/g,m=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[m]))}
function setStatus(msg,cls=""){ $("status").className="status "+cls; $("status").textContent=msg; }

async function loadCloud(){
  setStatus("Подключение к облачным данным…");
  try{
    const {data,error}=await sb.from("school_data").select("*").eq("id",1).maybeSingle();
    if(error) throw error;
    if(data){
      state={settings:data.settings||state.settings,floors:data.floors||[],rooms:data.rooms||[],routes:data.routes||[],points:data.points||[]};
    }
    $("siteTitle").textContent=state.settings.title||"Школьный навигатор";
    setStatus("Облачные данные подключены ✓","ok");
    refreshPublic();
  }catch(e){
    console.error(e);
    setStatus("Ошибка подключения: "+(e.message||e.details||e.hint||e.code||"неизвестная ошибка"),"err");
  }
}
async function saveCloud(){
  const payload={id:1,settings:state.settings,floors:state.floors,rooms:state.rooms,routes:state.routes,points:state.points,updated_at:new Date().toISOString()};
  const {error}=await sb.from("school_data").upsert(payload,{onConflict:"id"});
  if(error){setStatus("Ошибка сохранения: "+(error.message||error.details||error.code),"err");throw error}
  setStatus("Изменения сохранены в облаке ✓","ok");
  refreshPublic();
}
function refreshPublic(){
  $("siteTitle").textContent=state.settings.title||"Школьный навигатор";
  const opts=state.rooms.map(r=>`<option value="${esc(r.id)}">${esc(r.name)}${r.floorId?" — "+esc((state.floors.find(f=>f.id===r.floorId)||{}).name||""):""}</option>`).join("");
  $("start").innerHTML='<option value="">Выберите кабинет</option>'+opts;
  $("dest").innerHTML='<option value="">Выберите кабинет</option>'+opts;
}
function showAdmin(){
  const p=prompt("Пароль администратора:");
  if(p!==ADMIN_PASSWORD){alert("Неверный пароль");return}
  $("admin").classList.remove("hidden");tab("settings");
}
function hideAdmin(){$("admin").classList.add("hidden")}
function tab(name){
  ["settings","floors","rooms","routes","qr","data"].forEach(x=>$("tab-"+x).classList.toggle("hidden",x!==name));
  renderAdmin(name);
}
function renderAdmin(name){
 if(name==="settings")$("tab-settings").innerHTML=`
 <h3>Основные настройки</h3><div class="grid">
 <div><label>Название сайта</label><input id="setTitle" value="${esc(state.settings.title)}"></div>
 <div><label>Название школы</label><input id="setSchool" value="${esc(state.settings.school)}"></div>
 </div><br><button onclick="saveSettings()">Сохранить</button>`;
 if(name==="floors")$("tab-floors").innerHTML=`
 <h3>Этажи</h3><div class="row"><input id="newFloor" placeholder="Например: 1 этаж"><button onclick="addFloor()">Добавить этаж</button></div><br>
 <div class="list">${state.floors.map(f=>`<div class="item"><b>${esc(f.name)}</b> <button class="danger" onclick="delFloor('${f.id}')">Удалить</button></div>`).join("")||'<span class="muted">Этажей пока нет.</span>'}</div>`;
 if(name==="rooms")$("tab-rooms").innerHTML=`
 <h3>Кабинеты</h3><div class="grid">
 <div><input id="roomName" placeholder="Номер кабинета"></div>
 <div><select id="roomFloor"><option value="">Без этажа</option>${state.floors.map(f=>`<option value="${f.id}">${esc(f.name)}</option>`).join("")}</select></div>
 </div><br><button onclick="addRoom()">Добавить кабинет</button><br><br>
 <div class="list">${state.rooms.map(r=>`<div class="item"><b>${esc(r.name)}</b> — ${esc((state.floors.find(f=>f.id===r.floorId)||{}).name||"без этажа")} <button class="danger" onclick="delRoom('${r.id}')">Удалить</button></div>`).join("")||'<span class="muted">Кабинетов пока нет.</span>'}</div>`;
 if(name==="routes")$("tab-routes").innerHTML=`
 <h3>Маршруты</h3><p class="muted">Можно задать маршрут вручную: от кабинета → до кабинета → текст инструкции.</p>
 <div class="grid"><select id="routeA">${roomOptions()}</select><select id="routeB">${roomOptions()}</select></div><br>
 <textarea id="routeText" placeholder="Например: выйдите из кабинета, поверните направо, идите до лестницы..."></textarea><br><br>
 <button onclick="addRoute()">Добавить маршрут</button><br><br>
 <div class="list">${state.routes.map((r,i)=>`<div class="item"><b>${esc(roomName(r.from))} → ${esc(roomName(r.to))}</b><br>${esc(r.text)}<br><button class="danger" onclick="delRoute(${i})">Удалить</button></div>`).join("")||'<span class="muted">Маршрутов пока нет.</span>'}</div>`;
 if(name==="qr")$("tab-qr").innerHTML=`
 <h3>QR-точки</h3><p class="muted">После публикации сайта QR ведёт на страницу с выбранной стартовой точкой.</p>
 <div class="grid"><input id="qrName" placeholder="Название точки"><select id="qrRoom">${roomOptions()}</select></div><br>
 <button onclick="addQR()">Создать точку</button><br><br>
 <div class="list">${state.points.map(p=>`<div class="item"><b>${esc(p.name)}</b> — ${esc(roomName(p.roomId))}<br><span class="small">${esc(location.href.split("?")[0])}?start=${encodeURIComponent(p.roomId)}</span></div>`).join("")||'<span class="muted">QR-точек пока нет.</span>'}</div>`;
 if(name==="data")$("tab-data").innerHTML=`
 <h3>Данные</h3><button onclick="loadCloud()">Проверить соединение</button>
 <button class="secondary" onclick="downloadData()">Экспорт JSON</button>
 <br><br><textarea id="importBox" rows="8" placeholder="Вставьте JSON для импорта"></textarea><br><button onclick="importData()">Импортировать</button>`;
}
function roomOptions(){return state.rooms.map(r=>`<option value="${r.id}">${esc(r.name)}</option>`).join("")||'<option value="">Нет кабинетов</option>'}
function roomName(id){return (state.rooms.find(r=>r.id===id)||{}).name||id||""}
async function saveSettings(){state.settings.title=$("setTitle").value.trim()||"Школьный навигатор";state.settings.school=$("setSchool").value.trim();await saveCloud();renderAdmin("settings")}
async function addFloor(){let n=$("newFloor").value.trim();if(!n)return;state.floors.push({id:crypto.randomUUID(),name:n});await saveCloud();renderAdmin("floors")}
async function delFloor(id){state.floors=state.floors.filter(f=>f.id!==id);state.rooms=state.rooms.map(r=>r.floorId===id?{...r,floorId:""}:r);await saveCloud();renderAdmin("floors")}
async function addRoom(){let n=$("roomName").value.trim();if(!n)return;state.rooms.push({id:crypto.randomUUID(),name:n,floorId:$("roomFloor").value,x:50,y:50});await saveCloud();renderAdmin("rooms")}
async function delRoom(id){state.rooms=state.rooms.filter(r=>r.id!==id);state.points=state.points.filter(p=>p.roomId!==id);await saveCloud();renderAdmin("rooms")}
async function addRoute(){let a=$("routeA").value,b=$("routeB").value,t=$("routeText").value.trim();if(!a||!b||!t)return alert("Заполни все поля");state.routes.push({from:a,to:b,text:t});await saveCloud();renderAdmin("routes")}
async function delRoute(i){state.routes.splice(i,1);await saveCloud();renderAdmin("routes")}
async function addQR(){let n=$("qrName").value.trim(),r=$("qrRoom").value;if(!n||!r)return;state.points.push({id:crypto.randomUUID(),name:n,roomId:r});await saveCloud();renderAdmin("qr")}
function downloadData(){const a=document.createElement("a");a.href=URL.createObjectURL(new Blob([JSON.stringify(state,null,2)],{type:"application/json"}));a.download="school-navigator-data.json";a.click()}
async function importData(){try{const x=JSON.parse($("importBox").value);state={settings:x.settings||{},floors:x.floors||[],rooms:x.rooms||[],routes:x.routes||[],points:x.points||[]};await saveCloud();alert("Импорт выполнен")}catch(e){alert("Ошибка JSON: "+e.message)}}
function buildRoute(){
 const a=$("start").value,b=$("dest").value;
 if(!a||!b)return alert("Выберите откуда и куда");
 if(a===b){$("routeResult").innerHTML="<b>Вы уже находитесь в этом кабинете.</b>";return}
 const manual=state.routes.find(r=>r.from===a&&r.to===b)||state.routes.find(r=>r.from===b&&r.to===a);
 if(manual){$("routeResult").innerHTML=`<div class="card"><h3>Маршрут</h3><p>${esc(manual.text)}</p></div>`;return}
 const ra=state.rooms.find(r=>r.id===a), rb=state.rooms.find(r=>r.id===b);
 if(ra&&rb&&ra.floorId&&ra.floorId===rb.floorId){
   $("routeResult").innerHTML=`<div class="card"><h3>Маршрут по ${esc((state.floors.find(f=>f.id===ra.floorId)||{}).name||"этажу")}</h3>
   <p>Пройдите от <b>${esc(ra.name)}</b> к <b>${esc(rb.name)}</b>. Для точного маршрута администратор может добавить ручную инструкцию.</p></div>`;
 }else $("routeResult").innerHTML=`<div class="card"><h3>Маршрут</h3><p>От <b>${esc(roomName(a))}</b> до <b>${esc(roomName(b))}</b>. Добавьте точную инструкцию в разделе «Маршруты» панели администратора.</p></div>`;
}
function applyStartFromURL(){const id=new URLSearchParams(location.search).get("start");if(id&&state.rooms.some(r=>r.id===id)){ $("start").value=id; }}
loadCloud().then(applyStartFromURL);
</script>
</body></html>
