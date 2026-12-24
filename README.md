<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>2027 Telugu Planner</title>
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<meta name="apple-mobile-web-app-title" content="2027 Planner">
<meta name="theme-color" content="#e3a79a">
<link id="manifestlink" rel="manifest">
<style>
#splash{position:fixed;inset:0;z-index:999;background:#faf3ea;display:flex;flex-direction:column;align-items:center;justify-content:center;transition:opacity .6s ease;}
#splash .ic{font-size:4em;animation:splashpop 1s ease;}
#splash h2{font-family:Georgia,'Times New Roman',serif;color:#6b4a3c;margin-top:10px;letter-spacing:1px;}
@keyframes splashpop{0%{transform:scale(.6);opacity:0;}60%{transform:scale(1.08);opacity:1;}100%{transform:scale(1);}}
#splash.hide{opacity:0;pointer-events:none;}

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
  min-height:100vh; padding-top:env(safe-area-inset-top,0px); padding-bottom:env(safe-area-inset-bottom,0px);
  transition:background 1s ease;
}
html{scroll-padding-top:env(safe-area-inset-top,0px);}
h1,h2,h3{font-family:Georgia,'Times New Roman',serif; margin:0 0 6px;}
.app{max-width:480px;margin:0 auto;min-height:100vh;display:flex;flex-direction:column;padding-bottom:76px;position:relative;z-index:1;}
#bgpattern{position:fixed;inset:0;z-index:0;pointer-events:none;overflow:hidden;transition:filter 1.2s ease;}
#bgpattern .flr{position:absolute;}
header.top{padding:16px 18px 8px;}
.quote{font-style:italic;font-family:'Brush Script MT',cursive;font-size:1.3em;opacity:.85;}
.view{padding:10px 16px 20px;animation:fadeIn .4s ease;}
@keyframes fadeIn{from{opacity:0;transform:translateY(8px);}to{opacity:1;transform:none;}}
.card{background:var(--card);border-radius:16px;padding:14px;margin-bottom:14px;box-shadow:0 2px 10px rgba(0,0,0,.06);position:relative;}
.month-grid{display:grid;grid-template-columns:repeat(7,1fr);gap:5px;text-align:center;}
.month-grid .wd{font-size:.72em;opacity:.6;font-weight:bold;}
.month-grid .day{background:var(--accent2);border-radius:10px;padding:8px 2px;cursor:pointer;font-weight:bold;position:relative;min-height:42px;display:flex;flex-direction:column;align-items:center;justify-content:center;}
.month-grid .day.weekend{background:var(--accent);color:#fff;}
.month-grid .day.fest::after{content:"✦";position:absolute;top:2px;right:4px;font-size:.6em;}
.month-grid .day.bday::before{content:"🎂";position:absolute;top:1px;left:3px;font-size:.62em;}
.month-grid .day.today{outline:2px solid var(--text);}
.monthbar{display:flex;align-items:center;justify-content:space-between;margin-bottom:8px;}
.monthbar button{background:none;border:none;font-size:1.3em;color:var(--text);cursor:pointer;}
.toolbar{display:flex;gap:8px;flex-wrap:wrap;margin-bottom:10px;}
.pillbtn{background:var(--card);color:var(--text);border:1px solid var(--accent);border-radius:999px;padding:6px 12px;font-size:.8em;cursor:pointer;}
.pillbtn.primary{background:var(--accent);color:#fff;border-color:var(--accent);}
nav.bottom{position:fixed;bottom:0;left:0;right:0;background:var(--card);display:flex;
  padding-bottom:env(safe-area-inset-bottom,0px);box-shadow:0 -2px 10px rgba(0,0,0,.08);z-index:10;}
nav.bottom button{flex:1;border:none;background:none;padding:10px 0;font-size:.78em;color:var(--text);opacity:.6;cursor:pointer;}
nav.bottom button.active{opacity:1;font-weight:bold;border-top:3px solid var(--accent);}
.dayhead{display:flex;justify-content:space-between;align-items:flex-start;gap:8px;flex-wrap:wrap;}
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
.festival-tag{font-size:.72em;background:var(--accent);color:#fff;padding:3px 9px;border-radius:12px;display:inline-block;margin:2px 4px 2px 0;}
.bday-tag{font-size:.72em;background:#7c5295;color:#fff;padding:3px 9px;border-radius:12px;display:inline-block;margin:2px 4px 2px 0;}
.event-list{margin:6px 0 0;padding-left:18px;font-size:.85em;line-height:1.45;}
.habit-grid{display:grid;grid-template-columns:120px repeat(7,1fr);gap:4px;align-items:center;margin-bottom:10px;}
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
.screentime{display:flex;align-items:center;gap:10px;}
.screentime input{width:70px;border:1px solid var(--accent2);border-radius:8px;padding:4px 6px;font-size:1em;background:var(--card);color:var(--text);}

/* Notes theme decoration */
.notes-frame{
  border:2px solid var(--accent);
  border-radius:18px;
  overflow:hidden;
  box-shadow:0 4px 16px rgba(0,0,0,.07);
}
.washi-bar{
  background:repeating-linear-gradient(45deg,var(--accent),var(--accent) 12px,var(--accent2) 12px,var(--accent2) 24px);
  padding:8px 14px;
  display:flex;justify-content:space-between;align-items:center;
  color:#fff;font-size:.85em;font-weight:bold;text-shadow:0 1px 2px rgba(0,0,0,.25);
}
.notes-corners{position:relative;padding:14px;background:var(--card);}
.notes-corners::before,.notes-corners::after{
  content:attr(data-motif);
  position:absolute;font-size:1.5em;opacity:.28;pointer-events:none;
}
.notes-corners::before{top:6px;right:10px;}
.notes-corners::after{bottom:6px;left:10px;}

/* Custom pages */
.addpagebar{display:flex;gap:6px;margin-bottom:12px;flex-wrap:wrap;}
.addpagebar input[type="text"]{flex:1;min-width:160px;border:1px solid var(--accent2);border-radius:8px;padding:8px;background:var(--card);color:var(--text);}
.addpagebar button{background:var(--accent);border:none;color:#fff;border-radius:8px;padding:8px 14px;cursor:pointer;}
.pagecard-head{display:flex;align-items:center;justify-content:space-between;gap:8px;margin-bottom:8px;}
.pagecard-controls{display:flex;align-items:center;gap:6px;}
.delpage{background:none;border:none;color:var(--accent);cursor:pointer;font-size:1.1em;}

/* Birthday & Pop-up modals */
.modal-backdrop{position:fixed;inset:0;background:rgba(0,0,0,.42);z-index:200;display:none;align-items:center;justify-content:center;padding:16px;}
.modal-backdrop.open{display:flex;}
.modal-card{background:var(--card);color:var(--text);border-radius:20px;padding:18px;max-width:420px;width:100%;box-shadow:0 12px 32px rgba(0,0,0,.22);border:2px solid var(--accent);}
.modal-card .row{display:flex;gap:8px;margin:8px 0;flex-wrap:wrap;}
.modal-card input,.modal-card select{border:1px solid var(--accent2);border-radius:10px;padding:8px;background:var(--bg);color:var(--text);font-family:inherit;}
.bday-item{display:flex;justify-content:space-between;align-items:center;padding:6px 0;border-bottom:1px dashed var(--accent2);font-size:.88em;}
</style>
</head>
<body>
<div class="app" id="app"></div>
<div id="splash"><div class="ic">🌸</div><h2>2027 Planner</h2></div>

<div class="modal-backdrop" id="eventModal" role="dialog" aria-modal="true">
  <div class="modal-card">
    <h2 id="modalTitle">Today's Highlights</h2>
    <div id="modalBody" style="font-size:.9em;line-height:1.5;margin:8px 0 12px;"></div>
    <div style="display:flex;gap:8px;justify-content:flex-end;">
      <button class="pillbtn" onclick="openBirthdayModal()">🎂 Edit Birthdays</button>
      <button class="pillbtn primary" onclick="closeEventModal()">Close</button>
    </div>
  </div>
</div>

<div class="modal-backdrop" id="bdayModal" role="dialog" aria-modal="true">
  <div class="modal-card">
    <h2>Birthdays (Repeats Yearly)</h2>
    <div class="row">
      <input id="bdayName" placeholder="Name" style="flex:1;min-width:120px;">
      <input id="bdayDate" type="date" min="2027-01-01" max="2027-12-31">
      <button class="pillbtn primary" onclick="addBirthday()">Add</button>
    </div>
    <div id="bdayList" style="max-height:220px;overflow:auto;"></div>
    <div style="display:flex;justify-content:flex-end;margin-top:12px;">
      <button class="pillbtn primary" onclick="closeBirthdayModal()">Done</button>
    </div>
  </div>
</div>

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
const PAGE_PALETTE=["#fde8e4","#e8f3ea","#ece6f7","#fff3d6","#e3f1f6","#fbe6f0","#e9f2dc","#f8e8dc"];

// Bilingual Telugu + English 2027 calendar entries from uploaded PDF (truncated PDF entries noted)
const TELUGU_CAL_2027 = {
  "2027-01-01": [["🎉", "ఆంగ్ల సంవత్సరాది / New Year"]],
  "2027-01-03": [["🪷", "సఫల ఏకాదశి / Saphala Ekadashi"]],
  "2027-01-05": [["🔱", "మాస శివరాత్రి, ప్రదోష వ్రతం, షబ్-ఎ-మేరాజ్ / Masa Shivaratri, Pradosha Vratam"]],
  "2027-01-06": [["✨", "ఎపిఫని / Epiphany"]],
  "2027-01-07": [["🌑", "అమావాస్య / Amavasya"]],
  "2027-01-09": [["🌙", "చంద్రోదయం / Moonrise"]],
  "2027-01-11": [["🙏", "చతుర్థి వ్రతం, సోమవారం వ్రతం / Chaturthi & Somavara Vratam"]],
  "2027-01-12": [["🇮🇳", "స్వామి వివేకానంద జయంతి, నేషనల్ యూత్ డే / National Youth Day"]],
  "2027-01-14": [["🌾", "భోగి, స్కంద షష్టి / Bhogi, Skanda Shashthi"]],
  "2027-01-15": [["🪁", "మకర సంక్రాంతి / Makar Sankranti"]],
  "2027-01-16": [["🐄", "కనుమ / Kanuma"]],
  "2027-01-18": [["🪷", "పుష్య పుత్రద ఏకాదశి / Putrada Ekadashi"]],
  "2027-01-20": [["🔱", "ప్రదోష వ్రతం / Pradosha Vratam"]],
  "2027-01-22": [["🌕", "పౌర్ణమి, శ్రీ సత్యనారాయణ పూజ / Pournami, Satyanarayana Puja"]],
  "2027-01-23": [["🇮🇳", "షబ్-ఎ-బరాత్, నేతాజీ జయంతి / Netaji Jayanti"]],
  "2027-01-25": [["🐘", "సంకటహర చతుర్థి / Sankatahara Chaturthi"]],
  "2027-01-26": [["🇮🇳", "రిపబ్లిక్ డే / Republic Day"]],
  "2027-01-28": [["📜", "లాలా లజపతిరాయ్ జయంతి / Lala Lajpat Rai Jayanti"]],
  "2027-01-30": [["🕯️", "మహాత్మాగాంధీ వర్ధంతి / Gandhi Punyatithi"]],

  "2027-02-02": [["🪷", "షట్టిల ఏకాదశి / Shattila Ekadashi"]],
  "2027-02-03": [["🔱", "ప్రదోష వ్రతం / Pradosha Vratam"]],
  "2027-02-04": [["🔱", "మాస శివరాత్రి / Masa Shivaratri"]],
  "2027-02-06": [["🌑", "మౌని అమావాస్య / Mauni Amavasya"]],
  "2027-02-07": [["🌙", "చంద్రోదయం, మాఘ గుప్త నవరాత్రి / Magha Gupta Navaratri"]],
  "2027-02-08": [["🌙", "సోమవారం వ్రతం, రంజాన్ నెల ప్రారంభం / Ramzan Begins"]],
  "2027-02-10": [["🌼", "చతుర్థి వ్రతం, గణేష్ జయంతి, సరస్వతి పూజ, వసంత పంచమి / Vasant Panchami"]],
  "2027-02-12": [["🙏", "స్కంద షష్టి / Skanda Shashthi"]],
  "2027-02-13": [["☀️", "రథసప్తమి, కుంభ సంక్రమణం / Ratha Saptami"]],
  "2027-02-14": [["💗", "భీష్మాష్టమి, వాలెంటైన్స్ డే / Valentine's Day"]],
  "2027-02-17": [["🪷", "జయ ఏకాదశి / Jaya Ekadashi"]],
  "2027-02-18": [["🔱", "ప్రదోష వ్రతం / Pradosha Vratam"]],
  "2027-02-20": [["🌕", "మాఘ పౌర్ణమి, శ్రీ సత్యనారాయణ పూజ / Magha Pournami"]],
  "2027-02-24": [["🐘", "సంకటహర చతుర్థి / Sankatahara Chaturthi"]],
  "2027-02-25": [["✨", "మెహెర్ బాబా జయంతి / Meher Baba Jayanti"]],
  "2027-02-28": [["🔬", "నేషనల్ సైన్స్ డే / National Science Day"]],

  "2027-03-02": [["📜", "స్వామి దయానంద సరస్వతి జయంతి / Dayananda Saraswati Jayanti"]],
  "2027-03-05": [["🔱", "జుమతుల్-విదా, ప్రదోష వ్రతం / Pradosha Vratam"]],
  "2027-03-06": [["🔱", "మాస శివరాత్రి, మహాశివరాత్రి / Maha Shivaratri"]],
  "2027-03-08": [["🌑", "అమావాస్య, సోమవారం వ్రతం / Amavasya"]],
  "2027-03-09": [["🌙", "చంద్రోదయం / Moonrise"]],
  "2027-03-10": [["🌙", "ఈద్-ఉల్-ఫితర్ / Eid-ul-Fitr"]],
  "2027-03-12": [["🙏", "చతుర్థి వ్రతం / Chaturthi Vratam"]],
  "2027-03-14": [["🙏", "స్కంద షష్టి / Skanda Shashthi"]],
  "2027-03-15": [["☀️", "మీన సంక్రమణం / Meena Sankramanam"]],
  "2027-03-16": [["📜", "పొట్టి శ్రీరాములు జయంతి / Potti Sriramulu Jayanti"]],
  "2027-03-20": [["🔱", "ప్రదోష వ్రతం / Pradosha Vratam"]],
  "2027-03-21": [["🔥", "తాటాకు ఆదివారం, హోలిక దహన్ / Holika Dahan"]],
  "2027-03-22": [["🎨", "పౌర్ణమి, హోలీ, శ్రీ సత్యనారాయణ పూజ / Holi, Pournami"]],
  "2027-03-25": [["🐘", "సంకటహర చతుర్థి / Sankatahara Chaturthi"]],
  "2027-03-26": [["✝️", "గుడ్ ఫ్రైడే / Good Friday"]],
  "2027-03-28": [["🐣", "ఈస్టర్ / Easter"]],

  "2027-04-01": [["😄", "ఏప్రిల్ ఫూల్ / April Fools' Day"]],
  "2027-04-02": [["🪷", "పాపమోచని ఏకాదశి / Papamochani Ekadashi"]],
  "2027-04-04": [["🔱", "ప్రదోష వ్రతం / Pradosha Vratam"]],
  "2027-04-05": [["🔱", "మాస శివరాత్రి, బాబూ జగజ్జీవన్ రామ్ జయంతి / Babu Jagjivan Ram Jayanti"]],
  "2027-04-06": [["🌑", "అమావాస్య / Amavasya"]],
  "2027-04-07": [["🌿", "ఉగాడి, చైత్ర నవరాత్రి ప్రారంభం, వరల్డ్ హెల్త్ డే / Ugadi, Chaitra Navaratri"]],
  "2027-04-08": [["🌙", "చంద్రోదయం / Moonrise"]],
  "2027-04-09": [["🐟", "మత్స్య జయంతి / Matsya Jayanti"]],
  "2027-04-10": [["🙏", "చతుర్థి వ్రతం / Chaturthi Vratam"]],
  "2027-04-11": [["📜", "జ్యోతిరావు ఫూలే జయంతి / Jyotirao Phule Jayanti"]],
  "2027-04-12": [["🙏", "సోమవారం వ్రతం, స్కంద షష్టి / Skanda Shashthi"]],
  "2027-04-14": [["☀️", "మేష సంక్రమణం, అంబెడ్కర్ జయంతి / Ambedkar Jayanti"]],
  "2027-04-15": [["🏹", "శ్రీ రామనవమి / Sri Rama Navami"]],
  "2027-04-17": [["🪷", "కామద ఏకాదశి / Kamada Ekadashi"]],
  "2027-04-18": [["🔱", "ప్రదోష వ్రతం / Pradosha Vratam"]],
  "2027-04-20": [["🌕", "చైత్ర పూర్ణమి, హనుమజ్జయంతి / Hanuman Jayanti"]],
  "2027-04-22": [["ℹ️", "PDF entry blank on this date / వివరాలు ఖాళీ"]],
  "2027-04-24": [["🐘", "సంకటహర చతుర్థి / Sankatahara Chaturthi"]],

  "2027-05-01": [["🛠️", "మే డే / May Day"]],
  "2027-05-02": [["🪷", "వరూధిని ఏకాదశి / Varuthini Ekadashi"]],
  "2027-05-04": [["🔱", "మాస శివరాత్రి, ప్రదోష వ్రతం / Pradosha Vratam"]],
  "2027-05-06": [["🌑", "అమావాస్య / Amavasya"]],
  "2027-05-07": [["🌙", "చంద్రోదయం / Moonrise"]],
  "2027-05-08": [["📜", "పరశురామ జయంతి / Parashurama Jayanti"]],
  "2027-05-09": [["✨", "చతుర్థి వ్రతం, అక్షయ తృతీయ, మాతృ దినోత్సవం / Akshaya Tritiya, Mother's Day"]],
  "2027-05-10": [["🙏", "సోమవారం వ్రతం, స్కంద షష్టి / Skanda Shashthi"]],
  "2027-05-13": [["🌸", "శ్రీ శ్రీ రవిశంకర్ జయంతి / Sri Sri Ravi Shankar Jayanti"]],
  "2027-05-15": [["☀️", "వృషభ సంక్రాంతి / Vrishabha Sankramanam"]],
  "2027-05-16": [["🪷", "మోహిని ఏకాదశి / Mohini Ekadashi"]],
  "2027-05-17": [["🌙", "ప్రదోష వ్రతం, సోమా ప్రదోష వ్రతం, బక్రీద్ / Bakrid"]],
  "2027-05-18": [["🦁", "నృసింహ జయంతి / Narasimha Jayanti"]],
  "2027-05-20": [["🌕", "పౌర్ణమి, శ్రీ కూర్మ జయంతి, బుద్ధ పూర్ణిమ / Buddha Pournami"]],
  "2027-05-24": [["🐘", "సంకటహర చతుర్థి / Sankatahara Chaturthi"]],

  "2027-06-01": [["🪷", "అపార ఏకాదశి / Apara Ekadashi"]],
  "2027-06-02": [["🎉", "తెలంగాణ రాష్ట్ర అవతరణ దినోత్సవం, ప్రదోష వ్రతం / Telangana Formation Day"]],
  "2027-06-03": [["🔱", "మాస శివరాత్రి / Masa Shivaratri"]],
  "2027-06-04": [["🌑", "అమావాస్య / Amavasya"]],
  "2027-06-05": [["🌱", "చంద్రోదయం, పర్యావరణ దినోత్సవం / World Environment Day"]],
  "2027-06-06": [["🌙", "ఇస్లామీయ సంవత్సరాది / Islamic New Year"]],
  "2027-06-07": [["🙏", "సోమవారం వ్రతం / Somavara Vratam"]],
  "2027-06-08": [["🙏", "చతుర్థి వ్రతం / Chaturthi Vratam"]],
  "2027-06-09": [["🙏", "శీతల షష్టి, స్కంద షష్టి / Shitala & Skanda Shashthi"]],
  "2027-06-14": [["🪷", "నిర్జల ఏకాదశి / Nirjala Ekadashi"]],
  "2027-06-15": [["☀️", "మిథున సంక్రమణం, అషూరా / Ashura"]],
  "2027-06-16": [["🔱", "ప్రదోష వ్రతం / Pradosha Vratam"]],
  "2027-06-18": [["🌕", "వట సావిత్రి పూర్ణిమ, సత్యనారాయణ వ్రతం / Vat Savitri Pournami"]],
  "2027-06-20": [["💙", "ఫాదర్స్ డే / Father's Day"]],
  "2027-06-22": [["🐘", "అంగారకి సంకష్టి చతుర్థి / Angaraki Sankashti Chaturthi"]],

  "2027-07-01": [["🔱", "ప్రదోష వ్రతం / Pradosha Vratam"]],
  "2027-07-02": [["🔱", "మాస శివరాత్రి / Masa Shivaratri"]],
  "2027-07-03": [["✝️", "సెయింట్ థామస్ డే / St. Thomas Day"]],
  "2027-07-04": [["🌑", "ఆషాఢ గుప్త నవరాత్రి, అల్లూరి సీతారామరాజు జయంతి / Alluri Jayanti"]],
  "2027-07-05": [["🛕", "చంద్రోదయం, పూరీ జగన్నాథ రథోత్సవం / Rath Yatra"]],
  "2027-07-07": [["🙏", "చతుర్థి వ్రతం / Chaturthi Vratam"]],
  "2027-07-08": [["🙏", "కుమార షష్ఠి / Kumara Shashthi"]],
  "2027-07-09": [["🙏", "స్కంద షష్టి / Skanda Shashthi"]],
  "2027-07-11": [["🌍", "ప్రపంచ జనాభా దినోత్సవం / World Population Day"]],
  "2027-07-14": [["🪷", "శయన ఏకాదశి / Shayana Ekadashi"]],
  "2027-07-15": [["🔱", "ప్రదోష వ్రతం / Pradosha Vratam"]],
  "2027-07-17": [["☀️", "కర్కాటక సంక్రమణం / Karkataka Sankramanam"]],
  "2027-07-18": [["🌕", "వ్యాస పూజ, గురు పూర్ణిమ / Guru Pournami"]],
  "2027-07-22": [["🐘", "సంకటహర చతుర్థి / Sankatahara Chaturthi"]],
  "2027-07-29": [["🪷", "కామిక ఏకాదశి / Kamika Ekadashi"]],

  "2027-08-01": [["🤝", "స్నేహితుల దినోత్సవం / Friendship Day"]],
  "2027-08-02": [["🌑", "అమావాస్య, సోమవారం వ్రతం / Amavasya"]],
  "2027-08-03": [["🌙", "చంద్రోదయం / Moonrise"]],
  "2027-08-05": [["🙏", "చతుర్థి వ్రతం / Chaturthi Vratam"]],
  "2027-08-06": [["🐍", "నాగ పంచమి / Naga Panchami"]],
  "2027-08-07": [["🙏", "స్కంద షష్టి / Skanda Shashthi"]],
  "2027-08-12": [["🪷", "శ్రావణ పుత్రద ఏకాదశి / Putrada Ekadashi"]],
  "2027-08-13": [["🪔", "వరలక్ష్మి వ్రతం / Varalakshmi Vratam"]],
  "2027-08-14": [["🔱", "ప్రదోష వ్రతం / Pradosha Vratam"]],
  "2027-08-15": [["🇮🇳", "భారత స్వాతంత్య్ర దినోత్సవం, మిలాద్-ఉన్-నబీ / Independence Day"]],
  "2027-08-16": [["🌕", "శ్రీ సత్యనారాయణ పూజ, పౌర్ణమి వ్రతం / Satyanarayana Puja"]],
  "2027-08-17": [["🧵", "పౌర్ణమి, సింహ సంక్రమణం, రాఖీ / Raksha Bandhan"]],
  "2027-08-19": [["📷", "ప్రపంచ ఛాయాచిత్ర దినోత్సవం / World Photography Day"]],
  "2027-08-20": [["🐘", "సంకటహర చతుర్థి / Sankatahara Chaturthi"]],
  "2027-08-22": [["🙏", "రక్షా పంచమి / Raksha Panchami"]],
  "2027-08-25": [["🦚", "శ్రీ కృష్ణ జన్మాష్టమి / Krishna Janmashtami"]],
  "2027-08-29": [["🔱", "ప్రదోష వ్రతం / Pradosha Vratam"]],
  "2027-08-30": [["🔱", "మాస శివరాత్రి / Masa Shivaratri"]],
  "2027-08-31": [["🌾", "పొలాల అమావాస్య / Polala Amavasya"]],

  "2027-09-01": [["🌙", "చంద్రోదయం / Moonrise"]],
  "2027-09-03": [["🐗", "వరాహ జయంతి / Varaha Jayanti"]],
  "2027-09-04": [["🐘", "చతుర్థి వ్రతం, వినాయక చవితి, ఋషి పంచమి / Vinayaka Chavithi"]],
  "2027-09-05": [["📚", "గురు పూజోత్సవం / Teachers' Day"]],
  "2027-09-06": [["🙏", "స్కంద షష్టి, సోమవారం వ్రతం / Skanda Shashthi"]],
  "2027-09-07": [["🪔", "మహాలక్ష్మి వ్రతం / Mahalakshmi Vratam"]],
  "2027-09-08": [["🌸", "రాధాష్టమి / Radhashtami"]],
  "2027-09-11": [["🪷", "పార్శ్వ ఏకాదశి / Parsva Ekadashi"]],
  "2027-09-13": [["🔱", "ప్రదోష వ్రతం, సోమా ప్రదోష వ్రతం / Pradosha Vratam"]],
  "2027-09-14": [["🌊", "అనంత పద్మనాభ వ్రతం, గణేష్ నిమజ్జనం / Ganesh Visarjan"]],
  "2027-09-15": [["🌕", "పౌర్ణమి, శ్రీ సత్యనారాయణ పూజ / Pournami"]],
  "2027-09-16": [["🕯️", "మహాలయ పక్ష ప్రారంభం / Mahalaya Paksha Begins"]],
  "2027-09-17": [["⚙️", "విశ్వకర్మ జయంతి, కన్య సంక్రాంతి / Vishwakarma Jayanti"]],
  "2027-09-19": [["🐘", "సంకటహర చతుర్థి / Sankatahara Chaturthi"]],
  "2027-09-20": [["🕯️", "మహాభరణి / Mahabharani"]],
  "2027-09-23": [["🪔", "మహాలక్ష్మి వ్రతం సమాప్తి, మధ్య అష్టమి / Madhya Ashtami"]],
  "2027-09-26": [["🪷", "ఇందిర ఏకాదశి / Indira Ekadashi"]],
  "2027-09-27": [["🔱", "ప్రదోష వ్రతం, ప్రపంచ పర్యాటక దినోత్సవం / World Tourism Day"]],
  "2027-09-28": [["🔱", "మాస శివరాత్రి / Masa Shivaratri"]],
  "2027-09-29": [["🌑", "మహాలయ అమావాస్య / Mahalaya Amavasya"]],
  "2027-09-30": [["🌼", "దేవి శరన్నవరాత్రి ప్రారంభం, బతుకమ్మ ప్రారంభం / Navaratri & Bathukamma Begins"]],

  "2027-10-01": [["🌙", "చంద్రోదయం / Moonrise"]],
  "2027-10-02": [["🇮🇳", "గాంధీ జయంతి, లాల్ బహదూర్ శాస్త్రి జయంతి / Gandhi Jayanti"]],
  "2027-10-03": [["🙏", "చతుర్థి వ్రతం / Chaturthi Vratam"]],
  "2027-10-04": [["🙏", "లలితా పంచమి, సోమవారం వ్రతం, ప్రపంచ జంతు దినోత్సవం"]],
  "2027-10-05": [["🙏", "స్కంద షష్టి / Skanda Shashthi"]],
  "2027-10-06": [["🌺", "దుర్గ పూజ, సరస్వతి పూజ ప్రారంభం / Durga Puja Begins"]],
  "2027-10-07": [["📚", "సరస్వతి పూజ, దుర్గాష్టమి / Saraswati Puja, Durgashtami"]],
  "2027-10-08": [["🌺", "మహానవమి / Mahanavami"]],
  "2027-10-09": [["🏹", "విజయదశమి / Vijayadashami"]],
  "2027-10-12": [["🔱", "ప్రదోష వ్రతం / Pradosha Vratam"]],
  "2027-10-15": [["🌕", "వాల్మీకి జయంతి, పౌర్ణమి / Valmiki Jayanti, Pournami"]],
  "2027-10-18": [["☀️", "తులా సంక్రమణం, కార్వా చౌత్, సంకటహర చతుర్థి / Karwa Chauth"]],
  "2027-10-25": [["🪷", "రమ ఏకాదశి / Rama Ekadashi"]],
  "2027-10-26": [["🪷", "వైష్ణవ రమ ఏకాదశి / Vaishnava Rama Ekadashi"]],
  "2027-10-27": [["🪔", "ధన్తేరస్, మాస శివరాత్రి, ప్రదోష వ్రతం / Dhanteras"]],
  "2027-10-29": [["🪔", "దీపావళి / Diwali"]],

  "2027-11-01": [["🙏", "సోమవారం వ్రతం / Somavara Vratam"]],
  "2027-11-02": [["🙏", "చతుర్థి వ్రతం / Chaturthi Vratam"]],
  "2027-11-04": [["☀️", "స్కంద షష్టి, సూర్య షష్టి / Chhath / Surya Shashthi"]],
  "2027-11-06": [["🐄", "గోపాష్టమి / Gopashtami"]],
  "2027-11-10": [["🪷", "ప్రబోధిని ఏకాదశి, కార్తీక శుద్ధ ఏకాదశి / Prabodhini Ekadashi"]],
  "2027-11-12": [["🔱", "విశ్వేశ్వర వ్రతం / Vishweshwara Vratam"]],
  "2027-11-13": [["🌕", "శ్రీ సత్యనారాయణ పూజ, పౌర్ణమి వ్రతం / Satyanarayana Puja"]],
  "2027-11-14": [["🌕", "బాలల దినోత్సవం, గురు నానక్ జయంతి, కార్తీక పౌర్ణమి / Guru Nanak Jayanti"]],
  "2027-11-16": [["🙏", "సౌభాగ్య సుందరి / Saubhagya Sundari"]],
  "2027-11-17": [["☀️", "సంకటహర చతుర్థి, వృశ్చిక సంక్రమణం / Vrishchika Sankramanam"]],
  "2027-11-23": [["🌸", "శ్రీ సత్యసాయిబాబా జయంతి / Sathya Sai Baba Jayanti"]],
  "2027-11-24": [["🪷", "ఉత్పన్న ఏకాదశి / Utpanna Ekadashi"]],
  "2027-11-25": [["🔱", "ప్రదోష వ్రతం / Pradosha Vratam"]],
  "2027-11-26": [["🔱", "మాస శివరాత్రి / Masa Shivaratri"]],
  "2027-11-27": [["🌑", "అమావాస్య / Amavasya"]],
  "2027-11-29": [["🌙", "చంద్రోదయం, సోమవారం వ్రతం / Moonrise"]],

  "2027-12-01": [["🎗️", "ఎయిడ్స్ డే / World AIDS Day"]],
  "2027-12-02": [["🙏", "చతుర్థి వ్రతం / Chaturthi Vratam"]],
  "2027-12-04": [["🙏", "స్కంద షష్టి / Skanda Shashthi"]],
  "2027-12-09": [["📖", "గీతా జయంతి, మోక్షద ఏకాదశి / Gita Jayanti, Mokshada Ekadashi"]],
  "2027-12-11": [["🔱", "ప్రదోష వ్రతం / Pradosha Vratam"]],
  "2027-12-13": [["🌕", "శ్రీ సత్యనారాయణ పూజ, పౌర్ణమి / Pournami"]],
  "2027-12-16": [["☀️", "ధనుస్సంక్రమణం, సంకటహర చతుర్థి / Dhanu Sankramanam"]],
  "2027-12-23": [["🪷", "సఫల ఏకాదశి / Saphala Ekadashi"]],
  "2027-12-24": [["🎄", "క్రిస్మస్ ఈవ్ / Christmas Eve"]],
  "2027-12-25": [["🎄", "మాస శివరాత్రి, ప్రదోష వ్రతం, క్రిస్మస్ / Christmas"]],
  "2027-12-27": [["🌑", "అమావాస్య, సోమవారం వ్రతం / Amavasya"]],
  "2027-12-29": [["🌙", "చంద్రోదయం / Moonrise"]]
};

const QUOTES=["I am exactly where I need to be.","Small steps, steady growth.","Bloom at your own pace.","Today is a fresh page.","Calm mind, clear plan.","Grow through what you go through.","Breathe. Plan. Begin.","Every day is a new season.","Progress, not perfection.","Gather your thoughts, plant your day.","Soft focus, strong roots.","New year, same gentle you."];
const QDAY=["I am exactly where I need to be.","Soft days build strong roots.","Let today be gentle.","Breathe in calm, breathe out hurry.","Small steps still move me forward.","I trust my own quiet pace.","Today asks only for presence.","I choose ease over pressure.","My worth isn't measured in tasks done.","Calm mind, clear path.","I am allowed to rest here.","One gentle step at a time.","Today I water my own growth.","Peace is also productive.","I meet today with an open heart.","Let this day unfold softly.","I am rooted, even when still.","Stillness is not falling behind.","Today I choose kindness toward myself.","My pace is mine to keep.","I welcome today just as it is.","There is quiet strength in showing up.","I let go of what I can't carry.","Today, enough is enough.","I bloom a little more each day.","Gentleness is also discipline.","I trust the slow unfolding.","My calm is a quiet kind of power.","Today I give myself grace.","Even small joys count fully.","I honor my own rhythm today.","Soft focus still sees clearly.","I am becoming, not behind.","Today, I breathe before I begin.","My peace is not up for negotiation.","I carry today lightly.","Growth doesn't always look loud.","I choose presence over perfection.","Today is simply mine to live.","I let today be enough.","A quiet day is still a full one.","I nurture what matters, gently.","Today, I listen to myself first.","Ease is allowed.","I move with the day, not against it.","My softness is not weakness.","Today I choose steady over rushed.","I am held by my own routine.","Let today be simply okay.","I return to calm, again and again."];
const MOTIFS=["🍃","🌸","🌊","✨","🍂","☁️","🌙","🌼","🍁","💧","🌟","🪔"];
const FLOWERS=["🌸","🌺","🌼","🌻","🌹","🌿","🍁","🪷"];
const CHARMS=["☀️","🌙","🍃","🌸","⭐","💧","🎀","🍵","🩷","🕊️"];

let today=new Date(2027,0,1);
let cur={y:2027,m:0,d:1};
let view="month";

function pad(n){return n<10?"0"+n:n;}
function key(y,m,d){return y+"-"+pad(m+1)+"-"+pad(d);}
function ls(k){try{return JSON.parse(localStorage.getItem(k));}catch(e){return null;}}
function save(k,v){try{localStorage.setItem(k,JSON.stringify(v));}catch(e){}}
function dayOfWeek(y,m,d){return new Date(y,m,d).getDay();}
function daysInMonth(y,m){return new Date(y,m+1,0).getDate();}
function dayOfYear(y,m,d){return Math.round((new Date(y,m,d)-new Date(y,0,0))/864e5);}

function getBirthdays(){return ls("birthdays_2027")||[];}
function saveBirthdays(list){save("birthdays_2027",list);}

function getDayEvents(y,m,d){
  const k=key(y,m,d);
  const items=[];
  const festList=TELUGU_CAL_2027[k]||[];
  festList.forEach(([ic,label])=>items.push({type:"fest",icon:ic,label}));
  const mmdd=pad(m+1)+"-"+pad(d);
  getBirthdays().filter(b=>b.mmdd===mmdd).forEach(b=>{
    items.push({type:"bday",icon:"🎂",label:`${b.name} — Birthday / పుట్టినరోజు`});
  });
  return items;
}

function getUpcomingPreviews(y,m,d,daysAhead=2){
  const previews=[];
  for(let offset=1;offset<=daysAhead;offset++){
    const dt=new Date(y,m,d+offset);
    if(dt.getFullYear()!==YEAR)continue;
    const evs=getDayEvents(dt.getFullYear(),dt.getMonth(),dt.getDate());
    evs.forEach(ev=>previews.push({offset,dateKey:key(dt.getFullYear(),dt.getMonth(),dt.getDate()),...ev}));
  }
  return previews;
}

function showEventPopup(y,m,d,forceShow=false){
  const todayEvs=getDayEvents(y,m,d);
  const upcoming=getUpcomingPreviews(y,m,d,2);
  if(!todayEvs.length && !upcoming.length){
    if(forceShow){
      document.getElementById('modalTitle').textContent=`${MONTHS[m]} ${d}, ${y}`;
      document.getElementById('modalBody').innerHTML="No Telugu calendar entries, birthdays, or upcoming previews in the next 2 days.";
      document.getElementById('eventModal').classList.add('open');
    }
    return;
  }
  let html="";
  if(todayEvs.length){
    html+=`<strong>Today (${MONTHS[m]} ${d}):</strong><ul class="event-list">`;
    todayEvs.forEach(e=>html+=`<li>${e.icon} ${e.label}</li>`);
    html+="</ul>";
  }
  if(upcoming.length){
    html+=`<div style="margin-top:10px;"><strong>Upcoming Preview (Next 1–2 Days):</strong><ul class="event-list">`;
    upcoming.forEach(e=>html+=`<li>${e.icon} <b>${e.dateKey}</b>: ${e.label}</li>`);
    html+="</ul></div>";
  }
  document.getElementById('modalTitle').textContent=`✨ Highlights & Previews`;
  document.getElementById('modalBody').innerHTML=html;
  document.getElementById('eventModal').classList.add('open');
}
function closeEventModal(){document.getElementById('eventModal').classList.remove('open');}

function openBirthdayModal(){renderBirthdayList();document.getElementById('bdayModal').classList.add('open');}
function closeBirthdayModal(){
  document.getElementById('bdayModal').classList.remove('open');
  if(view==="month")renderMonth(); else if(view==="day")renderDay();
}
function addBirthday(){
  const nameEl=document.getElementById('bdayName');
  const dateEl=document.getElementById('bdayDate');
  const name=nameEl.value.trim();
  const val=dateEl.value;
  if(!name||!val)return;
  const parts=val.split("-");
  const mmdd=`${parts[1]}-${parts[2]}`;
  const list=getBirthdays();
  list.push({id:Date.now(),name,mmdd});
  saveBirthdays(list);
  nameEl.value="";
  renderBirthdayList();
}
function deleteBirthday(id){
  saveBirthdays(getBirthdays().filter(b=>b.id!==id));
  renderBirthdayList();
}
function renderBirthdayList(){
  const list=getBirthdays().sort((a,b)=>a.mmdd.localeCompare(b.mmdd));
  const el=document.getElementById('bdayList');
  if(!list.length){el.innerHTML='<div style="opacity:.7;font-size:.85em;padding:8px 0;">No birthdays added yet.</div>';return;}
  el.innerHTML=list.map(b=>`<div class="bday-item"><span>🎂 <b>${b.name}</b> (${b.mmdd})</span><button class="delpage" onclick="deleteBirthday(${b.id})">✕</button></div>`).join("");
}

function applyTheme(m){
  const t=THEMES[m];
  document.documentElement.style.setProperty('--bg',t.bg);
  document.documentElement.style.setProperty('--accent',t.a);
  document.documentElement.style.setProperty('--accent2',t.a2);
  document.documentElement.style.setProperty('--card',t.c);
  document.documentElement.style.setProperty('--text',t.t);
  document.body.style.background=`linear-gradient(160deg,${t.bg},${t.a2} 180%)`;
}

function renderMonth(){
  applyTheme(cur.m);
  setBG(dayOfYear(cur.y,cur.m,1));
  const dim=daysInMonth(cur.y,cur.m);
  const first=dayOfWeek(cur.y,cur.m,1);
  const wds=["S","M","T","W","T","F","S"];
  let cells=wds.map(w=>`<div class="wd">${w}</div>`).join("");
  for(let i=0;i<first;i++) cells+=`<div></div>`;
  for(let d=1;d<=dim;d++){
    const evs=getDayEvents(cur.y,cur.m,d);
    const dw=dayOfWeek(cur.y,cur.m,d);
    const we=(dw===0||dw===6)?" weekend":"";
    const fest=evs.some(e=>e.type==="fest")?" fest":"";
    const bday=evs.some(e=>e.type==="bday")?" bday":"";
    const isToday=(cur.y===2027&&cur.m===today.getMonth()&&d===today.getDate())?" today":"";
    cells+=`<div class="day${we}${fest}${bday}${isToday}" onclick="openDay(${d})">${d}</div>`;
  }
  const monthEntries=[];
  for(let d=1;d<=dim;d++){
    const evs=getDayEvents(cur.y,cur.m,d);
    if(evs.length)monthEntries.push({d,evs});
  }
  const listHtml=monthEntries.length
    ? monthEntries.map(x=>`<div style="padding:5px 0;border-bottom:1px dashed var(--accent2);font-size:.84em;cursor:pointer;" onclick="openDay(${x.d})"><b>${x.d} ${MONTHS[cur.m].slice(0,3)}</b> — ${x.evs.map(e=>`${e.icon} ${e.label}`).join(" · ")}</div>`).join("")
    : `<div style="opacity:.7;font-size:.85em;">No entries this month.</div>`;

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
    <div class="toolbar">
      <button class="pillbtn primary" onclick="openBirthdayModal()">🎂 Birthdays</button>
      <button class="pillbtn" onclick="exportBackup()">⬇ Export JSON</button>
      <label class="pillbtn" style="cursor:pointer;">⬆ Import JSON<input type="file" accept="application/json" style="display:none" onchange="importBackup(event)"></label>
    </div>
    <div class="card"><div class="month-grid">${cells}</div></div>
    <div class="card"><h2>Telugu Calendar & Birthdays</h2>${listHtml}</div>
  </div>`;
  setActiveNav('month'); spawnAmbient();
}

function shiftMonth(n){cur.m=(cur.m+n+12)%12;renderMonth();}
function openDay(d){cur.d=d;view="day";renderDay();showEventPopup(cur.y,cur.m,cur.d,false);}
function shiftDay(n){
  const dt=new Date(cur.y,cur.m,cur.d+n);
  cur.y=dt.getFullYear(); cur.m=dt.getMonth(); cur.d=dt.getDate();
  renderDay(); showEventPopup(cur.y,cur.m,cur.d,false);
}

function renderDay(){
  applyTheme(cur.m);
  const k=key(cur.y,cur.m,cur.d);
  const dw=dayOfWeek(cur.y,cur.m,cur.d);
  const wdNames=["S","M","T","W","T","F","S"];
  const wdrow=wdNames.map((w,i)=>`<span class="${i===dw?'cur':''}">${w}</span>`).join("");
  const data=ls("day:"+k)||{};
  const hours=["6-7 AM","7-8 AM","8-9 AM","9-10 AM","10-11 AM","11-12 PM","12-1 PM","1-2 PM","2-3 PM","3-4 PM","4-5 PM","5-6 PM","6-7 PM","7-8 PM","8-9 PM"];
  const rows=hours.map((h,i)=>`<tr><td class="t">${h}</td><td class="e" contenteditable oninput="saveDay()" id="h${i}">${data.sched&&data.sched[i]?data.sched[i]:""}</td></tr>`).join("");
  const evs=getDayEvents(cur.y,cur.m,cur.d);
  const tags=evs.map(e=>`<span class="${e.type==='bday'?'bday-tag':'festival-tag'}">${e.icon} ${e.label}</span>`).join("");
  const quoteHTML=dayQuoteHTML(dayOfYear(cur.y,cur.m,cur.d),evs[0]?[evs[0].label,evs[0].icon]:null,(dw===0||dw===6));
  const sig=setBG(dayOfYear(cur.y,cur.m,cur.d));

  document.getElementById('app').innerHTML=`
  <header class="top">
    <div class="dayhead">
      <h1>Daily Planner</h1>
      <div>${tags||""}</div>
    </div>
    <div style="display:flex;justify-content:space-between;align-items:center;gap:8px;margin-top:4px;">
      <div>${MONTHS[cur.m]} ${cur.d}, ${cur.y}</div>
      <div style="display:flex;gap:6px;">
        <button class="pillbtn" onclick="showEventPopup(cur.y,cur.m,cur.d,true)">✨ Pop-up</button>
        <button class="pillbtn" onclick="openBirthdayModal()">🎂 Birthdays</button>
      </div>
    </div>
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
    <div class="navrow"><button onclick="shiftDay(-1)">◀ Prev</button><button onclick="shiftDay(1)">Next ▶</button></div>
  </div>`;
  setActiveNav('day'); spawnAmbient(k,dw,sig.motif);
}

function curData(){const k=key(cur.y,cur.m,cur.d);return ls("day:"+k)||{sched:[],pri:[],appt:[],goal:"",notes:"",screentime:""};}
function saveDay(){
  const k=key(cur.y,cur.m,cur.d); const d=curData();
  d.sched=[]; for(let i=0;i<15;i++){const e=document.getElementById('h'+i); d.sched[i]=e?e.innerText:"";}
  d.goal=document.getElementById('goal').value;
  d.notes=document.getElementById('notes').value;
  const st=document.getElementById('screentime'); d.screentime=st?st.value:"";
  save("day:"+k,d);
}
function togglePri(i,el){const d=curData(); d.pri=d.pri||[]; d.pri[i]=d.pri[i]||{}; d.pri[i].c=el.checked; save("day:"+key(cur.y,cur.m,cur.d),d);}
function savePriText(i,el){const d=curData(); d.pri=d.pri||[]; d.pri[i]=d.pri[i]||{}; d.pri[i].t=el.innerText; save("day:"+key(cur.y,cur.m,cur.d),d);}
function toggleAppt(i,el){const d=curData(); d.appt=d.appt||[]; d.appt[i]=d.appt[i]||{}; d.appt[i].c=el.checked; save("day:"+key(cur.y,cur.m,cur.d),d);}
function saveApptText(i,el){const d=curData(); d.appt=d.appt||[]; d.appt[i]=d.appt[i]||{}; d.appt[i].t=el.innerText; save("day:"+key(cur.y,cur.m,cur.d),d);}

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

function renderHabit(){
  applyTheme(cur.m);
  const mk="habit:"+cur.y+"-"+pad(cur.m+1);
  const data=ls(mk)||{names:[],checks:{}};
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
  const motif=MOTIFS[cur.m%MOTIFS.length];
  const flower=FLOWERS[cur.m%FLOWERS.length];
  const nk="freenotes:"+cur.y+"-"+pad(cur.m+1);
  const val=ls(nk)||"";
  document.getElementById('app').innerHTML=`
  <header class="top"><h1>Notes & Ideas</h1><div>${flower} ${MONTHS[cur.m]} ${cur.y} ${motif}</div></header>
  <div class="view">
    <div class="notes-frame">
      <div class="washi-bar"><span>${flower} ${MONTHS[cur.m]} Theme Notes</span><span>${motif} ✨</span></div>
      <div class="notes-corners" data-motif="${flower} ${motif}">
        <textarea rows="18" class="lined" oninput="save('${nk}',this.value)" placeholder="Write your monthly ideas, reflections, or Telugu notes...">${val}</textarea>
      </div>
    </div>
  </div>`;
  setActiveNav('notes'); spawnAmbient(null,null,motif);
}

function getPages(){return ls("custompages")||[];}
function savePages(p){save("custompages",p);}
function addPage(){
  const inp=document.getElementById('newpagetitle');
  const colEl=document.getElementById('newpagecolor');
  const title=inp.value.trim();
  if(!title)return;
  const p=getPages();
  const autoColor=PAGE_PALETTE[p.length%PAGE_PALETTE.length];
  const color=(colEl&&colEl.value)?colEl.value:autoColor;
  p.push({id:Date.now(),title,color,content:""});
  savePages(p);
  renderPages();
}
function editPageTitle(id,el){const p=getPages(); const pg=p.find(x=>x.id===id); if(pg){pg.title=el.innerText; savePages(p);}}
function editPageColor(id,color){const p=getPages(); const pg=p.find(x=>x.id===id); if(pg){pg.color=color; savePages(p); renderPages();}}
function editPageContent(id,el){const p=getPages(); const pg=p.find(x=>x.id===id); if(pg){pg.content=el.value; savePages(p);}}
function deletePage(id){savePages(getPages().filter(x=>x.id!==id)); renderPages();}
function renderPages(){
  applyTheme(cur.m);
  const pages=getPages();
  const nextAuto=PAGE_PALETTE[pages.length%PAGE_PALETTE.length];
  const html=pages.map(pg=>`
    <div class="card pagecard" style="background:${pg.color||PAGE_PALETTE[0]};color:#3d312b;">
      <div class="pagecard-head">
        <h3 contenteditable oninput="editPageTitle(${pg.id},this)" style="margin:0;">${pg.title}</h3>
        <div class="pagecard-controls">
          <input type="color" value="${pg.color||PAGE_PALETTE[0]}" title="Page colour" onchange="editPageColor(${pg.id},this.value)">
          <button class="delpage" onclick="deletePage(${pg.id})">✕</button>
        </div>
      </div>
      <textarea rows="8" class="lined" oninput="editPageContent(${pg.id},this)">${pg.content||""}</textarea>
    </div>`).join("");
  document.getElementById('app').innerHTML=`
  <header class="top"><h1>Your Pages</h1><div>Each page gets its own pastel shade — customise anytime</div></header>
  <div class="view">
    <div class="addpagebar">
      <input id="newpagetitle" type="text" placeholder="New page title">
      <input id="newpagecolor" type="color" value="${nextAuto}" title="Pick page colour">
      <button onclick="addPage()">+ Add</button>
    </div>
    ${html||'<div class="card">No pages yet — add one above.</div>'}
  </div>`;
  setActiveNav('pages'); spawnAmbient();
}

function exportBackup(){
  const dump={};
  for(let i=0;i<localStorage.length;i++){
    const k=localStorage.key(i);
    dump[k]=ls(k);
  }
  const blob=new Blob([JSON.stringify(dump,null,2)],{type:"application/json"});
  const url=URL.createObjectURL(blob);
  const a=document.createElement('a');
  a.href=url; a.download="2027-telugu-planner-backup.json"; a.click();
  URL.revokeObjectURL(url);
}
function importBackup(e){
  const file=e.target.files[0]; if(!file)return;
  const reader=new FileReader();
  reader.onload=()=>{
    try{
      const dump=JSON.parse(reader.result);
      Object.entries(dump).forEach(([k,v])=>save(k,v));
      if(view==="month")renderMonth(); else if(view==="day")renderDay(); else if(view==="pages")renderPages();
    }catch(err){}
  };
  reader.readAsText(file);
}

function setActiveNav(v){
  document.querySelectorAll('#nav button').forEach(b=>b.classList.toggle('active',b.dataset.v===v));
}
document.getElementById('nav').addEventListener('click',e=>{
  const b=e.target.closest('button'); if(!b)return;
  view=b.dataset.v;
  if(view==="month")renderMonth();
  else if(view==="day"){renderDay(); showEventPopup(cur.y,cur.m,cur.d,false);}
  else if(view==="habit")renderHabit();
  else if(view==="notes")renderNotes();
  else renderPages();
});

let touchX=0;
document.addEventListener('touchstart',e=>touchX=e.touches[0].clientX);
document.addEventListener('touchend',e=>{
  const dx=e.changedTouches[0].clientX-touchX;
  if(Math.abs(dx)>60){
    if(view==="day")shiftDay(dx<0?1:-1);
    else if(view==="month")shiftMonth(dx<0?1:-1);
  }
});

function spawnAmbient(k,dw,motif){
  document.querySelectorAll('.petal').forEach(p=>p.remove());
  const evs=k?getDayEvents(cur.y,cur.m,cur.d):[];
  const isWeekend=dw===0||dw===6;
  let emoji=motif||"🍃", count=5;
  if(evs.length){emoji=evs[0].icon; count=12;}
  else if(isWeekend){emoji="🌸"; count=7;}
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
const manifest={name:"2027 Planner",short_name:"Planner",start_url:location.href,display:"standalone",background_color:"#faf3ea",theme_color:"#e3a79a"};
document.getElementById('manifestlink').setAttribute('href','data:application/manifest+json,'+encodeURIComponent(JSON.stringify(manifest)));
setTimeout(()=>{const s=document.getElementById('splash'); if(s){s.classList.add('hide'); setTimeout(()=>s.remove(),700);}},900);
</script>
</body>
</html>
