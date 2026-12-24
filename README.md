<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>2027 Planner</title>
<meta name="claude:search" content="A 365-day personal planner app for 2027 with month-by-month pastel themes, daily schedule, priorities, goals, appointments and notes, plus a habit tracker. Soft watercolor floral style with festival-themed animations. Looks like a notebook-style planner app you can tap through day by day.">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<meta name="apple-mobile-web-app-title" content="2027 Planner">
<meta name="theme-color" content="#e3a79a">
<link rel="apple-touch-icon" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'%3E%3Crect width='100' height='100' rx='22' fill='%23faf3ea'/%3E%3Ctext x='50' y='64' font-size='54' text-anchor='middle'%3E%F0%9F%8C%B8%3C/text%3E%3C/svg%3E">
<link id="manifestlink" rel="manifest">
<style>
#splash{position:fixed;inset:0;z-index:999;background:#faf3ea;display:flex;flex-direction:column;align-items:center;justify-content:center;transition:opacity .6s ease;}
#splash .ic{font-size:4em;animation:splashpop 1s ease;}
#splash h2{font-family:Georgia,'Times New Roman',serif;color:#6b4a3c;margin-top:10px;letter-spacing:1px;}
@keyframes splashpop{0%{transform:scale(.6);opacity:0;}60%{transform:scale(1.08);opacity:1;}100%{transform:scale(1);}}
#splash.hide{opacity:0;pointer-events:none;}
</style>
<style>
:root{
  --bg:#fdf6f0; --accent:#e9a8a0; --accent2:#f2cdb8; --text:#5a4a42; --card:#fffaf5;
}
@media (prefers-color-scheme: dark){
  :root:not([data-theme="light"]){ --bg:#241e1b; --card:#2e2521; --text:#f0e4dc; }
}
:root[data-theme="dark"]{ --bg:#241e1b; --card:#2e2521; --text:#f0e4dc; }
*{box-sizing:border-box;}
body{
  margin:0; font-family:'Trebuchet MS',ui-rounded,system-ui,sans-serif; color:var(--text);
  background:linear-gradient(160deg,var(--bg),var(--accent2) 180%);
  min-height:100%; padding-top:env(safe-area-inset-top,0px); padding-bottom:env(safe-area-inset-bottom,0px);
  transition:background 1s ease;
}
html{scroll-padding-top:env(safe-area-inset-top,0px);}
h1,h2{font-family:Georgia,'Times New Roman',serif; margin:0 0 6px;}
.app{max-width:480px;margin:0 auto;min-height:100vh;display:flex;flex-direction:column;padding-bottom:70px;position:relative;z-index:1;}
.bgpattern{position:fixed;inset:0;z-index:0;pointer-events:none;overflow:hidden;transition:filter 1.2s ease;}
.bgpattern .flr{position:absolute;}
header.top{padding:16px 18px 8px;}
.quote{font-style:italic;font-family:'Brush Script MT',cursive;font-size:1.3em;opacity:.85;}
.view{padding:10px 16px 20px;animation:fadeIn .4s ease;}
@keyframes fadeIn{from{opacity:0;transform:translateY(8px);}to{opacity:1;transform:none;}}
.card{background:var(--card);border-radius:16px;padding:14px;margin-bottom:14px;box-shadow:0 2px 10px rgba(0,0,0,.06);}
.month-grid{display:grid;grid-template-columns:repeat(7,1fr);gap:5px;text-align:center;}
.month-grid .wd{font-size:.72em;opacity:.6;font-weight:bold;}
.month-grid .day{background:var(--accent2);border-radius:10px;padding:8px 2px;cursor:pointer;font-weight:bold;position:relative;}
.month-grid .day.weekend{background:var(--accent);}
.month-grid .day.fest::after{content:"✦";position:absolute;top:2px;right:4px;font-size:.6em;}
.month-grid .day.today{outline:2px solid var(--text);}
.monthbar{display:flex;align-items:center;justify-content:space-between;margin-bottom:8px;}
.monthbar button{background:none;border:none;font-size:1.3em;color:var(--text);cursor:pointer;}
nav.bottom{position:fixed;bottom:0;left:0;right:0;background:var(--card);display:flex;
  padding-bottom:env(safe-area-inset-bottom,0px);box-shadow:0 -2px 10px rgba(0,0,0,.08);z-index:10;}
nav.bottom button{flex:1;border:none;background:none;padding:10px 0;font-size:.8em;color:var(--text);opacity:.6;cursor:pointer;}
nav.bottom button.active{opacity:1;font-weight:bold;border-top:3px solid var(--accent);}
.dayhead{display:flex;justify-content:space-between;align-items:center;}
.wdrow{display:flex;gap:4px;margin:8px 0;}
.wdrow span{flex:1;text-align:center;padding:4px 0;border-radius:6px;font-size:.75em;}
.wdrow span.cur{background:var(--accent);color:#fff;font-weight:bold;}
table.sched{width:100%;border-collapse:collapse;}
table.sched td{border-bottom:1px solid var(--accent2);padding:4px;font-size:.85em;}
table.sched td.t{width:70px;opacity:.7;white-space:nowrap;}
table.sched td.e{outline:none;}
.checklist div{display:flex;gap:6px;align-items:center;margin:4px 0;}
textarea,.edit{width:100%;border:none;background:transparent;font-family:inherit;color:inherit;resize:vertical;outline:none;}
textarea.lined{background-image:repeating-linear-gradient(to bottom,transparent,transparent 27px,var(--accent2) 28px);line-height:28px;background-position:0 4px;}
.festival-tag{font-size:.75em;background:var(--accent);color:#fff;padding:2px 8px;border-radius:10px;}
.habit-grid{display:grid;grid-template-columns:120px repeat(7,1fr);gap:4px;align-items:center;margin-bottom:10px;}
.habit-grid .hd{font-size:.7em;text-align:center;opacity:.7;}
.circle{width:20px;height:20px;border-radius:50%;border:2px solid var(--text);margin:0 auto;cursor:pointer;flex-shrink:0;}
.circle.on{background:var(--accent);}
.weekwrap{border:2px dashed var(--wc,var(--accent));border-radius:14px;padding:10px 12px;margin-bottom:16px;position:relative;overflow:hidden;background:var(--card);}
.weekwrap h2{color:var(--wc,var(--text));}
.weekhead{display:flex;}
.weekhead span{flex:1;text-align:center;font-size:.72em;opacity:.65;}
.weekhead .sp{width:120px;flex:none;}
.habitrow{display:flex;align-items:center;gap:8px;margin:10px 0;}
.namefield{flex:none;width:120px;border-bottom:1px dashed var(--wc,var(--accent));min-height:20px;outline:none;font-size:.85em;padding:2px 0;}
.circles{display:flex;flex:1;gap:4px;}
.monthlabel{display:flex;align-items:baseline;gap:6px;margin:4px 0 2px;}
.monthlabel .dash{flex:1;border-bottom:1px dashed var(--accent);}
.bloom{position:absolute;font-size:2.6em;opacity:.12;pointer-events:none;}
.bloom.tl{top:-14px;left:-14px;}
.bloom.br{bottom:-14px;right:-14px;transform:rotate(20deg);}
.quotewrap{position:relative;margin:12px 0 18px;padding:8px 38px;}
.dayquote{font-family:'Brush Script MT',cursive;font-size:1.45em;color:var(--accent);line-height:1.3;text-align:center;}
.dayquote .hl{text-decoration:underline wavy var(--accent2);text-decoration-thickness:2px;text-underline-offset:3px;}
.charm{position:absolute;font-size:1.25em;opacity:.9;}
.charm.c1{top:-8px;left:2px;transform:rotate(-14deg);}
.charm.c2{top:-12px;right:6px;transform:rotate(12deg);}
.charm.c3{bottom:-10px;right:38%;transform:rotate(-8deg);}
.tasklines{margin-top:8px;}
.tasklines .ln{border-bottom:1px dashed var(--accent);min-height:22px;padding:2px 4px;outline:none;font-size:.85em;}
.tasklines h3{font-size:.75em;opacity:.65;margin:4px 0;text-transform:uppercase;letter-spacing:.5px;}
.petal{position:fixed;top:-20px;font-size:1.2em;animation:fall linear infinite;opacity:.7;pointer-events:none;z-index:1;}
@keyframes fall{to{transform:translateY(110vh) rotate(360deg);}}
.navrow{display:flex;justify-content:space-between;margin-top:10px;}
.navrow button{background:var(--accent);border:none;color:#fff;padding:8px 14px;border-radius:20px;cursor:pointer;}
.remindbtn{background:var(--accent);border:none;color:#fff;padding:10px 14px;border-radius:10px;cursor:pointer;font-size:.9em;width:100%;}
.screentime{display:flex;align-items:center;gap:10px;}
.screentime input{width:70px;border:1px solid var(--accent2);border-radius:8px;padding:4px 6px;font-size:1em;background:var(--card);color:var(--text);}
.daystrip{display:none;}
.pagecard h3{margin:0 0 6px;}
.addpagebar{display:flex;gap:6px;margin-bottom:12px;}
.addpagebar input{flex:1;border:1px solid var(--accent2);border-radius:8px;padding:6px 8px;background:var(--card);color:var(--text);}
.addpagebar button{background:var(--accent);border:none;color:#fff;border-radius:8px;padding:0 14px;cursor:pointer;}
.delpage{float:right;background:none;border:none;color:var(--accent);cursor:pointer;font-size:1.1em;}
</style>
</head>
<body>
<div class="app" id="app"></div>
<div id="splash"><div class="ic">🌸</div><h2>2027 Planner</h2></div>
<nav class="bottom" id="nav">
  <button data-v="month">📅 Month</button>
  <button data-v="day">📝 Day</button>
  <button data-v="habit">✅ Habits</button>
  <button data-v="notes">🌸 Notes</button>
  <button data-v="pages">📓 Pages</button>
</nav>
<script>
const YEAR=2027;
const MONTHS=["January","February","March","April","May","June","July","August","September","October","November","December"];
const THEMES=[
 {bg:"#faf3ea",a:"#e3a79a",a2:"#e7cbb3",c:"#fffaf3",t:"#6b4a3c"},
 {bg:"#faf0ec",a:"#dd9a93",a2:"#f3d6c9",c:"#fffaf5",t:"#7a4a42"},
 {bg:"#f6f3e8",a:"#aec07e",a2:"#e9dcae",c:"#fdfbf0",t:"#5c5a34"},
 {bg:"#f5f1ea",a:"#b9a5c9",a2:"#cfe0c7",c:"#fdfaf5",t:"#5a4a5e"},
 {bg:"#faf0e4",a:"#d99a6c",a2:"#f0cf9e",c:"#fff8ef",t:"#7a4a28"},
 {bg:"#f3f3ea",a:"#8fb3bb",a2:"#e9dc98",c:"#fbfbf2",t:"#3e5a5e"},
 {bg:"#f2f3e9",a:"#8bb795",a2:"#e2d8ab",c:"#fbfcf2",t:"#3a5e46"},
 {bg:"#f7efdc",a:"#cc9c30",a2:"#b6c57c",c:"#fffaec",t:"#6b4e10"},
 {bg:"#f7ece0",a:"#bd7d49",a2:"#d9ad5e",c:"#fff6ec",t:"#6b3e14"},
 {bg:"#f6e9db",a:"#b16533",a2:"#9c6f9c",c:"#fff4ea",t:"#5e2e10"},
 {bg:"#f6e9ce",a:"#a67d33",a2:"#7a4040",c:"#fff8ec",t:"#4e3410"},
 {bg:"#eef0e6",a:"#4f7a5e",a2:"#9a4e4e",c:"#f6fbf0",t:"#2e4a34"}
];
const FEST={ // approximate dates; lunar festivals to be confirmed nearer 2027
 "2027-01-01":["New Year","🎉"], "2027-01-14":["Makar Sankranti","🪁"],
 "2027-02-14":["Valentine's Day","💗"], "2027-03-04":["Holi","🎨"],
 "2027-03-20":["Ugadi","🌿"], "2027-08-28":["Raksha Bandhan","🧵"],
 "2027-09-04":["Ganesh Chaturthi","🐘"], "2027-10-10":["Dussehra","🏹"],
 "2027-10-29":["Diwali","🪔"], "2027-12-25":["Christmas","🎄"]
};
const QUOTES=["I am exactly where I need to be.","Small steps, steady growth.","Bloom at your own pace.","Today is a fresh page.","Calm mind, clear plan.","Grow through what you go through.","Breathe. Plan. Begin.","Every day is a new season.","Progress, not perfection.","Gather your thoughts, plant your day.","Soft focus, strong roots.","New year, same gentle you."];
let today=new Date(2027,0,1);
let cur={y:2027,m:0,d:1};
let view="month";
function pad(n){return n<10?"0"+n:n;}
function key(y,m,d){return y+"-"+pad(m+1)+"-"+pad(d);}
function ls(k){try{return JSON.parse(localStorage.getItem(k));}catch(e){return null;}}
function save(k,v){try{localStorage.setItem(k,JSON.stringify(v));}catch(e){}}
function applyTheme(m){
  const t=THEMES[m];
  document.documentElement.style.setProperty('--bg',t.bg);
  document.documentElement.style.setProperty('--accent',t.a);
  document.documentElement.style.setProperty('--accent2',t.a2);
  document.documentElement.style.setProperty('--card',t.c);
  document.documentElement.style.setProperty('--text',t.t);
  document.body.style.background=`linear-gradient(160deg,${t.bg},${t.a2} 180%)`;
}
function dayOfWeek(y,m,d){return new Date(y,m,d).getDay();} // 0=Sun
function daysInMonth(y,m){return new Date(y,m+1,0).getDate();}
function renderMonth(){
  applyTheme(cur.m);
  setBG(dayOfYear(cur.y,cur.m,1));
  const dim=daysInMonth(cur.y,cur.m);
  const first=dayOfWeek(cur.y,cur.m,1);
  let cells="";
  const wds=["S","M","T","W","T","F","S"];
  wds.forEach(w=>cells+=`<div class="wd">${w}</div>`);
  for(let i=0;i<first;i++) cells+=`<div></div>`;
  for(let d=1;d<=dim;d++){
    const k=key(cur.y,cur.m,d);
    const dw=dayOfWeek(cur.y,cur.m,d);
    const we=(dw===0||dw===6)?" weekend":"";
    const fest=FEST[k]?" fest":"";
    const isToday=(cur.y===2027&&cur.m===today.getMonth()&&d===today.getDate())?" today":"";
    cells+=`<div class="day${we}${fest}${isToday}" onclick="openDay(${d})">${d}</div>`;
  }
  document.getElementById('app').innerHTML=`
  <header class="top">
   <div class="monthbar">
     <button onclick="shiftMonth(-1)">‹</button>
     <h1>${MONTHS[cur.m]} ${cur.y}</h1>
     <button onclick="shiftMonth(1)">›</button>
   </div>
   <div class="quote">"${QUOTES[cur.m]}"</div>
  </header>
  <div class="view">
    <div class="card"><div class="month-grid">${cells}</div></div>
  </div>`;
  setActiveNav('month'); spawnAmbient();
}
function shiftMonth(n){cur.m+=n; if(cur.m<0){cur.m=11;} if(cur.m>11){cur.m=0;} renderMonth();}
function openDay(d){cur.d=d; view="day"; renderDay();}
function shiftDay(n){
  let dt=new Date(cur.y,cur.m,cur.d); dt.setDate(dt.getDate()+n);
  cur.y=dt.getFullYear(); cur.m=dt.getMonth(); cur.d=dt.getDate();
  renderDay();
}
function renderDay(){
  applyTheme(cur.m);
  const k=key(cur.y,cur.m,cur.d);
  const dw=dayOfWeek(cur.y,cur.m,cur.d);
  const wdNames=["S","M","T","W","T","F","S"];
  let wdrow=wdNames.map((w,i)=>`<span class="${i===dw?'cur':''}">${w}</span>`).join("");
  const data=ls("day:"+k)||{};
  const hours=["6-7 AM","7-8 AM","8-9 AM","9-10 AM","10-11 AM","11-12 PM","12-1 PM","1-2 PM","2-3 PM","3-4 PM","4-5 PM","5-6 PM","6-7 PM","7-8 PM","8-9 PM"];
  let rows=hours.map((h,i)=>`<tr><td class="t">${h}</td><td class="e" contenteditable oninput="saveDay()" id="h${i}">${data.sched&&data.sched[i]?data.sched[i]:""}</td></tr>`).join("");
  let fest=FEST[k]?`<span class="festival-tag">${FEST[k][1]} ${FEST[k][0]}</span>`:"";
  const quoteHTML=dayQuoteHTML(dayOfYear(cur.y,cur.m,cur.d),FEST[k],(dw===0||dw===6));
  const sig=setBG(dayOfYear(cur.y,cur.m,cur.d));
  document.getElementById('app').innerHTML=`
  <header class="top">
    <div class="dayhead"><h1>Daily Planner</h1>${fest}</div>
    <div>${MONTHS[cur.m]} ${cur.d}, ${cur.y}</div>
    <div class="wdrow">${wdrow}</div>
    ${quoteHTML}
  </header>
  <div class="view">
    <div class="card"><h2>Today's Schedule</h2><table class="sched">${rows}</table></div>
    <div class="card"><h2>Top Priorities</h2><div class="checklist">
      ${[0,1,2,3].map(i=>`<div><input type="checkbox" ${data.pri&&data.pri[i]&&data.pri[i].c?'checked':''} onchange="togglePri(${i},this)"><span contenteditable oninput="savePriText(${i},this)" style="flex:1">${data.pri&&data.pri[i]?data.pri[i].t||'':''}</span></div>`).join("")}
    </div></div>
    <div class="card"><h2>Today's Goal</h2><textarea rows="2" class="lined" oninput="saveDay()" id="goal">${data.goal||""}</textarea></div>
    <div class="card"><h2>Appointments</h2><div class="checklist">
      ${[0,1,2,3].map(i=>`<div><input type="checkbox" ${data.appt&&data.appt[i]&&data.appt[i].c?'checked':''} onchange="toggleAppt(${i},this)"><span contenteditable oninput="saveApptText(${i},this)" style="flex:1">${data.appt&&data.appt[i]?data.appt[i].t||'':''}</span></div>`).join("")}
    </div></div>
    <div class="card"><h2>Notes</h2><textarea rows="4" class="lined" oninput="saveDay()" id="notes">${data.notes||""}</textarea></div>
    <div class="card screentime"><h2 style="margin:0">Screen Time</h2><input type="number" min="0" step="0.25" id="screentime" value="${data.screentime||""}" oninput="saveDay()" placeholder="0">hrs</div>
    <div class="card"><h2>Reminders</h2><button class="remindbtn" onclick="icsReminder()">📅 Add daily reminder to Calendar</button><div id="remindstatus" style="font-size:.8em;margin-top:6px;opacity:.75;"></div></div>
    <div class="navrow"><button onclick="shiftDay(-1)">◀ Prev</button><button onclick="shiftDay(1)">Next ▶</button></div>
  </div>`;
  setActiveNav('day'); spawnAmbient(k,dw,sig.motif);
}
function curData(){const k=key(cur.y,cur.m,cur.d);return ls("day:"+k)||{sched:[],pri:[],appt:[],goal:"",notes:"",screentime:""};}
function saveDay(){
  const k=key(cur.y,cur.m,cur.d); const d=curData();
  d.sched=[]; for(let i=0;i<15;i++){const e=document.getElementById('h'+i); d.sched[i]=e?e.innerText:"";}
  d.goal=document.getElementById('goal').innerText||document.getElementById('goal').value;
  d.notes=document.getElementById('notes').innerText||document.getElementById('notes').value;
  const st=document.getElementById('screentime'); d.screentime=st?st.value:"";
  save("day:"+k,d);
}
function dayOfYear(y,m,d){return Math.round((new Date(y,m,d)-new Date(y,0,0))/864e5);}
const STRIP=["#e9a8a0","#c9b6ea","#8fb3bb","#aec07e","#e8a87a","#9ec9a8"];
const MOTIFS=["🍃","🌸","🌊","✨","🍂","☁️","🌙","🌼","🍁","💧","🌟","🥍"];
const FLOWERS=["🌸","🌺","🌼","🌻","🌹","🌿","🍁","🎴"];
const QDAY=["I am exactly where I need to be.","Soft days build strong roots.","Let today be gentle.","Breathe in calm, breathe out hurry.","Small steps still move me forward.","I trust my own quiet pace.","Today asks only for presence.","I choose ease over pressure.","My worth isn't measured in tasks done.","Calm mind, clear path.","I am allowed to rest here.","One gentle step at a time.","Today I water my own growth.","Peace is also productive.","I meet today with an open heart.","Let this day unfold softly.","I am rooted, even when still.","Stillness is not falling behind.","Today I choose kindness toward myself.","My pace is mine to keep.","I welcome today just as it is.","There is quiet strength in showing up.","I let go of what I can't carry.","Today, enough is enough.","I bloom a little more each day.","Gentleness is also discipline.","I trust the slow unfolding.","My calm is a quiet kind of power.","Today I give myself grace.","Even small joys count fully.","I honor my own rhythm today.","Soft focus still sees clearly.","I am becoming, not behind.","Today, I breathe before I begin.","My peace is not up for negotiation.","I carry today lightly.","Growth doesn't always look loud.","I choose presence over perfection.","Today is simply mine to live.","I let today be enough.","A quiet day is still a full one.","I nurture what matters, gently.","Today, I listen to myself first.","Ease is allowed.","I move with the day, not against it.","My softness is not weakness.","Today I choose steady over rushed.","I am held by my own routine.","Let today be simply okay.","I return to calm, again and again."];
const CHARMS=["☀️","🌙","🍃","🌸","⭐","💧","🎀","🍵","🩷","🕊️"];
function dayQuoteHTML(doy,festPair,isWeekend){
  const q=QDAY[doy%QDAY.length];
  const words=q.split(" ");
  const hi=Math.max(0,words.length-2);
  words[hi]=`<span class="hl">${words[hi]}</span>`;
  const c1=festPair?festPair[1]:CHARMS[doy%CHARMS.length];
  const c2=CHARMS[(doy+3)%CHARMS.length];
  const c3=isWeekend?"🌸":CHARMS[(doy+7)%CHARMS.length];
  return `<div class="quotewrap"><span class="charm c1">${c1}</span><span class="charm c2">${c2}</span><span class="charm c3">${c3}</span><div class="dayquote">“${words.join(" ")}”</div></div>`;
}
function daySig(doy){return {hue:(doy*47)%360, pattern:doy%5, motif:MOTIFS[doy%MOTIFS.length]};}
function setBG(doy){
  let el=document.getElementById('bgpattern');
  if(!el){el=document.createElement('div'); el.id='bgpattern'; document.body.insertBefore(el,document.body.firstChild);}
  const sig=daySig(doy);
  el.style.filter='hue-rotate('+sig.hue+'deg)';
  let flowers="";
  for(let i=0;i<9;i++){
    const seed=(doy*31+i*17)%100;
    const seed2=(doy*53+i*29)%100;
    const size=1.3+((doy+i*7)%4)*0.5;
    const opac=0.1+((doy+i*5)%4)*0.04;
    const rot=((doy+i*11)%360);
    const f=FLOWERS[(doy+i*3)%FLOWERS.length];
    flowers+=`<span class="flr" style="left:${seed}%;top:${seed2}%;font-size:${size}em;opacity:${opac};transform:rotate(${rot}deg)">${f}</span>`;
  }
  el.innerHTML=flowers;
  return sig;
}
function togglePri(i,el){const d=curData(); d.pri=d.pri||[]; d.pri[i]=d.pri[i]||{}; d.pri[i].c=el.checked; save("day:"+key(cur.y,cur.m,cur.d),d);}
function savePriText(i,el){const d=curData(); d.pri=d.pri||[]; d.pri[i]=d.pri[i]||{}; d.pri[i].t=el.innerText; save("day:"+key(cur.y,cur.m,cur.d),d);}
function toggleAppt(i,el){const d=curData(); d.appt=d.appt||[]; d.appt[i]=d.appt[i]||{}; d.appt[i].c=el.checked; save("day:"+key(cur.y,cur.m,cur.d),d);}
function saveApptText(i,el){const d=curData(); d.appt=d.appt||[]; d.appt[i]=d.appt[i]||{}; d.appt[i].t=el.innerText; save("day:"+key(cur.y,cur.m,cur.d),d);}
function renderHabit(){
  applyTheme(cur.m);
  const mk="habit:"+cur.y+"-"+pad(cur.m+1);
  const data=ls(mk)||{names:["","","","","","","","","","","","","","","",""],checks:{}};
  const wColors=["#e07a5f","#6b9080","#d9a441","#4d7ea8"];
  const blooms=["🌸","🌼","🌺","🌿"];
  let weeks="";
  for(let w=0;w<4;w++){
    let rows="";
    for(let r=0;r<4;r++){
      let circles="";
      for(let c=0;c<7;c++){
        const id=w+"_"+r+"_"+c;
        const on=data.checks[id]?"on":"";
        circles+=`<div class="circle ${on}" onclick="toggleHabit('${mk}','${id}',this)"></div>`;
      }
      rows+=`<div class="habitrow"><span class="namefield" contenteditable oninput="saveHabitName('${mk}',${w},${r},this)">${(data.names[w*4+r])||""}</span><div class="circles">${circles}</div></div>`;
    }
    weeks+=`<div class="weekwrap" style="--wc:${wColors[w]}"><div class="bloom tl">${blooms[w]}</div><div class="bloom br">${blooms[w]}</div><h2>Week ${w+1}</h2><div class="weekhead"><span class="sp"></span>${["Sun","Mon","Tue","Wed","Thu","Fri","Sat"].map(x=>`<span>${x}</span>`).join("")}</div>${rows}<div class="tasklines"><h3>Tasks this week</h3>${[0,1,2].map(li=>`<div class="ln" contenteditable oninput="saveWeekLine('${mk}',${w},${li},this)">${(data.lines&&data.lines[w]&&data.lines[w][li])||""}</div>`).join("")}</div></div>`;
  }
  document.getElementById('app').innerHTML=`<header class="top"><h1 style="text-transform:lowercase;font-weight:bold">habit tracker</h1><div class="monthlabel">Month: <span class="dash"></span> <b>${MONTHS[cur.m]} ${cur.y}</b></div></header><div class="view">${weeks}</div>`;
  setActiveNav('habit'); spawnAmbient();
}
function toggleHabit(mk,id,el){const d=ls(mk)||{names:[],checks:{}}; d.checks[id]=!d.checks[id]; save(mk,d); el.classList.toggle('on');}
function saveWeekLine(mk,w,li,el){const d=ls(mk)||{names:[],checks:{},lines:{}}; d.lines=d.lines||{}; d.lines[w]=d.lines[w]||[]; d.lines[w][li]=el.innerText; save(mk,d);}
function saveHabitName(mk,w,r,el){const d=ls(mk)||{names:[],checks:{}}; d.names=d.names||[]; d.names[w*4+r]=el.innerText; save(mk,d);}
function renderNotes(){
  applyTheme(cur.m);
  const nk="freenotes:"+cur.y+"-"+pad(cur.m+1);
  const val=ls(nk)||"";
  document.getElementById('app').innerHTML=`<header class="top"><h1>Notes & Ideas</h1><div>${MONTHS[cur.m]} ${cur.y}</div></header>
  <div class="view"><div class="card"><textarea rows="18" class="lined" oninput="save('${nk}',this.value)">${val}</textarea></div></div>`;
  setActiveNav('notes'); spawnAmbient();
}
function getPages(){return ls("custompages")||[];}
function savePages(p){save("custompages",p);}
function addPage(){
  const inp=document.getElementById('newpagetitle'); const title=inp.value.trim();
  if(!title)return;
  const p=getPages(); p.push({id:Date.now(),title:title,content:""}); savePages(p);
  renderPages();
}
function editPageTitle(id,el){const p=getPages(); const pg=p.find(x=>x.id===id); if(pg){pg.title=el.innerText; savePages(p);}}
function editPageContent(id,el){const p=getPages(); const pg=p.find(x=>x.id===id); if(pg){pg.content=el.value; savePages(p);}}
function deletePage(id){const p=getPages().filter(x=>x.id!==id); savePages(p); renderPages();}
function renderPages(){
  applyTheme(cur.m);
  const pages=getPages();
  let html=pages.map(pg=>`<div class="card pagecard"><button class="delpage" onclick="deletePage(${pg.id})">✕</button><h3 contenteditable oninput="editPageTitle(${pg.id},this)">${pg.title}</h3><textarea rows="8" class="lined" oninput="editPageContent(${pg.id},this)">${pg.content||""}</textarea></div>`).join("");
  document.getElementById('app').innerHTML=`<header class="top"><h1>Your Pages</h1><div>Create anything — lists, plans, sketches in words</div></header>
  <div class="view"><div class="addpagebar"><input id="newpagetitle" placeholder="New page title"><button onclick="addPage()">+ Add</button></div>${html||'<div class="card">No pages yet — add one above.</div>'}</div>`;
  setActiveNav('pages'); spawnAmbient();
}
function setActiveNav(v){
  document.querySelectorAll('#nav button').forEach(b=>b.classList.toggle('active',b.dataset.v===v));
}
document.getElementById('nav').addEventListener('click',e=>{
  const b=e.target.closest('button'); if(!b)return;
  view=b.dataset.v;
  if(view==="month")renderMonth(); else if(view==="day")renderDay(); else if(view==="habit")renderHabit(); else if(view==="notes")renderNotes(); else renderPages();
});
let touchX=0;
document.addEventListener('touchstart',e=>touchX=e.touches[0].clientX);
document.addEventListener('touchend',e=>{
  const dx=e.changedTouches[0].clientX-touchX;
  if(Math.abs(dx)>60){ if(view==="day"){ shiftDay(dx<0?1:-1);} else if(view==="month"){ shiftMonth(dx<0?1:-1);} }
});
function spawnAmbient(k,dw,motif){
  document.querySelectorAll('.petal').forEach(p=>p.remove());
  const fest=k&&FEST[k];
  const isWeekend=dw===0||dw===6;
  let emoji=motif||"🍃", count=5;
  if(fest){ emoji=fest[1]; count=12; }
  else if(isWeekend){ emoji="🌸"; count=7; }
  for(let i=0;i<count;i++){
    const p=document.createElement('div');
    p.className="petal"; p.textContent=emoji;
    p.style.left=Math.random()*100+"vw";
    p.style.animationDuration=(6+Math.random()*6)+"s";
    p.style.animationDelay=(Math.random()*5)+"s";
    document.body.appendChild(p);
  }
}
renderMonth();
const manifest={name:"2027 Planner",short_name:"Planner",start_url:location.href,display:"standalone",background_color:"#faf3ea",theme_color:"#e3a79a",icons:[{src:"data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'%3E%3Crect width='100' height='100' rx='22' fill='%23faf3ea'/%3E%3Ctext x='50' y='64' font-size='54' text-anchor='middle'%3E%F0%9F%8C%B8%3C/text%3E%3C/svg%3E",sizes:"192x192",type:"image/svg+xml"}]};
document.getElementById('manifestlink').setAttribute('href','data:application/manifest+json,'+encodeURIComponent(JSON.stringify(manifest)));
setTimeout(()=>{const s=document.getElementById('splash'); if(s){s.classList.add('hide'); setTimeout(()=>s.remove(),700);}},900);
async function icsReminder(){
  const status=document.getElementById('remindstatus');
  const ics="BEGIN:VCALENDAR\r\nVERSION:2.0\r\nPRODID:-//2027 Planner//EN\r\nBEGIN:VEVENT\r\nUID:planner-"+Date.now()+"@2027planner\r\nDTSTAMP:20270101T000000\r\nDTSTART:20270101T193000\r\nDTEND:20270101T194500\r\nRRULE:FREQ=DAILY;UNTIL=20271231T235959\r\nSUMMARY:Planner check-in\r\nDESCRIPTION:Review your schedule, priorities and habits for today.\r\nEND:VEVENT\r\nEND:VCALENDAR\r\n";
  try{
    const downloads=await claude.use('downloads');
    if(!downloads){ if(status)status.textContent='Reminders aren\'t available in this view.'; return; }
    const r=await downloads.save({filename:'planner-reminder.ics',data:ics});
    if(status)status.textContent=r?'Saved! Open the file to add it to your Calendar app.':'Could not save the reminder file.';
  }catch(e){ if(status)status.textContent='Reminders aren\'t available in this view.'; }
}
</script>
</body>
</html>
<img width="512" height="512" alt="icon-512" src="https://github.com/user-attachments/assets/a6260edd-4728-40c5-8475-a1f399858a09" />
<img width="192" height="192" alt="icon-192" src="https://github.com/user-attachments/assets/bc721ed1-8c0e-4de2-8514-c32d85d30ca0" />
