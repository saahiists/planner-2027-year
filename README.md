<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>2027 Planner</title>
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

// English-only 2027 calendar entries (festivals, vratams, tithis, sankramanas, jayantis)
const CALENDAR_2027 = {
  "2027-01-01": [["🎉", "New Year's Day"]],
  "2027-01-03": [["🪷", "Saphala Ekadashi"]],
  "2027-01-05": [["🔱", "Masa Shivaratri, Pradosha Vratam, Shab-e-Meraj"]],
  "2027-01-06": [["✨", "Epiphany"]],
  "2027-01-07": [["🌑", "Amavasya"]],
  "2027-01-09": [["🌙", "Moonrise (Chandrodayam)"]],
  "2027-01-11": [["🙏", "Chaturthi Vratam, Somavara Vratam"]],
  "2027-01-12": [["🇮🇳", "Swami Vivekananda Jayanti, National Youth Day"]],
  "2027-01-14": [["🌾", "Bhogi, Skanda Shashthi"]],
  "2027-01-15": [["🪁", "Makar Sankranti"]],
  "2027-01-16": [["🐄", "Kanuma"]],
  "2027-01-18": [["🪷", "Pausha Putrada Ekadashi"]],
  "2027-01-20": [["🔱", "Pradosha Vratam"]],
  "2027-01-22": [["🌕", "Pournami, Sri Satyanarayana Puja, Pournami Vratam"]],
  "2027-01-23": [["🇮🇳", "Shab-e-Barat, Netaji Jayanti"]],
  "2027-01-25": [["🐘", "Sankatahara Chaturthi"]],
  "2027-01-26": [["🇮🇳", "Republic Day"]],
  "2027-01-28": [["📜", "Lala Lajpat Rai Jayanti"]],
  "2027-01-30": [["🕯️", "Mahatma Gandhi Punyatithi"]],

  "2027-02-02": [["🪷", "Shattila Ekadashi"]],
  "2027-02-03": [["🔱", "Pradosha Vratam"]],
  "2027-02-04": [["🔱", "Masa Shivaratri"]],
  "2027-02-06": [["🌑", "Mauni Amavasya, Amavasya"]],
  "2027-02-07": [["🌙", "Moonrise, Magha Gupta Navaratri"]],
  "2027-02-08": [["🌙", "Somavara Vratam, Ramadan Begins"]],
  "2027-02-10": [["🌼", "Chaturthi Vratam, Ganesh Jayanti, Saraswati Puja, Vasant Panchami"]],
  "2027-02-12": [["🙏", "Skanda Shashthi"]],
  "2027-02-13": [["☀️", "Ratha Saptami, Kumbha Sankramanam"]],
  "2027-02-14": [["💗", "Bhishmashtami, Valentine's Day"]],
  "2027-02-17": [["🪷", "Jaya Ekadashi"]],
  "2027-02-18": [["🔱", "Pradosha Vratam"]],
  "2027-02-20": [["🌕", "Magha Pournami, Sri Satyanarayana Puja, Pournami Vratam"]],
  "2027-02-24": [["🐘", "Sankatahara Chaturthi"]],
  "2027-02-25": [["✨", "Meher Baba Jayanti"]],
  "2027-02-28": [["🔬", "National Science Day"]],

  "2027-03-02": [["📜", "Swami Dayananda Saraswati Jayanti"]],
  "2027-03-05": [["🔱", "Jumat-ul-Wida, Pradosha Vratam"]],
  "2027-03-06": [["🔱", "Masa Shivaratri, Maha Shivaratri, Shab-e-Qadr"]],
  "2027-03-08": [["🌑", "Amavasya, Somavara Vratam"]],
  "2027-03-09": [["🌙", "Moonrise (Chandrodayam)"]],
  "2027-03-10": [["🌙", "Eid-ul-Fitr"]],
  "2027-03-12": [["🙏", "Chaturthi Vratam"]],
  "2027-03-14": [["🙏", "Skanda Shashthi"]],
  "2027-03-15": [["☀️", "Meena Sankramanam"]],
  "2027-03-16": [["📜", "Potti Sriramulu Jayanti"]],
  "2027-03-20": [["🔱", "Pradosha Vratam"]],
  "2027-03-21": [["🔥", "Palm Sunday, Holika Dahan"]],
  "2027-03-22": [["🎨", "Pournami, Holi, Sri Satyanarayana Puja, Pournami Vratam"]],
  "2027-03-25": [["🐘", "Sankatahara Chaturthi"]],
  "2027-03-26": [["✝️", "Good Friday"]],
  "2027-03-28": [["🐣", "Easter"]],

  "2027-04-01": [["😄", "April Fools' Day"]],
  "2027-04-02": [["🪷", "Papamochani Ekadashi"]],
  "2027-04-04": [["🔱", "Pradosha Vratam"]],
  "2027-04-05": [["🔱", "Masa Shivaratri, Babu Jagjivan Ram Jayanti"]],
  "2027-04-06": [["🌑", "Amavasya"]],
  "2027-04-07": [["🌿", "Ugadi, Chaitra Navaratri Begins, World Health Day"]],
  "2027-04-08": [["🌙", "Moonrise (Chandrodayam)"]],
  "2027-04-09": [["🐟", "Matsya Jayanti"]],
  "2027-04-10": [["🙏", "Chaturthi Vratam"]],
  "2027-04-11": [["📜", "Jyotirao Phule Jayanti"]],
  "2027-04-12": [["🙏", "Somavara Vratam, Skanda Shashthi"]],
  "2027-04-14": [["☀️", "Mesha Sankramanam, Ambedkar Jayanti"]],
  "2027-04-15": [["🏹", "Sri Rama Navami"]],
  "2027-04-17": [["🪷", "Kamada Ekadashi"]],
  "2027-04-18": [["🔱", "Pradosha Vratam"]],
  "2027-04-20": [["🌕", "Pournami, Chaitra Pournami, Hanuman Jayanti, Sri Satyanarayana Puja"]],
  "2027-04-22": [["ℹ️", "Blank entry in source calendar"]],
  "2027-04-24": [["🐘", "Sankatahara Chaturthi"]],

  "2027-05-01": [["🛠️", "May Day"]],
  "2027-05-02": [["🪷", "Varuthini Ekadashi"]],
  "2027-05-04": [["🔱", "Masa Shivaratri, Pradosha Vratam"]],
  "2027-05-06": [["🌑", "Amavasya"]],
  "2027-05-07": [["🌙", "Moonrise (Chandrodayam)"]],
  "2027-05-08": [["📜", "Parashurama Jayanti"]],
  "2027-05-09": [["✨", "Chaturthi Vratam, Akshaya Tritiya, Mother's Day"]],
  "2027-05-10": [["🙏", "Somavara Vratam, Skanda Shashthi"]],
  "2027-05-13": [["🌸", "Sri Sri Ravi Shankar Jayanti"]],
  "2027-05-15": [["☀️", "Vrishabha Sankranti"]],
  "2027-05-16": [["🪷", "Mohini Ekadashi"]],
  "2027-05-17": [["🌙", "Pradosha Vratam, Soma Pradosha Vratam, Bakrid"]],
  "2027-05-18": [["🦁", "Narasimha Jayanti"]],
  "2027-05-20": [["🌕", "Pournami, Sri Kurma Jayanti, Buddha Pournami, Sri Satyanarayana Puja"]],
  "2027-05-24": [["🐘", "Sankatahara Chaturthi"]],

  "2027-06-01": [["🪷", "Apara Ekadashi"]],
  "2027-06-02": [["🎉", "Telangana Formation Day, Pradosha Vratam"]],
  "2027-06-03": [["🔱", "Masa Shivaratri"]],
  "2027-06-04": [["🌑", "Amavasya"]],
  "2027-06-05": [["🌱", "Moonrise, World Environment Day"]],
  "2027-06-06": [["🌙", "Islamic New Year"]],
  "2027-06-07": [["🙏", "Somavara Vratam"]],
  "2027-06-08": [["🙏", "Chaturthi Vratam"]],
  "2027-06-09": [["🙏", "Shitala Shashthi, Skanda Shashthi"]],
  "2027-06-14": [["🪷", "Nirjala Ekadashi"]],
  "2027-06-15": [["☀️", "Mithuna Sankramanam, Ashura"]],
  "2027-06-16": [["🔱", "Pradosha Vratam"]],
  "2027-06-18": [["🌕", "Pournami, Vat Savitri Pournami, Satyanarayana Vratam"]],
  "2027-06-20": [["💙", "Father's Day"]],
  "2027-06-22": [["🐘", "Angaraki Sankashti Chaturthi, Sankatahara Chaturthi"]],

  "2027-07-01": [["🔱", "Pradosha Vratam"]],
  "2027-07-02": [["🔱", "Masa Shivaratri"]],
  "2027-07-03": [["✝️", "St. Thomas Day"]],
  "2027-07-04": [["🌑", "Amavasya, Ashadha Gupta Navaratri, Alluri Sitarama Raju Jayanti"]],
  "2027-07-05": [["🛕", "Moonrise, Somavara Vratam, Puri Jagannath Rath Yatra"]],
  "2027-07-07": [["🙏", "Chaturthi Vratam"]],
  "2027-07-08": [["🙏", "Kumara Shashthi"]],
  "2027-07-09": [["🙏", "Skanda Shashthi"]],
  "2027-07-11": [["🌍", "World Population Day"]],
  "2027-07-14": [["🪷", "Shayana Ekadashi"]],
  "2027-07-15": [["🔱", "Pradosha Vratam"]],
  "2027-07-17": [["☀️", "Karkataka Sankramanam"]],
  "2027-07-18": [["🌕", "Vyasa Puja, Guru Pournami, Pournami, Sri Satyanarayana Puja"]],
  "2027-07-22": [["🐘", "Sankatahara Chaturthi"]],
  "2027-07-29": [["🪷", "Kamika Ekadashi"]],

  "2027-08-01": [["🤝", "Friendship Day"]],
  "2027-08-02": [["🌑", "Amavasya, Somavara Vratam"]],
  "2027-08-03": [["🌙", "Moonrise (Chandrodayam)"]],
  "2027-08-05": [["🙏", "Chaturthi Vratam"]],
  "2027-08-06": [["🐍", "Naga Panchami"]],
  "2027-08-07": [["🙏", "Skanda Shashthi"]],
  "2027-08-12": [["🪷", "Shravana Putrada Ekadashi"]],
  "2027-08-13": [["🪔", "Varalakshmi Vratam"]],
  "2027-08-14": [["🔱", "Pradosha Vratam"]],
  "2027-08-15": [["🇮🇳", "Indian Independence Day, Milad-un-Nabi"]],
  "2027-08-16": [["🌕", "Sri Satyanarayana Puja, Pournami Vratam"]],
  "2027-08-17": [["🧵", "Pournami, Simha Sankramanam, Raksha Bandhan"]],
  "2027-08-19": [["📷", "World Photography Day"]],
  "2027-08-20": [["🐘", "Sankatahara Chaturthi"]],
  "2027-08-22": [["🙏", "Raksha Panchami"]],
  "2027-08-25": [["🦚", "Sri Krishna Janmashtami"]],
  "2027-08-29": [["🔱", "Pradosha Vratam"]],
  "2027-08-30": [["🔱", "Masa Shivaratri"]],
  "2027-08-31": [["🌾", "Polala Amavasya, Amavasya"]],

  "2027-09-01": [["🌙", "Moonrise (Chandrodayam)"]],
  "2027-09-03": [["🐗", "Varaha Jayanti"]],
  "2027-09-04": [["🐘", "Chaturthi Vratam, Vinayaka Chavithi, Rishi Panchami"]],
  "2027-09-05": [["📚", "Teachers' Day"]],
  "2027-09-06": [["🙏", "Skanda Shashthi, Somavara Vratam"]],
  "2027-09-07": [["🪔", "Mahalakshmi Vratam"]],
  "2027-09-08": [["🌸", "Radhashtami"]],
  "2027-09-11": [["🪷", "Parsva Ekadashi"]],
  "2027-09-13": [["🔱", "Pradosha Vratam, Soma Pradosha Vratam"]],
  "2027-09-14": [["🌊", "Ananta Padmanabha Vratam, Ganesh Visarjan"]],
  "2027-09-15": [["🌕", "Pournami, Sri Satyanarayana Puja, Pournami Vratam"]],
  "2027-09-16": [["🕯️", "Mahalaya Paksha Begins"]],
  "2027-09-17": [["⚙️", "Vishwakarma Jayanti, Kanya Sankranti"]],
  "2027-09-19": [["🐘", "Sankatahara Chaturthi"]],
  "2027-09-20": [["🕯️", "Mahabharani"]],
  "2027-09-23": [["🪔", "Mahalakshmi Vratam Concludes, Madhya Ashtami"]],
  "2027-09-26": [["🪷", "Indira Ekadashi"]],
  "2027-09-27": [["🔱", "Pradosha Vratam, World Tourism Day, Soma Pradosha Vratam"]],
  "2027-09-28": [["🔱", "Masa Shivaratri"]],
  "2027-09-29": [["🌑", "Mahalaya Amavasya"]],
  "2027-09-30": [["🌼", "Devi Sharad Navaratri Begins, Bathukamma Begins"]],

  "2027-10-01": [["🌙", "Moonrise (Chandrodayam)"]],
  "2027-10-02": [["🇮🇳", "Gandhi Jayanti, Lal Bahadur Shastri Jayanti"]],
  "2027-10-03": [["🙏", "Chaturthi Vratam"]],
  "2027-10-04": [["🙏", "Lalitha Panchami, Somavara Vratam, World Animal Day"]],
  "2027-10-05": [["🙏", "Skanda Shashthi"]],
  "2027-10-06": [["🌺", "Durga Puja, Saraswati Puja Begins"]],
  "2027-10-07": [["📚", "Saraswati Puja, Durgashtami"]],
  "2027-10-08": [["🌺", "Mahanavami"]],
  "2027-10-09": [["🏹", "Vijayadashami"]],
  "2027-10-12": [["🔱", "Pradosha Vratam"]],
  "2027-10-15": [["🌕", "Valmiki Jayanti, Sri Satyanarayana Puja, Pournami"]],
  "2027-10-18": [["☀️", "Tula Sankramanam, Karwa Chauth, Sankatahara Chaturthi"]],
  "2027-10-25": [["🪷", "Rama Ekadashi"]],
  "2027-10-26": [["🪷", "Vaishnava Rama Ekadashi"]],
  "2027-10-27": [["🪔", "Dhanteras, Masa Shivaratri, Pradosha Vratam"]],
  "2027-10-29": [["🪔", "Diwali"]],

  "2027-11-01": [["🙏", "Somavara Vratam"]],
  "2027-11-02": [["🙏", "Chaturthi Vratam"]],
  "2027-11-04": [["☀️", "Skanda Shashthi, Surya Shashthi"]],
  "2027-11-06": [["🐄", "Gopashtami"]],
  "2027-11-10": [["🪷", "Prabodhini Ekadashi, Kartika Shuddha Ekadashi"]],
  "2027-11-12": [["🔱", "Vishweshwara Vratam"]],
  "2027-11-13": [["🌕", "Sri Satyanarayana Puja, Pournami Vratam"]],
  "2027-11-14": [["🌕", "Children's Day, Guru Nanak Jayanti, Kartika Pournami, Jawaharlal Nehru Jayanti"]],
  "2027-11-16": [["🙏", "Saubhagya Sundari Vratam"]],
  "2027-11-17": [["☀️", "Sankatahara Chaturthi, Vrishchika Sankramanam"]],
  "2027-11-23": [["🌸", "Sri Sathya Sai Baba Jayanti"]],
  "2027-11-24": [["🪷", "Utpanna Ekadashi"]],
  "2027-11-25": [["🔱", "Pradosha Vratam"]],
  "2027-11-26": [["🔱", "Masa Shivaratri"]],
  "2027-11-27": [["🌑", "Amavasya"]],
  "2027-11-29": [["🌙", "Moonrise, Somavara Vratam"]],

  "2027-12-01": [["🎗️", "World AIDS Day"]],
  "2027-12-02": [["🙏", "Chaturthi Vratam"]],
  "2027-12-04": [["🙏", "Skanda Shashthi"]],
  "2027-12-09": [["📖", "Gita Jayanti, Mokshada Ekadashi"]],
  "2027-12-11": [["🔱", "Pradosha Vratam"]],
  "2027-12-13": [["🌕", "Sri Satyanarayana Puja, Pournami Vratam, Pournami"]],
  "2027-12-16": [["☀️", "Dhanu Sankramanam, Sankatahara Chaturthi"]],
  "2027-12-23": [["🪷", "Saphala Ekadashi"]],
  "2027-12-24": [["🎄", "Christmas Eve"]],
  "2027-12-25": [["🎄", "Masa Shivaratri, Pradosha Vratam, Christmas"]],
  "2027-12-27": [["🌑", "Amavasya, Somavara Vratam"]],
  "2027-12-29": [["🌙", "Moonrise (Chandrodayam)"]]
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
  const festList=CALENDAR_2027[k]||[];
  festList.forEach(([ic,label])=>items.push({type:"fest",icon:ic,label}));
  const mmdd=pad(m+1)+"-"+pad(d);
  getBirthdays().filter(b=>b.mmdd===mmdd).forEach(b=>{
    items.push({type:"bday",icon:"🎂",label:`${b.name} — Birthday`});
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
      document.getElementById('modalBody').innerHTML="No calendar events, birthdays, or upcoming previews in the next 2 days.";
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
    </div>
    <div class="card"><div class="month-grid">${cells}</div></div>
    <div class="card"><h2>Festivals, Observances & Birthdays</h2>${listHtml}</div>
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
        <textarea rows="18" class="lined" oninput="save('${nk}',this.value)" placeholder="Write your monthly ideas, reflections, or notes...">${val}</textarea>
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
