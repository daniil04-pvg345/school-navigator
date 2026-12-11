<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0">
<title>Навигатор — Образовательный центр «Полёт»</title>
<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
<script src="https://cdn.jsdelivr.net/npm/qrcode@1.5.3/build/qrcode.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/tesseract.js@5/dist/tesseract.min.js"></script>
<style id="theme-vars">
:root{
  --bg:#f5f7fb; --panel:#ffffff; --text:#1a2233; --muted:#6b7590;
  --primary:#2563eb; --primary-2:#1e40af; --accent:#f59e0b;
  --border:#e2e8f0; --radius:14px; --shadow:0 6px 24px rgba(20,30,60,.08);
  --font:'Segoe UI',system-ui,-apple-system,Roboto,sans-serif;
  --header-grad:linear-gradient(135deg,#2563eb,#1e40af);
}
*{box-sizing:border-box}
html,body{margin:0;padding:0;background:var(--bg);color:var(--text);font-family:var(--font);min-height:100%}
header{background:var(--header-grad);color:#fff;padding:14px 18px;display:flex;align-items:center;gap:12px;flex-wrap:wrap}
header h1{margin:0;font-size:18px;font-weight:700;flex:1;min-width:180px}
header .btn-ghost{background:rgba(255,255,255,.15);color:#fff;border:none;padding:8px 12px;border-radius:10px;cursor:pointer;font-size:14px}
header .btn-ghost:hover{background:rgba(255,255,255,.28)}
main{max-width:1200px;margin:0 auto;padding:16px}
.card{background:var(--panel);border:1px solid var(--border);border-radius:var(--radius);box-shadow:var(--shadow);padding:16px;margin-bottom:16px}
.card h2{margin:0 0 12px;font-size:16px}
.row{display:flex;gap:10px;flex-wrap:wrap;align-items:center}
.row>*{flex:0 0 auto}
.row .grow{flex:1 1 200px}
input,select,textarea,button{font-family:inherit;font-size:14px}
input,select,textarea{padding:9px 11px;border:1px solid var(--border);border-radius:10px;background:var(--panel);color:var(--text);width:100%}
input:focus,select:focus,textarea:focus{outline:2px solid var(--primary);outline-offset:0}
button{cursor:pointer;border:none;border-radius:10px;padding:9px 14px;background:var(--primary);color:#fff;font-weight:600}
button:hover{background:var(--primary-2)}
button.secondary{background:var(--panel);color:var(--text);border:1px solid var(--border)}
button.secondary:hover{background:var(--bg)}
button.danger{background:#dc2626}
button.danger:hover{background:#b91c1c}
button.accent{background:var(--accent);color:#1a2233}
.hint{color:var(--muted);font-size:12px}
.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(220px,1fr));gap:10px}
.list-item{display:flex;gap:8px;align-items:center;padding:8px;border:1px solid var(--border);border-radius:10px;background:var(--panel)}
.list-item .grow{flex:1 1 auto}
.tabs{display:flex;gap:6px;flex-wrap:wrap;margin-bottom:12px}
.tabs button{background:var(--panel);color:var(--text);border:1px solid var(--border)}
.tabs button.active{background:var(--primary);color:#fff;border-color:var(--primary)}
.map-wrap{position:relative;background:#eef2f9;border:1px solid var(--border);border-radius:var(--radius);overflow:hidden;min-height:200px}
.map-wrap img{display:block;width:100%;height:auto;user-select:none}
.map-wrap svg{position:absolute;inset:0;width:100%;height:100%;pointer-events:none}
.floor-tabs{display:flex;gap:6px;flex-wrap:wrap;margin-bottom:10px}
.floor-tabs button{background:var(--panel);color:var(--text);border:1px solid var(--border)}
.floor-tabs button.active{background:var(--primary);color:#fff}
.modal{position:fixed;inset:0;background:rgba(10,15,30,.55);display:none;align-items:center;justify-content:center;padding:16px;z-index:50}
.modal.open{display:flex}
.modal .box{background:var(--panel);border-radius:var(--radius);padding:20px;max-width:520px;width:100%;max-height:90vh;overflow:auto;box-shadow:0 20px 60px rgba(0,0,0,.3)}
.modal h3{margin:0 0 14px;font-size:16px}
.hidden{display:none !important}
.qr-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(150px,1fr));gap:12px}
.qr-item{text-align:center;border:1px solid var(--border);border-radius:12px;padding:10px}
.qr-item img{width:100%;max-width:140px;height:auto}
.qr-item .cap{font-size:12px;margin-top:6px;word-break:break-word}
.photo-preview{max-width:100%;border-radius:12px;border:1px solid var(--border);margin-top:8px}
.route-summary{background:var(--bg);border:1px dashed var(--border);border-radius:10px;padding:10px;margin-top:10px;font-size:14px}
kbd{background:var(--bg);border:1px solid var(--border);border-radius:6px;padding:1px 6px;font-size:12px}
@media (max-width:640px){
  header h1{font-size:15px}
  .card{padding:12px}
  .grid{grid-template-columns:1fr}
}
</style>
</head>
<body>

<header>
  <h1 id="siteTitle">Навигатор — Образовательный центр «Полёт»</h1>
  <button class="btn-ghost" onclick="goHome()">🏠 Карта</button>
  <button class="btn-ghost" onclick="openAdmin()">⚙️ Админ</button>
</header>

<main>

  <section id="view-home">
    <div class="card" id="schoolPhotoCard" style="display:none">
      <img id="schoolPhoto" class="photo-preview" alt="Фото школы">
    </div>

    <div class="card">
      <div class="row" style="margin-bottom:10px">
        <div class="grow">
          <input id="searchInput" placeholder="🔍 Введите номер кабинета, предмет или фамилию учителя…" autocomplete="off">
        </div>
        <button onclick="doSearch()">Найти</button>
      </div>
      <div id="searchResults" class="hint" style="margin-bottom:8px"></div>

      <div class="floor-tabs" id="floorTabs"></div>

      <div class="map-wrap" id="mapWrap">
        <img id="floorImg" alt="План этажа" style="display:none">
        <svg id="routeSvg" viewBox="0 0 1000 1000" preserveAspectRatio="none"></svg>
      </div>
      <div class="hint" style="margin-top:8px">
        Выберите кабинет в поиске — маршрут построится от точки входа (или от QR-кода).
      </div>
      <div id="routeSummary" class="route-summary hidden"></div>
    </div>
  </section>

  <section id="view-admin" class="hidden">
    <div class="card">
      <h2>Админ-панель</h2>
      <div class="tabs" id="adminTabs">
        <button data-tab="general" class="active">Общее</button>
        <button data-tab="floors">Этажи</button>
        <button data-tab="rooms">Кабинеты</button>
        <button data-tab="graph">Маршруты</button>
        <button data-tab="qr">QR-коды</button>
        <button data-tab="appearance">Внешний вид</button>
        <button data-tab="settings">Настройки</button>
      </div>

      <div data-panel="general">
        <div class="row" style="margin-bottom:10px">
          <div class="grow">
            <label class="hint">Название сайта</label>
            <input id="admSiteTitle">
          </div>
          <button onclick="saveSiteTitle()">Сохранить</button>
        </div>
        <div class="hint">Изменения сохраняются в облако и появятся на всех устройствах (если настроен Supabase).</div>
      </div>

      <div data-panel="floors" class="hidden">
        <div class="row" style="margin-bottom:10px">
          <div class="grow"><input id="newFloorName" placeholder="Название этажа, например «1 этаж»"></div>
          <button onclick="addFloor()">➕ Добавить этаж</button>
        </div>
        <div id="floorsList" class="grid"></div>
      </div>

      <div data-panel="rooms" class="hidden">
        <div class="row" style="margin-bottom:10px">
          <div class="grow"><input id="newRoomName" placeholder="Номер/название кабинета"></div>
          <div class="grow"><input id="newRoomSubject" placeholder="Предмет (необязательно)"></div>
          <div class="grow"><input id="newRoomTeacher" placeholder="Учитель (необязательно)"></div>
          <select id="newRoomFloor" style="flex:0 0 160px"></select>
          <button onclick="addRoom()">➕ Добавить</button>
        </div>
        <div class="row" style="margin-bottom:10px">
          <button class="secondary" onclick="ocrRecognize()">🤖 Распознать кабинеты на схеме (OCR)</button>
          <span class="hint">Работает для текущего выбранного этажа.</span>
        </div>
        <div id="roomsList" class="grid"></div>
      </div>

      <div data-panel="graph" class="hidden">
        <div class="hint" style="margin-bottom:8px">
          Координаты X/Y — в процентах от ширины/высоты картинки (0–100). Связи — между узлами. Лестницы с одинаковым именем соединяются между этажами автоматически.
        </div>
        <div class="row" style="margin-bottom:10px">
          <select id="graphFloor" style="flex:0 0 180px"></select>
          <div class="grow"><input id="nodeName" placeholder="Имя узла"></div>
          <input id="nodeX" placeholder="X %" style="flex:0 0 80px">
          <input id="nodeY" placeholder="Y %" style="flex:0 0 80px">
          <select id="nodeType" style="flex:0 0 160px">
            <option value="room">Кабинет</option>
            <option value="stairs">Лестница</option>
            <option value="entrance">Вход</option>
            <option value="other">Другое</option>
          </select>
          <button onclick="addNode()">➕ Узел</button>
        </div>
        <div id="nodesList" class="grid"></div>

        <h3 style="font-size:14px;margin:16px 0 8px">Связи между узлами</h3>
        <div class="row" style="margin-bottom:8px">
          <select id="edgeFrom" style="flex:1 1 180px"></select>
          <select id="edgeTo" style="flex:1 1 180px"></select>
          <button onclick="addEdge()">🔗 Связать</button>
        </div>
        <div id="edgesList" class="grid"></div>
        <div class="row" style="margin-top:12px">
          <button class="accent" onclick="autoBuildGraph()">⚡ Автосборка графа по кабинетам</button>
          <button class="danger" onclick="clearGraph()">🗑 Очистить граф</button>
        </div>
      </div>

      <div data-panel="qr" class="hidden">
        <div class="hint" style="margin-bottom:8px">QR ведёт на главную с параметром <kbd>?start=ID</kbd> — маршрут сразу строится от этой точки.</div>
        <div class="row" style="margin-bottom:10px">
          <select id="qrNode" style="flex:1 1 240px"></select>
          <button onclick="makeQr()">Сгенерировать QR</button>
          <button class="secondary" onclick="makeAllQr()">Сгенерировать все</button>
        </div>
        <div id="qrGrid" class="qr-grid"></div>
      </div>

      <div data-panel="appearance" class="hidden">
        <h3 style="font-size:14px;margin:0 0 8px">Тема оформления (10 вариантов)</h3>
        <div id="themesGrid" class="grid"></div>

        <h3 style="font-size:14px;margin:16px 0 8px">Фото школы</h3>
        <div class="row">
          <input type="file" id="photoInput" accept="image/*">
          <button class="secondary" onclick="removePhoto()">Удалить фото</button>
        </div>
        <img id="photoPreview" class="photo-preview hidden" alt="Превью">
      </div>

      <div data-panel="settings" class="hidden">
        <h3 style="font-size:14px;margin:0 0 8px">Пароль администратора</h3>
        <div class="row">
          <div class="grow"><input id="newPassword" type="password" placeholder="Новый пароль"></div>
          <button onclick="savePassword()">Сохранить пароль</button>
        </div>
        <div class="hint">По умолчанию: <kbd>admin</kbd>. Смените сразу.</div>

        <h3 style="font-size:14px;margin:16px 0 8px">Облако (Supabase)</h3>
        <div class="hint" id="cloudStatus">Проверка…</div>

        <h3 style="font-size:14px;margin:16px 0 8px">Сброс данных</h3>
        <button class="danger" onclick="resetAll()">🗑 Удалить все данные</button>
      </div>
    </div>
  </section>

</main>

<div class="modal" id="loginModal">
  <div class="box">
    <h3>Вход в админ-панель</h3>
    <input id="loginPass" type="password" placeholder="Пароль администратора" style="margin-bottom:10px">
    <div class="row">
      <button onclick="tryLogin()">Войти</button>
      <button class="secondary" onclick="closeModal('loginModal')">Отмена</button>
    </div>
    <div id="loginErr" class="hint" style="color:#dc2626;margin-top:8px"></div>
  </div>
</div>

<script>
/* ================== КОНФИГ ================== */
const SUPABASE_URL = "ВСТАВЬТЕ_СЮДА_URL";
const SUPABASE_KEY = "ВСТАВЬТЕ_СЮДА_ANON_KEY";

const DEFAULT_STATE = {
  siteTitle: "Навигатор — Образовательный центр «Полёт»",
  theme: "blue",
  photo: "",
  password: "admin",
  floors: [], rooms: [], nodes: [], edges: [],
  nextId: 1
};

let state = JSON.parse(JSON.stringify(DEFAULT_STATE));
let supabase = null;
let currentFloorId = null;
let activeStartNodeId = null;
let cloudReady = false;
let loggedIn = false;

const $  = s => document.querySelector(s);
const uid = () => "n" + (state.nextId++);
const esc = s => String(s??"").replace(/[&<>"']/g, c => ({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
const openModal = id => $("#"+id).classList.add("open");
const closeModal = id => $("#"+id).classList.remove("open");

const THEMES = {
  blue:   {name:"Синий (классика)", css:{bg:"#f5f7fb",panel:"#ffffff",text:"#1a2233",muted:"#6b7590",primary:"#2563eb","primary-2":"#1e40af",accent:"#f59e0b",border:"#e2e8f0",headerGrad:"linear-gradient(135deg,#2563eb,#1e40af)"}},
  green:  {name:"Зелёный (эко)",    css:{bg:"#f2faf6",panel:"#ffffff",text:"#132a1f",muted:"#5c7a6b",primary:"#059669","primary-2":"#047857",accent:"#f59e0b",border:"#d1e7dd",headerGrad:"linear-gradient(135deg,#059669,#065f46)"}},
  purple: {name:"Фиолетовый",       css:{bg:"#f7f4fb",panel:"#ffffff",text:"#241b33",muted:"#7a6b90",primary:"#7c3aed","primary-2":"#5b21b6",accent:"#ec4899",border:"#e5dff0",headerGrad:"linear-gradient(135deg,#7c3aed,#4c1d95)"}},
  orange: {name:"Оранжевый",        css:{bg:"#fff8f2",panel:"#ffffff",text:"#2b1b10",muted:"#8a6b58",primary:"#ea580c","primary-2":"#9a3412",accent:"#2563eb",border:"#f3e2d4",headerGrad:"linear-gradient(135deg,#ea580c,#9a3412)"}},
  dark:   {name:"Тёмная",           css:{bg:"#0f1424",panel:"#18203a",text:"#e7edf7",muted:"#93a0bd",primary:"#3b82f6","primary-2":"#2563eb",accent:"#f59e0b",border:"#2a3553",headerGrad:"linear-gradient(135deg,#1e3a8a,#0b1020)"}},
  teal:   {name:"Бирюзовая",        css:{bg:"#eefafb",panel:"#ffffff",text:"#0f2a2e",muted:"#4f7a80",primary:"#0891b2","primary-2":"#155e75",accent:"#f59e0b",border:"#cfeef2",headerGrad:"linear-gradient(135deg,#0891b2,#155e75)"}},
  rose:   {name:"Розовая",          css:{bg:"#fff4f7",panel:"#ffffff",text:"#2e1520",muted:"#8a5a6b",primary:"#e11d48","primary-2":"#9f1239",accent:"#f59e0b",border:"#f5d5df",headerGrad:"linear-gradient(135deg,#e11d48,#9f1239)"}},
  gray:   {name:"Серая (минимал)",  css:{bg:"#f4f4f5",panel:"#ffffff",text:"#18181b",muted:"#71717a",primary:"#3f3f46","primary-2":"#27272a",accent:"#eab308",border:"#e4e4e7",headerGrad:"linear-gradient(135deg,#3f3f46,#18181b)"}},
  sunset: {name:"Закат (градиент)", css:{bg:"#fff5f0",panel:"#ffffff",text:"#2b1620",muted:"#8a5a6b",primary:"#db2777","primary-2":"#be185d",accent:"#f59e0b",border:"#f7d8e3",headerGrad:"linear-gradient(135deg,#db2777,#f97316)"}},
  ocean:  {name:"Океан",            css:{bg:"#eef4ff",panel:"#ffffff",text:"#0b1e3d",muted:"#4f6b96",primary:"#0ea5e9","primary-2":"#0369a1",accent:"#22c55e",border:"#d3e1f7",headerGrad:"linear-gradient(135deg,#0ea5e9,#0369a1)"}}
};

async function initCloud(){
  try{
    if(!SUPABASE_URL.includes("http")) throw new Error("URL не задан");
    supabase = window.supabase.createClient(SUPABASE_URL, SUPABASE_KEY);
    const { data, error } = await supabase.from("app_state").select("data").eq("id",1).single();
    if(error) throw error;
    if(data && data.data && Object.keys(data.data).length) state = {...DEFAULT_STATE, ...data.data};
    cloudReady = true;
  }catch(e){
    cloudReady = false;
    try{
      const local = localStorage.getItem("nav_state");
      if(local) state = {...DEFAULT_STATE, ...JSON.parse(local)};
    }catch(_){}
  }
  const st = $("#cloudStatus");
  if(st) st.textContent = cloudReady ? "✅ Облако подключено — данные синхронизируются." : "⚠️ Облако не настроено — данные хранятся только в этом браузере.";
}

async function persist(){
  try{ localStorage.setItem("nav_state", JSON.stringify(state)); }catch(_){}
  if(!cloudReady || !supabase) return;
  await supabase.from("app_state").upsert({id:1, data:state, updated_at:new Date().toISOString()});
}

function resetAll(){
  if(!confirm("Удалить ВСЕ данные?")) return;
  state = JSON.parse(JSON.stringify(DEFAULT_STATE));
  persist().then(()=>location.reload());
}

function applyTheme(){
  const t = THEMES[state.theme] || THEMES.blue;
  const v = t.css;
  const root = document.documentElement.style;
  ["bg","panel","text","muted","primary","primary-2","accent","border"].forEach(k=>root.setProperty("--"+k, v[k]));
  root.setProperty("--header-grad", v.headerGrad);
}

function renderHeader(){
  $("#siteTitle").textContent = state.siteTitle;
  document.title = state.siteTitle;
  if(state.photo){
    $("#schoolPhotoCard").style.display="block";
    $("#schoolPhoto").src = state.photo;
  }else{
    $("#schoolPhotoCard").style.display="none";
  }
}

function renderFloorTabs(){
  const wrap = $("#floorTabs");
  wrap.innerHTML = "";
  if(!state.floors.length){
    wrap.innerHTML = '<span class="hint">Этажи не добавлены. Зайдите в админку.</span>';
    $("#floorImg").style.display="none";
    return;
  }
  if(!state.floors.find(f=>f.id===currentFloorId)) currentFloorId = state.floors[0].id;
  state.floors.forEach(f=>{
    const b = document.createElement("button");
    b.textContent = f.name;
    b.className = (f.id===currentFloorId)?"active":"";
    b.onclick = ()=>{ currentFloorId = f.id; renderFloorTabs(); renderMap(); };
    wrap.appendChild(b);
  });
}

function renderMap(){
  const f = state.floors.find(x=>x.id===currentFloorId);
  const img = $("#floorImg");
  if(f && f.img){ img.src = f.img; img.style.display="block"; }
  else { img.style.display="none"; }
  renderRoute();
}

function edgeList(){
  const adj = {};
  const add = (a,b,w=1)=>{ (adj[a]=adj[a]||[]).push({to:b,w}); };
  state.edges.forEach(e=>{ add(e.a,e.b); add(e.b,e.a); });
  const stairs = state.nodes.filter(n=>n.type==="stairs");
  for(let i=0;i<stairs.length;i++)
    for(let j=i+1;j<stairs.length;j++)
      if(stairs[i].name.trim().toLowerCase()===stairs[j].name.trim().toLowerCase())
        add(stairs[i].id, stairs[j].id, 2);
  return adj;
}

function dijkstra(startId, targetId){
  const adj = edgeList();
  const dist = {}; const prev = {}; const visited = new Set();
  state.nodes.forEach(n=>dist[n.id]=Infinity);
  dist[startId] = 0;
  const pq = [[0,startId]];
  while(pq.length){
    pq.sort((a,b)=>a[0]-b[0]);
    const [d,u] = pq.shift();
    if(visited.has(u)) continue;
    visited.add(u);
    if(u===targetId) break;
    (adj[u]||[]).forEach(({to,w})=>{
      if(dist[u]+w < dist[to]){ dist[to]=dist[u]+w; prev[to]=u; pq.push([dist[to],to]); }
    });
  }
  if(dist[targetId]===Infinity) return null;
  const path=[]; let c=targetId;
  while(c!==undefined){ path.unshift(c); c=prev[c]; }
  return path;
}

const nodeById = id => state.nodes.find(n=>n.id===id);
let activeTargetId = null;

function renderRoute(){
  const svg = $("#routeSvg");
  svg.innerHTML = "";
  const sum = $("#routeSummary");
  sum.classList.add("hidden");
  if(!activeStartNodeId || !activeTargetId) return;
  const path = dijkstra(activeStartNodeId, activeTargetId);
  if(!path){ sum.classList.remove("hidden"); sum.innerHTML = "Маршрут не найден: проверьте связи в админке."; return; }

  const points = path.map(nodeById).filter(Boolean).filter(n=>n.floorId===currentFloorId);
  if(points.length>1){
    const d = points.map((p,i)=>`${i===0?"M":"L"} ${p.x*10} ${p.y*10}`).join(" ");
    const poly = document.createElementNS("http://www.w3.org/2000/svg","path");
    poly.setAttribute("d", d);
    poly.setAttribute("stroke", getComputedStyle(document.documentElement).getPropertyValue("--primary")||"#2563eb");
    poly.setAttribute("stroke-width","3");
    poly.setAttribute("fill","none");
    poly.setAttribute("stroke-linecap","round");
    poly.setAttribute("stroke-linejoin","round");
    poly.setAttribute("stroke-dasharray","6 4");
    svg.appendChild(poly);
  }
  points.forEach(p=>{
    const c = document.createElementNS("http://www.w3.org/2000/svg","circle");
    c.setAttribute("cx", p.x*10); c.setAttribute("cy", p.y*10); c.setAttribute("r","4");
    c.setAttribute("fill", getComputedStyle(document.documentElement).getPropertyValue("--accent")||"#f59e0b");
    svg.appendChild(c);
  });

  const start = nodeById(activeStartNodeId), target = nodeById(activeTargetId);
  const names = path.map(nodeById).filter(Boolean).map(n=>esc(n.name)).join(" → ");
  sum.classList.remove("hidden");
  sum.innerHTML = `<b>Маршрут:</b> ${names}<br><span class="hint">От: ${esc(start?.name||"")} · До: ${esc(target?.name||"")}</span>`;
}

function goHome(){
  $("#view-home").classList.remove("hidden");
  $("#view-admin").classList.add("hidden");
  renderFloorTabs(); renderMap();
}

function openAdmin(){
  if(!loggedIn){ openModal("loginModal"); return; }
  $("#view-home").classList.add("hidden");
  $("#view-admin").classList.remove("hidden");
  renderAdmin();
}

function tryLogin(){
  const p = $("#loginPass").value;
  if(p === state.password){ loggedIn = true; closeModal("loginModal"); openAdmin(); }
  else $("#loginErr").textContent = "Неверный пароль";
}

function renderAdmin(){
  $("#admSiteTitle").value = state.siteTitle;
  renderFloorsList();
  renderRoomsList();
  renderGraph();
  renderQrSelect();
  renderThemes();
  renderPhotoPreview();
  const st = $("#cloudStatus");
  if(st) st.textContent = cloudReady ? "✅ Облако подключено — данные синхронизируются." : "⚠️ Облако не настроено — данные хранятся только в этом браузере.";
}

function saveSiteTitle(){
  state.siteTitle = $("#admSiteTitle").value.trim() || "Навигатор";
  persist(); renderHeader();
}

/* ---------- ЭТАЖИ ---------- */
function addFloor(){
  const name = $("#newFloorName").value.trim();
  if(!name) return alert("Введите название этажа");
  state.floors.push({id:uid(), name, img:""});
  $("#newFloorName").value = "";
  persist().then(renderFloorsList);
}

function renderFloorsList(){
  const wrap = $("#floorsList");
  wrap.innerHTML = "";
  if(!state.floors.length){ wrap.innerHTML = '<div class="hint">Пока нет этажей.</div>'; return; }
  state.floors.forEach(f=>{
    const d = document.createElement("div");
    d.className = "list-item";
    d.innerHTML = `<div class="grow"><b>${esc(f.name)}</b><br><span class="hint">${f.img?"Картинка загружена":"Нет картинки"}</span></div>
      <input type="file" accept="image/*" style="width:auto" data-upload="${f.id}">
      <button class="secondary" data-rename="${f.id}">✏️</button>
      <button class="danger" data-del="${f.id}">🗑</button>`;
    wrap.appendChild(d);
  });
  wrap.querySelectorAll("[data-upload]").forEach(inp=>{
    inp.onchange = e => uploadFloorImage(e.target.dataset.upload, e.target.files[0]);
  });
  wrap.querySelectorAll("[data-rename]").forEach(b=>{
    b.onclick = ()=>{ const f = state.floors.find(x=>x.id===b.dataset.rename); const n = prompt("Новое имя:", f.name); if(n){ f.name=n; persist().then(renderFloorsList);} };
  });
  wrap.querySelectorAll("[data-del]").forEach(b=>{
    b.onclick = ()=>{ if(!confirm("Удалить этаж?")) return; const id=b.dataset.del; state.floors=state.floors.filter(f=>f.id!==id); state.rooms=state.rooms.filter(r=>r.floorId!==id); state.nodes=state.nodes.filter(n=>n.floorId!==id); persist().then(()=>{renderFloorsList();renderFloorTabs();}); };
  });
}

function uploadFloorImage(id, file){
  if(!file) return;
  const reader = new FileReader();
  reader.onload = () => {
    const f = state.floors.find(x=>x.id===id);
    if(f){ f.img = reader.result; persist().then(renderFloorsList); }
  };
  reader.readAsDataURL(file);
}

/* ---------- КАБИНЕТЫ ---------- */
function fillFloorSelects(){
  const opts = state.floors.map(f=>`<option value="${f.id}">${esc(f.name)}</option>`).join("");
  ["newRoomFloor","graphFloor"].forEach(id=>{ const el=$("#"+id); if(el) el.innerHTML = opts; });
}

function addRoom(){
  const name = $("#newRoomName").value.trim();
  const floorId = $("#newRoomFloor").value;
  if(!name || !floorId) return alert("Введите имя кабинета и выберите этаж");
  state.rooms.push({id:uid(), floorId, name, subject:$("#newRoomSubject").value.trim(), teacher:$("#newRoomTeacher").value.trim()});
  $("#newRoomName").value=""; $("#newRoomSubject").value=""; $("#newRoomTeacher").value="";
  persist().then(renderRoomsList);
}

function renderRoomsList(){
  fillFloorSelects();
  const wrap = $("#roomsList");
  wrap.innerHTML = "";
  if(!state.rooms.length){ wrap.innerHTML = '<div class="hint">Пока нет кабинетов.</div>'; return; }
  state.rooms.forEach(r=>{
    const f = state.floors.find(x=>x.id===r.floorId);
    const d = document.createElement("div");
    d.className = "list-item";
    d.innerHTML = `<div class="grow"><b>${esc(r.name)}</b><br><span class="hint">${esc(f?.name||"")} ${r.subject?"· "+esc(r.subject):""} ${r.teacher?"· "+esc(r.teacher):""}</span></div>
      <button class="secondary" data-ren="${r.id}">✏️</button>
      <button class="danger" data-del="${r.id}">🗑</button>`;
    wrap.appendChild(d);
  });
  wrap.querySelectorAll("[data-ren]").forEach(b=>{
    b.onclick = ()=>{ const r=state.rooms.find(x=>x.id===b.dataset.ren); const n=prompt("Новое имя:", r.name); if(n){ r.name=n; persist().then(renderRoomsList);} };
  });
  wrap.querySelectorAll("[data-del]").forEach(b=>{
    b.onclick = ()=>{ state.rooms=state.rooms.filter(x=>x.id!==b.dataset.del); persist().then(renderRoomsList); };
  });
}

async function ocrRecognize(){
  if(!currentFloorId) return alert("Сначала выберите этаж на главной или в админке.");
  const f = state.floors.find(x=>x.id===currentFloorId);
  if(!f || !f.img) return alert("У этажа нет картинки.");
  if(!window.Tesseract) return alert("OCR-библиотека не загрузилась. Проверьте интернет.");
  alert("Распознаю… Это может занять 10–30 секунд.");
  try{
    const { data:{ text } } = await Tesseract.recognize(f.img, "rus+eng");
    const found = (text.match(/\b[1-4]?\d{1,3}[а-яА-Я]?\b/g)||[]).filter(Boolean);
    const uniq = [...new Set(found.map(s=>s.trim()))];
    let added = 0;
    uniq.forEach(name=>{
      if(!state.rooms.find(r=>r.name.toLowerCase()===name.toLowerCase())){
        state.rooms.push({id:uid(), floorId:currentFloorId, name, subject:"", teacher:""});
        added++;
      }
    });
    await persist();
    renderRoomsList();
    alert(`Распознано и добавлено кабинетов: ${added}. Проверьте список и при необходимости отредактируйте.`);
  }catch(e){
    alert("Ошибка OCR: "+e.message);
  }
}

/* ---------- ГРАФ ---------- */
function renderGraph(){
  fillFloorSelects();
  const wrap = $("#nodesList");
  wrap.innerHTML = "";
  state.nodes.forEach(n=>{
    const f = state.floors.find(x=>x.id===n.floorId);
    const d = document.createElement("div");
    d.className = "list-item";
    d.innerHTML = `<div class="grow"><b>${esc(n.name)}</b> <span class="hint">(${n.x}%, ${n.y}%) · ${esc(f?.name||"")} · ${n.type}</span></div>
      <button class="danger" data-del="${n.id}">🗑</button>`;
    wrap.appendChild(d);
  });
  wrap.querySelectorAll("[data-del]").forEach(b=>{
    b.onclick = ()=>{ const id=b.dataset.del; state.nodes=state.nodes.filter(x=>x.id!==id); state.edges=state.edges.filter(e=>e.a!==id&&e.b!==id); persist().then(()=>{renderGraph();renderQrSelect();}); };
  });

  const from = $("#edgeFrom"), to = $("#edgeTo");
  const opts = state.nodes.map(n=>`<option value="${n.id}">${esc(n.name)}</option>`).join("");
  from.innerHTML = opts; to.innerHTML = opts;

  const ew = $("#edgesList");
  ew.innerHTML = "";
  state.edges.forEach((e,i)=>{
    const a = nodeById(e.a), b = nodeById(e.b);
    const d = document.createElement("div");
    d.className = "list-item";
    d.innerHTML = `<div class="grow">${esc(a?.name||"?")} ↔ ${esc(b?.name||"?")}</div>
      <button class="danger" data-i="${i}">🗑</button>`;
    ew.appendChild(d);
  });
  ew.querySelectorAll("[data-i]").forEach(b=>{
    b.onclick = ()=>{ state.edges.splice(+b.dataset.i,1); persist().then(renderGraph); };
  });
}

function addNode(){
  const name = $("#nodeName").value.trim();
  const x = parseFloat($("#nodeX").value), y = parseFloat($("#nodeY").value);
  const floorId = $("#graphFloor").value;
  const type = $("#nodeType").value;
  if(!name || isNaN(x) || isNaN(y) || !floorId) return alert("Заполните имя, X, Y и этаж");
  state.nodes.push({id:uid(), floorId, name, x, y, type});
  $("#nodeName").value=""; $("#nodeX").value=""; $("#nodeY").value="";
  persist().then(renderGraph);
}

function addEdge(){
  const a = $("#edgeFrom").value, b = $("#edgeTo").value;
  if(!a || !b || a===b) return alert("Выберите два разных узла");
  if(state.edges.find(e=>(e.a===a&&e.b===b)||(e.a===b&&e.b===a))) return alert("Такая связь уже есть");
  state.edges.push({a,b});
  persist().then(renderGraph);
}

function autoBuildGraph(){
  let added = 0;
  state.rooms.forEach(r=>{
    if(state.nodes.find(n=>n.name.toLowerCase()===r.name.toLowerCase() && n.floorId===r.floorId)) return;
    state.nodes.push({id:uid(), floorId:r.floorId, name:r.name, x:50, y:50, type:"room"});
    added++;
  });
  persist().then(()=>{ renderGraph(); alert(`Добавлено узлов: ${added}. Расставьте координаты вручную.`); });
}

function clearGraph(){
  if(!confirm("Удалить все узлы и связи?")) return;
  state.nodes=[]; state.edges=[];
  persist().then(renderGraph);
}

/* ---------- QR ---------- */
function renderQrSelect(){
  const sel = $("#qrNode");
  if(!sel) return;
  sel.innerHTML = state.nodes.map(n=>`<option value="${n.id}">${esc(n.name)} (${esc(state.floors.find(f=>f.id===n.floorId)?.name||"")})</option>`).join("");
}

function qrForNode(node){
  const base = location.href.split("?")[0].split("#")[0];
  const url = `${base}?start=${encodeURIComponent(node.id)}`;
  return new Promise((resolve,reject)=>{
    QRCode.toDataURL(url, {width:300, margin:1}, (err,data)=>err?reject(err):resolve(data));
  });
}

async function makeQr(){
  const id = $("#qrNode").value;
  const node = nodeById(id);
  if(!node) return;
  const img = await qrForNode(node);
  $("#qrGrid").innerHTML = `<div class="qr-item"><img src="${img}"><div class="cap">${esc(node.name)}</div></div>`;
}

async function makeAllQr(){
  $("#qrGrid").innerHTML = "";
  for(const n of state.nodes){
    const img = await qrForNode(n);
    const d = document.createElement("div");
    d.className = "qr-item";
    d.innerHTML = `<img src="${img}"><div class="cap">${esc(n.name)}</div>`;
    $("#qrGrid").appendChild(d);
  }
}

/* ---------- ТЕМЫ / ФОТО ---------- */
function renderThemes(){
  const wrap = $("#themesGrid");
  wrap.innerHTML = "";
  Object.entries(THEMES).forEach(([key,t])=>{
    const b = document.createElement("button");
    b.textContent = t.name;
    b.style.background = t.css.primary;
    b.style.color = "#fff";
    b.style.opacity = (state.theme===key)?"1":"0.75";
    b.onclick = ()=>{ state.theme=key; applyTheme(); persist().then(renderThemes); };
    wrap.appendChild(b);
  });
}

function renderPhotoPreview(){
  const img = $("#photoPreview");
  if(state.photo){ img.src = state.photo; img.classList.remove("hidden"); }
  else img.classList.add("hidden");
}

$("#photoInput").addEventListener("change", e=>{
  const file = e.target.files[0]; if(!file) return;
  const reader = new FileReader();
  reader.onload = ()=>{ state.photo = reader.result; persist().then(()=>{renderPhotoPreview();renderHeader();}); };
  reader.readAsDataURL(file);
});

function removePhoto(){ state.photo=""; persist().then(()=>{renderPhotoPreview();renderHeader();}); }

/* ---------- ПАРОЛЬ ---------- */
function savePassword(){
  const p = $("#newPassword").value;
  if(p.length < 3) return alert("Пароль слишком короткий");
  state.password = p;
  persist().then(()=>{ $("#newPassword").value=""; alert("Пароль сохранён"); });
}

/* ---------- ПОИСК ---------- */
function doSearch(){
  const q = $("#searchInput").value.trim().toLowerCase();
  if(!q) return;
  const found = state.rooms.filter(r=>
    r.name.toLowerCase().includes(q) ||
    (r.subject||"").toLowerCase().includes(q) ||
    (r.teacher||"").toLowerCase().includes(q)
  );
  const wrap = $("#searchResults");
  if(!found.length){ wrap.innerHTML = "Ничего не найдено."; return; }
  wrap.innerHTML = found.map(r=>{
    const f = state.floors.find(x=>x.id===r.floorId);
    return `<a href="#" data-room="${r.id}" style="display:inline-block;margin:3px;padding:6px 10px;border:1px solid var(--border);border-radius:10px;text-decoration:none;color:var(--text)">${esc(r.name)} <span class="hint">(${esc(f?.name||"")})</span></a>`;
  }).join("");
  wrap.querySelectorAll("[data-room]").forEach(a=>{
    a.onclick = (e)=>{ e.preventDefault(); startRouteToRoom(a.dataset.room); };
  });
}

function startRouteToRoom(roomId){
  const room = state.rooms.find(r=>r.id===roomId);
  if(!room) return;
  currentFloorId = room.floorId;
  renderFloorTabs(); renderMap();

  // Целевой узел — узел с таким же именем на этом этаже, иначе ближайший
  let target = state.nodes.find(n=>n.floorId===room.floorId && n.name.toLowerCase()===room.name.toLowerCase());
  if(!target) target = state.nodes.find(n=>n.floorId===room.floorId);
  if(!target) return alert("Для этого кабинета не задан узел на карте. Добавьте его в админке.");
  activeTargetId = target.id;

  // Стартовая точка — из QR, иначе первый узел типа entrance
  if(!activeStartNodeId){
    const entr = state.nodes.find(n=>n.type==="entrance");
    if(entr) activeStartNodeId = entr.id;
    else activeStartNodeId = state.nodes[0]?.id;
  }
  renderRoute();
}

/* ---------- ТАБЫ АДМИНКИ ---------- */
document.querySelectorAll("#adminTabs button").forEach(b=>{
  b.onclick = ()=>{
    document.querySelectorAll("#adminTabs button").forEach(x=>x.classList.remove("active"));
    b.classList.add("active");
    document.querySelectorAll("[data-panel]").forEach(p=>p.classList.add("hidden"));
    const panel = document.querySelector(`[data-panel="${b.dataset.tab}"]`);
    if(panel) panel.classList.remove("hidden");
  };
});

/* ---------- СТАРТ ---------- */
(async function init(){
  await initCloud();
  applyTheme();
  renderHeader();
  renderFloorTabs();
  renderMap();
  fillFloorSelects();

  // Параметр ?start=ID
  const url = new URL(location.href);
  const startId = url.searchParams.get("start");
  if(startId && nodeById(startId)) activeStartNodeId = startId;

  // Если старт задан, сразу показываем форму поиска
  if(activeStartNodeId){
    const n = nodeById(activeStartNodeId);
    if(n) currentFloorId = n.floorId;
    renderFloorTabs(); renderMap();
  }
})();
</script>
</body>
</html>
