<img width="1254" height="1254" alt="file_00000000f3bc8211bc86e3c5badb97ec" src="https://github.com/user-attachments/assets/2395f247-40c6-4fb5-ab81-de6a1f60b84c" />
[Uploading LMVR_Version_2_Add_Match_Ranking.zip…]()
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>LMVR — Ladakh Men's Volleyball Ranking v2</title>
<style>
:root{--blue:#087cff;--gold:#f7c62b;--ink:#08111f;--muted:#667085;--bg:#f3f6fa;--green:#14804a;--red:#c62828}
*{box-sizing:border-box}body{margin:0;font-family:Arial,Helvetica,sans-serif;background:var(--bg);color:var(--ink)}
header{background:linear-gradient(135deg,#050b16,#102a4d);color:white;padding:15px 5%;display:flex;align-items:center;gap:14px}
header img{width:60px;height:60px;object-fit:contain}.brand{font-weight:900;font-size:21px}.sub{color:#b9c7d8;margin-top:3px}
main{width:min(1180px,94%);margin:24px auto}.hero{background:linear-gradient(135deg,#fff,#eaf4ff);border-radius:20px;padding:25px;display:flex;align-items:center;justify-content:space-between;gap:20px;margin-bottom:18px}
.hero h1{margin:0 0 7px;font-size:clamp(28px,5vw,46px)}.hero p{margin:0;color:var(--muted)}.hero img{width:135px;max-width:28vw}
.actions{display:flex;gap:10px;flex-wrap:wrap;margin-bottom:16px}
button{border:0;border-radius:11px;padding:12px 16px;font-weight:800;cursor:pointer}
.primary{background:var(--blue);color:white}.secondary{background:white;color:var(--ink);border:1px solid #d9e0e8}
input,select{width:100%;padding:12px;border:1px solid #d9e0e8;border-radius:10px;font-size:15px;background:white}
.grid{display:grid;grid-template-columns:1fr 1.6fr;gap:18px}.card{background:white;border-radius:17px;overflow:hidden;box-shadow:0 6px 25px #13223812}.card h2{font-size:20px;margin:0;padding:19px;border-bottom:1px solid #edf0f3}
.form{padding:18px}.field{margin-bottom:13px}.field label{display:block;font-size:13px;font-weight:800;margin-bottom:6px}.two{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.notice{background:#fff8df;border:1px solid #f2dd8a;padding:12px;border-radius:10px;font-size:13px;color:#6d5600;margin-bottom:14px}
.tablewrap{overflow:auto}table{width:100%;border-collapse:collapse;min-width:820px}th{background:#eef3f8;text-align:left;padding:12px;font-size:11px;color:#526173}td{padding:13px 12px;border-top:1px solid #edf0f3}.rank{font-size:19px;font-weight:900}.team{font-weight:800}.points{font-weight:900}.formpill{font-weight:800}.win{color:var(--green)}.loss{color:var(--red)}
.match{padding:15px 18px;border-top:1px solid #edf0f3;display:flex;justify-content:space-between;gap:15px}.match strong{display:block}.score{font-size:20px;font-weight:900;white-space:nowrap}.small{font-size:12px;color:var(--muted)}
.empty{padding:20px;color:var(--muted)}
footer{text-align:center;color:#718096;padding:25px}
@media(max-width:850px){.grid{grid-template-columns:1fr}.hero img{width:95px}}
@media(max-width:600px){main{width:96%}.two{grid-template-columns:1fr}.match{flex-direction:column}.actions{flex-direction:column}}
</style>
</head>
<body>
<header>
<img src="lmvr-logo.png" alt="LMVR logo">
<div><div class="brand">LMVR</div><div class="sub">Ladakh Men's Volleyball Ranking</div></div>
</header>

<main>
<section class="hero">
<div><h1>Men's Ranking</h1><p>Add a match and the table recalculates instantly.</p></div>
<img src="lmvr-logo.png" alt="">
</section>

<div class="actions">
<button class="primary" onclick="document.getElementById('teamA').focus()">＋ Add Match</button>
<button class="secondary" onclick="clearMatches()">Reset Demo Matches</button>
<button class="secondary" onclick="exportData()">Export Data</button>
</div>

<div class="grid">
<section class="card">
<h2>Add Match</h2>
<div class="form">
<div class="notice">Scoring follows the standard volleyball competition model: 3–0/3–1 win = 3 points; 3–2 win = 2; 2–3 loss = 1; 0–3/1–3 loss = 0. </div>
<div class="field"><label>Team A</label><select id="teamA"></select></div>
<div class="field"><label>Team B</label><select id="teamB"></select></div>
<div class="field"><label>Match result</label>
<select id="result">
<option value="3-0">3 – 0</option><option value="3-1">3 – 1</option><option value="3-2">3 – 2</option>
<option value="2-3">2 – 3</option><option value="1-3">1 – 3</option><option value="0-3">0 – 3</option>
</select></div>
<div class="two">
<div class="field"><label>Team A points scored</label><input id="pointsA" type="number" min="0" placeholder="e.g. 75"></div>
<div class="field"><label>Team B points scored</label><input id="pointsB" type="number" min="0" placeholder="e.g. 68"></div>
</div>
<button class="primary" style="width:100%" onclick="addMatch()">Save Match & Recalculate</button>
</div>
</section>

<section class="card">
<h2>Current Ranking</h2>
<div class="form"><input id="search" placeholder="Search team..." oninput="render()"></div>
<div class="tablewrap"><table>
<thead><tr><th>Rank</th><th>Team</th><th>MP</th><th>W</th><th>L</th><th>Sets</th><th>Set Ratio</th><th>Point Ratio</th><th>Pts</th></tr></thead>
<tbody id="rows"></tbody>
</table></div>
</section>
</div>

<section class="card" style="margin-top:18px">
<h2>Match History</h2><div id="history"></div>
</section>
</main>
<footer>LMVR • Independent regional ranking. Not affiliated with FIVB.</footer>

<script>
const initialTeams=[
{name:"Ladakh Warriors"}, {name:"Leh Volleyball Club"}, {name:"Nubra Spikers"},
{name:"Kargil United"}, {name:"Drass Volleyball Club"}, {name:"Zanskar Spikers"}
];

let matches=JSON.parse(localStorage.getItem("lmvrMatches")||"[]");

function teamsList(){
 const names=new Set(initialTeams.map(x=>x.name));
 matches.forEach(m=>{names.add(m.a);names.add(m.b)});
 return [...names].map(name=>({name}));
}
function populate(){
 const a=document.getElementById("teamA"),b=document.getElementById("teamB");
 const opts=teamsList().map(t=>`<option>${escapeHtml(t.name)}</option>`).join("");
 a.innerHTML=opts;b.innerHTML=opts;
 if(b.options.length>1)b.selectedIndex=1;
}
function escapeHtml(s){return String(s).replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]))}
function calc(){
 const map={};
 teamsList().forEach(t=>map[t.name]={name:t.name,mp:0,w:0,l:0,sw:0,sl:0,pw:0,pl:0,pts:0});
 matches.forEach(m=>{
   const [sa,sb]=m.score.split("-").map(Number);
   const A=map[m.a],B=map[m.b]; if(!A||!B)return;
   A.mp++;B.mp++; A.sw+=sa;A.sl+=sb;B.sw+=sb;B.sl+=sa;
   A.pw+=Number(m.pa||0);A.pl+=Number(m.pb||0);
   B.pw+=Number(m.pb||0);B.pl+=Number(m.pa||0);
   if(sa>sb){A.w++;B.l++; A.pts += sa===3 && sb<=1 ? 3 : 2; B.pts += sa===3 && sb===2 ? 1 : 0;}
   else{B.w++;A.l++; B.pts += sb===3 && sa<=1 ? 3 : 2; A.pts += sb===3 && sa===2 ? 1 : 0;}
 });
 return Object.values(map).sort((x,y)=>y.w-x.w||y.pts-x.pts||(y.sw/Math.max(y.sl,1))-(x.sw/Math.max(x.sl,1))||(y.pw/Math.max(y.pl,1))-(x.pw/Math.max(x.pl,1)));
}
function render(){
 const q=document.getElementById("search").value.toLowerCase();
 const list=calc().filter(t=>t.name.toLowerCase().includes(q));
 document.getElementById("rows").innerHTML=list.map((t,i)=>`<tr>
<td class="rank">${i+1}</td><td class="team">${escapeHtml(t.name)}</td><td>${t.mp}</td><td class="win">${t.w}</td><td class="loss">${t.l}</td>
<td>${t.sw}-${t.sl}</td><td>${(t.sw/Math.max(t.sl,1)).toFixed(3)}</td><td>${(t.pw/Math.max(t.pl,1)).toFixed(3)}</td><td class="points">${t.pts}</td></tr>`).join("");
 document.getElementById("history").innerHTML=matches.length?matches.slice().reverse().map((m,i)=>`<div class="match"><div><strong>${escapeHtml(m.a)} vs ${escapeHtml(m.b)}</strong><span class="small">${escapeHtml(m.date)}</span></div><div class="score">${m.score}</div></div>`).join(""):'<div class="empty">No matches yet.</div>';
}
function addMatch(){
 const a=document.getElementById("teamA").value,b=document.getElementById("teamB").value,score=document.getElementById("result").value;
 const pa=document.getElementById("pointsA").value||0,pb=document.getElementById("pointsB").value||0;
 if(!a||!b||a===b){alert("Choose two different teams.");return}
 matches.push({a,b,score,pa,pb,date:new Date().toLocaleString()});
 localStorage.setItem("lmvrMatches",JSON.stringify(matches)); render();
 document.getElementById("pointsA").value="";document.getElementById("pointsB").value="";
 alert("Match saved. Rankings recalculated.");
}
function clearMatches(){if(confirm("Delete all saved matches?")){matches=[];localStorage.removeItem("lmvrMatches");render()}}
function exportData(){const blob=new Blob([JSON.stringify({matches},null,2)],{type:"application/json"});const a=document.createElement("a");a.href=URL.createObjectURL(blob);a.download="lmvr-data.json";a.click();URL.revokeObjectURL(a.href)}
populate();render();
</script>
</body>
</html>
