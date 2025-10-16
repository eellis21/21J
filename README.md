# 21J
Lookinge into the future 
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>Revelation Signal Tracker — Daily</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Crimson+Pro:wght@400;600;700&family=Inter:wght@400;600;700&display=swap" rel="stylesheet">
<style>
  :root{
    --bg:#0f0f10; --panel:#17171a; --ink:#eaeaf0; --muted:#a8adbb; --accent:#d9b35f; --accent-2:#8ecae6; --good:#7bd389; --warn:#ffd166; --bad:#ef476f;
    --ring:#2a2a30; --card:#131316; --border:#24242a;
  }
  *{box-sizing:border-box}
  body{margin:0; background:linear-gradient(180deg,#0c0c0d, #121215 45%, #0c0c0d); color:var(--ink); font-family:Inter,system-ui,Segoe UI,Roboto,Helvetica,Arial,sans-serif; }
  header{padding:20px 16px 8px; position:sticky; top:0; background:rgba(12,12,13,.85); backdrop-filter: blur(6px); border-bottom:1px solid var(--border);}
  h1{margin:0; font:700 20px "Crimson Pro",serif; letter-spacing:.5px}
  .sub{color:var(--muted); font-size:12px}
  .wrap{max-width:1120px; margin:0 auto; padding:16px}
  .grid{display:grid; gap:16px}
  @media(min-width:960px){ .grid{grid-template-columns: 1.1fr .9fr} }
  .card{background:var(--panel); border:1px solid var(--border); border-radius:14px; padding:16px}
  .row{display:grid; grid-template-columns: 1fr auto; gap:10px; align-items:center; margin:10px 0}
  .row label{font-weight:600}
  .badge{display:inline-flex; gap:8px; align-items:center; padding:6px 10px; border:1px solid var(--border); border-radius:999px; background:var(--card); color:var(--muted); font-size:12px}
  .pill{padding:2px 8px; border-radius:999px; background:#1a1a1f; border:1px solid var(--ring); font-size:11px; color:var(--muted)}
  .group{margin:8px 0 18px}
  .group h3{font:700 16px "Crimson Pro",serif; margin:4px 0 10px}
  .judgement{padding:10px 12px; border-radius:12px; background:#131318; border:1px solid var(--border); margin:8px 0}
  .judgement h4{margin:0 0 6px; font:600 14px Inter, sans-serif}
  .meta{color:var(--muted); font-size:12px}
  input[type="range"]{width:100%}
  .flex{display:flex; gap:8px; align-items:center; flex-wrap:wrap}
  .kpi{display:grid; grid-template-columns: repeat(4,minmax(0,1fr)); gap:12px; margin-top:8px}
  .kpi .tile{background:var(--card); border:1px solid var(--border); padding:12px; border-radius:12px}
  .tile .ttl{color:var(--muted); font-size:12px}
  .tile .val{font:700 22px Inter}
  .pct.good{color:var(--good)} .pct.warn{color:var(--warn)} .pct.bad{color:var(--bad)}
  textarea, input[type="url"], input[type="text"]{width:100%; background:#0f0f12; color:var(--ink); border:1px solid var(--border); border-radius:10px; padding:10px; font:400 13px/1.4 Inter}
  .controls{display:flex; gap:8px; flex-wrap:wrap}
  button{background:var(--accent); border:none; color:#111; padding:10px 12px; border-radius:10px; font-weight:700; cursor:pointer}
  button.alt{background:#23232a; color:var(--ink); border:1px solid var(--border)}
  .foot{color:var(--muted); font-size:12px; margin-top:16px}
  .small{font-size:12px}
  .divider{height:1px; background:var(--border); margin:12px 0}
</style>
</head>
<body>
<header class="wrap">
  <h1>Revelation Signal Tracker</h1>
  <div class="sub">Neutral daily scoring of Seals → Trumpets → Bowls with notes &amp; news evidence. Stored locally.</div>
</header>

<main class="wrap grid">
  <!-- LEFT: daily input -->
  <section class="card">
    <div class="flex" style="justify-content:space-between">
      <div class="flex">
        <span class="badge">📅 <span id="dateLabel"></span></span>
        <span class="badge">🧮 Method: Unbiased parity × saturation</span>
      </div>
      <div class="controls">
        <input id="pickDate" type="date" />
        <button class="alt" id="prevBtn" title="Previous day">◀</button>
        <button class="alt" id="todayBtn" title="Today">Today</button>
        <button class="alt" id="nextBtn" title="Next day">▶</button>
      </div>
    </div>

    <div class="kpi">
      <div class="tile"><div class="ttl">Seals Avg</div><div class="val"><span id="kpiSeals">0%</span></div></div>
      <div class="tile"><div class="ttl">Trumpets Avg</div><div class="val"><span id="kpiTrumpets">0%</span></div></div>
      <div class="tile"><div class="ttl">Bowls Avg</div><div class="val"><span id="kpiBowls">0%</span></div></div>
      <div class="tile"><div class="ttl">Overall</div><div class="val"><span id="kpiOverall" class="pct">0%</span></div></div>
    </div>

    <div id="groups"></div>

    <div class="divider"></div>
    <div class="controls">
      <button id="exportBtn">Export JSON</button>
      <label class="pill">Import <input id="importFile" type="file" accept=".json" style="display:none"></label>
      <button class="alt" id="clearDayBtn">Clear this day</button>
      <button class="alt" id="clearAllBtn">Erase all data</button>
    </div>
    <div class="foot">Scoring guide (0–100): 0–30 recurring/normal • 30–60 globally intensified • 60–90 unprecedented convergence • 90–100 near-terminal.</div>
  </section>

  <!-- RIGHT: notes + chart -->
  <aside class="card">
    <h3 style="margin:6px 0 8px;font-family:'Crimson Pro',serif">Daily Notes & Evidence</h3>
    <div class="small" style="margin-bottom:8px;color:var(--muted)">Use this for synthesis + links that justify today’s scores.</div>
    <input id="headline" type="text" placeholder="Headline / theme of the day (optional)" />
    <textarea id="notes" rows="8" placeholder="What happened today? Why did the percentages move? Add multiple links or bullet points."></textarea>
    <input id="sourceUrl" type="url" placeholder="Primary evidence link (optional)" />
    <div class="divider"></div>
    <h3 style="margin:6px 0 8px;font-family:'Crimson Pro',serif">30-Day Trend</h3>
    <canvas id="trend" height="240"></canvas>
    <div class="foot">Tip: Adjust scores → autosave. Switch dates to review history. Export regularly for backup.</div>
  </aside>
</main>

<script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.1/dist/chart.umd.min.js"></script>
<script>
/* ====== Data model ======
localStorage key: REV_TRACKER_V1
{
  "YYYY-MM-DD": {
     headline: "...", notes:"...", sourceUrl:"...",
     scores: {seal1:0..100, ..., bowl7:0..100}
  }, ...
}
*/
const JUDGMENTS = [
  {group:'Seals', items:[
    {id:'seal1', name:"Dictator / Control", ref:"Rev 6:1–2"},
    {id:'seal2', name:"War Escalation", ref:"Rev 6:3–4"},
    {id:'seal3', name:"Famine / Scarcity", ref:"Rev 6:5–6"},
    {id:'seal4', name:"Death (War/Disease)", ref:"Rev 6:7–8"},
    {id:'seal5', name:"Persecution", ref:"Rev 6:9–11"},
    {id:'seal6', name:"Ecological Disaster", ref:"Rev 6:12–17"},
    {id:'seal7', name:"Silence / Lull of Fear", ref:"Rev 8:1"}
  ]},
  {group:'Trumpets', items:[
    {id:'trump1', name:"Fire / Conflagration", ref:"Rev 8:7"},
    {id:'trump2', name:"Oceanic Disturbance", ref:"Rev 8:8–9"},
    {id:'trump3', name:"Water Poisoned", ref:"Rev 8:10–11"},
    {id:'trump4', name:"Darkness / Dimming", ref:"Rev 8:12–13"},
    {id:'trump5', name:"Pestilential Invasion", ref:"Rev 9:1–6"},
    {id:'trump6', name:"Massive Army", ref:"Rev 9:16–19"},
    {id:'trump7', name:"Great Storm", ref:"Rev 11:15–19"}
  ]},
  {group:'Bowls', items:[
    {id:'bowl1', name:"Epidemic", ref:"Rev 16:2"},
    {id:'bowl2', name:"Sea → Blood / Toxic", ref:"Rev 16:3"},
    {id:'bowl3', name:"Rivers → Blood / Toxic", ref:"Rev 16:4–7"},
    {id:'bowl4', name:"Scorching Heat", ref:"Rev 16:8–9"},
    {id:'bowl5', name:"Darkness / Agony", ref:"Rev 16:10–11"},
    {id:'bowl6', name:"Invasion / Armageddon", ref:"Rev 16:12–16"},
    {id:'bowl7', name:"Great Earthquake", ref:"Rev 16:17–21"}
  ]}
];

const STORE_KEY = "REV_TRACKER_V1";
const $ = sel => document.querySelector(sel);
const byId = id => document.getElementById(id);

const pickDate = byId('pickDate');
const dateLabel = byId('dateLabel');
const todayBtn = byId('todayBtn'), prevBtn = byId('prevBtn'), nextBtn = byId('nextBtn');
const headline = byId('headline'), notes = byId('notes'), sourceUrl = byId('sourceUrl');
const kpiSeals = byId('kpiSeals'), kpiTrumpets = byId('kpiTrumpets'), kpiBowls = byId('kpiBowls'), kpiOverall = byId('kpiOverall');
const groupsEl = byId('groups');
const exportBtn = byId('exportBtn'), importFile = byId('importFile'), clearDayBtn = byId('clearDayBtn'), clearAllBtn = byId('clearAllBtn');

let DATA = loadStore();
let trendChart = null;

function iso(d=new Date()){ return new Date(d.getTime()-d.getTimezoneOffset()*60000).toISOString().slice(0,10); }
function loadStore(){ try{ return JSON.parse(localStorage.getItem(STORE_KEY)||"{}"); }catch(e){ return {}; } }
function saveStore(){ localStorage.setItem(STORE_KEY, JSON.stringify(DATA)); }

function setDate(d){
  pickDate.value = d;
  dateLabel.textContent = new Date(d).toLocaleDateString(undefined,{weekday:'short',year:'numeric',month:'short',day:'numeric'});
  renderFormForDate(d);
  renderTrend();
}
function shiftDate(days){
  const d = new Date(pickDate.value||iso());
  d.setDate(d.getDate()+days);
  setDate(iso(d));
}

function ensureDay(d){
  if(!DATA[d]){
    const scores = {};
    JUDGMENTS.forEach(g => g.items.forEach(it => scores[it.id]=0));
    DATA[d] = {headline:"", notes:"", sourceUrl:"", scores};
  }
  return DATA[d];
}

function renderFormForDate(d){
  const day = ensureDay(d);
  headline.value = day.headline||"";
  notes.value = day.notes||"";
  sourceUrl.value = day.sourceUrl||"";
  groupsEl.innerHTML = "";

  JUDGMENTS.forEach(group=>{
    const wrap = document.createElement('div'); wrap.className='group';
    wrap.innerHTML = `<h3>${group.group}</h3>`;
    group.items.forEach(it=>{
      const v = day.scores[it.id] ?? 0;
      const node = document.createElement('div');
      node.className='judgement';
      node.innerHTML = `
        <h4>${it.name} <span class="meta">• <em>${it.ref}</em></span></h4>
        <div class="row">
          <input type="range" min="0" max="100" step="1" value="${v}" data-id="${it.id}">
          <div class="pill"><span id="${it.id}-val">${v}%</span></div>
        </div>
        <input type="text" placeholder="Optional: evidence link for this item" id="${it.id}-link" value="${(day.scores[it.id+'_link']||'')}">
      `;
      wrap.appendChild(node);
    });
    groupsEl.appendChild(wrap);
  });

  groupsEl.querySelectorAll('input[type="range"]').forEach(r=>{
    r.addEventListener('input', e=>{
      const id = e.target.dataset.id;
      const val = Number(e.target.value);
      byId(id+'-val').textContent = val + '%';
      day.scores[id] = val;
      saveStore(); updateKPIs(d);
    });
  });
  groupsEl.querySelectorAll('input[type="text"]').forEach(t=>{
    t.addEventListener('change', e=>{
      const id = e.target.id.replace('-link','');
      day.scores[id+'_link'] = e.target.value.trim();
      saveStore();
    });
  });

  [headline,notes,sourceUrl].forEach(el=>el.onchange = ()=>{
    day.headline = headline.value; day.notes = notes.value; day.sourceUrl = sourceUrl.value;
    saveStore();
  });

  updateKPIs(d);
}

function avg(arr){ return arr.length ? Math.round(arr.reduce((a,b)=>a+b,0)/arr.length) : 0; }
function updateKPIs(d){
  const day = ensureDay(d);
  const groups = JUDGMENTS.map(g => avg(g.items.map(it=> day.scores[it.id]||0)));
  const [sealAvg, trumpAvg, bowlAvg] = groups;
  const overall = Math.round((sealAvg + trumpAvg + bowlAvg)/3);
  kpiSeals.textContent = sealAvg + '%';
  kpiTrumpets.textContent = trumpAvg + '%';
  kpiBowls.textContent = bowlAvg + '%';
  kpiOverall.textContent = overall + '%';
  kpiOverall.className = 'pct ' + (overall<40?'good':overall<70?'warn':'bad');
}

function renderTrend(){
  // build last 30 days including today (if present)
  const labels=[], seals=[], trumps=[], bowls=[], overall=[];
  const end = new Date(pickDate.value||iso());
  for(let i=29;i>=0;i--){
    const d = new Date(end); d.setDate(d.getDate()-i);
    const key = iso(d);
    labels.push(d.toLocaleDateString(undefined,{month:'numeric',day:'numeric'}));
    const day = DATA[key];
    if(day){
      const g = JUDGMENTS.map(gr=> avg(gr.items.map(it=> day.scores[it.id]||0)));
      const [s,t,b] = g; const o = Math.round((s+t+b)/3);
      seals.push(s); trumps.push(t); bowls.push(b); overall.push(o);
    } else { seals.push(null); trumps.push(null); bowls.push(null); overall.push(null); }
  }
  const ctx = byId('trend').getContext('2d');
  if(trendChart) trendChart.destroy();
  trendChart = new Chart(ctx,{
    type:'line',
    data:{
      labels,
      datasets:[
        {label:'Overall', data:overall, tension:.25, borderWidth:2},
        {label:'Seals', data:seals, tension:.25, borderWidth:1.5},
        {label:'Trumpets', data:trumps, tension:.25, borderWidth:1.5},
        {label:'Bowls', data:bowls, tension:.25, borderWidth:1.5}
      ]
    },
    options:{
      responsive:true,
      scales:{ y:{min:0,max:100, grid:{color:'#2a2a30'}}, x:{grid:{display:false}}},
      plugins:{ legend:{labels:{color:'#ddd'}}, tooltip:{mode:'index', intersect:false} }
    }
  });
}

/* ====== Export / Import / Clear ====== */
exportBtn.onclick = ()=>{
  const blob = new Blob([JSON.stringify(DATA,null,2)],{type:'application/json'});
  const a = document.createElement('a');
  a.href = URL.createObjectURL(blob);
  a.download = 'revelation-tracker.json';
  a.click(); URL.revokeObjectURL(a.href);
};
byId('importFile').parentElement.onclick = ()=> importFile.click();
importFile.onchange = async (e)=>{
  const file = e.target.files[0]; if(!file) return;
  try{
    const text = await file.text(); const json = JSON.parse(text);
    if(typeof json==='object'){ DATA = json; saveStore(); setDate(pickDate.value||iso()); alert('Import successful.'); }
  }catch(err){ alert('Import failed: ' + err.message); }
};
clearDayBtn.onclick = ()=>{
  const d = pickDate.value||iso();
  if(confirm('Clear all inputs for '+d+'?')){ delete DATA[d]; saveStore(); setDate(d); }
};
clearAllBtn.onclick = ()=>{
  if(confirm('Erase ALL saved days? This cannot be undone.')){ DATA={}; saveStore(); setDate(iso()); }
};

/* ====== Date controls ====== */
todayBtn.onclick = ()=> setDate(iso());
prevBtn.onclick = ()=> shiftDate(-1);
nextBtn.onclick = ()=> shiftDate(+1);
pickDate.onchange = ()=> setDate(pickDate.value);

/* ====== init ====== */
setDate(iso());
</script>
</body>
</html>
