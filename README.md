<!DOCTYPE html>
<!-- saved from url=(0124)file:///C:/Users/harsh/Downloads/Smart%20Bus%20Maintenance%20and%20Transport%20Management%20System%20%E2%80%93%20APSRTC.html -->
<html lang="en"><head><meta http-equiv="Content-Type" content="text/html; charset=UTF-8">

<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Smart Bus Maintenance and Transport Management System – APSRTC</title>
<style>
:root{--bg:#f4f6fa;--card:#fff;--tx:#1a2233;--mut:#5d6b82;--bd:#dde3ee;--pri:#c8102e;--pri2:#0b3d91;--ok:#1b8a4b;--warn:#c77700;--bad:#c8102e;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media(prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#111723;--card:#1a2233;--tx:#e8edf6;--mut:#9aa8c0;--bd:#2c3850;--pri:#ff4d63;--pri2:#6ea0ff;--ok:#4cd08a;--warn:#f0b050;--bad:#ff6b7d;color-scheme:dark}}
:root[data-theme="dark"]{--bg:#111723;--card:#1a2233;--tx:#e8edf6;--mut:#9aa8c0;--bd:#2c3850;--pri:#ff4d63;--pri2:#6ea0ff;--ok:#4cd08a;--warn:#f0b050;--bad:#ff6b7d;color-scheme:dark}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--tx);font:15px/1.5 system-ui,-apple-system,"Segoe UI",Roboto,sans-serif}
header{background:var(--pri2);color:#fff;padding:14px 18px;display:flex;flex-wrap:wrap;gap:10px;align-items:center;justify-content:space-between}
header h1{font-size:clamp(15px,3.6vw,21px);margin:0;line-height:1.25}
header small{opacity:.85;display:block;font-weight:400;font-size:12px}
nav{display:flex;gap:6px}
nav a,.tabs button{cursor:pointer;border:1px solid transparent;border-radius:8px;padding:7px 14px;text-decoration:none;font:inherit;font-weight:600}
nav a{color:#fff;background:rgba(255,255,255,.14)}
nav a.on{background:#fff;color:#0b3d91}
main{max-width:1050px;margin:0 auto;padding:16px}
.hero{background:linear-gradient(120deg,var(--pri),var(--pri2));color:#fff;border-radius:14px;padding:22px;margin-bottom:16px}
.hero h2{margin:0 0 4px;font-size:22px}.hero p{margin:0;opacity:.92}
.grid{display:grid;gap:12px;grid-template-columns:repeat(auto-fit,minmax(150px,1fr));margin-bottom:16px}
.card{background:var(--card);border:1px solid var(--bd);border-radius:12px;padding:16px;margin-bottom:16px}
.grid .card{margin:0}
.kpi b{display:block;font-size:26px}.kpi span{color:var(--mut);font-size:13px}
h3{margin:0 0 10px;font-size:17px}
.row{display:flex;flex-wrap:wrap;gap:10px;align-items:end}
label{display:flex;flex-direction:column;font-size:12px;color:var(--mut);gap:3px;flex:1;min-width:130px}
input,select,textarea{font:inherit;padding:8px 10px;border:1px solid var(--bd);border-radius:8px;background:var(--bg);color:var(--tx)}
.btn{background:var(--pri);color:#fff;border:0;border-radius:8px;padding:9px 16px;font:inherit;font-weight:600;cursor:pointer}
.btn.s{padding:4px 9px;font-size:12px;background:var(--pri2)}
.wrap{overflow-x:auto}
table{width:100%;border-collapse:collapse;font-size:14px}
th,td{text-align:left;padding:8px 10px;border-bottom:1px solid var(--bd);white-space:nowrap}
th{color:var(--mut);font-size:12px;text-transform:uppercase}
.tag{padding:2px 9px;border-radius:99px;font-size:12px;font-weight:600;border:1px solid currentColor}
.Running,.Done{color:var(--ok)}.Depot,.Pending{color:var(--mut)}.Maintenance,.Progress{color:var(--warn)}.Breakdown,.High{color:var(--bad)}
.tabs{display:flex;gap:6px;margin-bottom:14px;flex-wrap:wrap}
.tabs button{background:var(--card);color:var(--tx);border-color:var(--bd)}
.tabs button.on{background:var(--pri);color:#fff}
.bar{height:8px;border-radius:5px;background:var(--bd);overflow:hidden;min-width:70px}
.bar i{display:block;height:100%;background:var(--ok)}
.hide{display:none}.note{color:var(--mut);font-size:12px}
.msg{color:var(--ok);font-weight:600;margin-top:8px}
</style>
</head>
<body>
<header>
<h1>Smart Bus Maintenance and Transport Management System<small>Andhra Pradesh State Road Transport Corporation (APSRTC)</small></h1>
<nav><a href="file:///C:/Users/harsh/Downloads/Smart%20Bus%20Maintenance%20and%20Transport%20Management%20System%20%E2%80%93%20APSRTC.html#user" id="n-user" class="on">User</a><a href="file:///C:/Users/harsh/Downloads/Smart%20Bus%20Maintenance%20and%20Transport%20Management%20System%20%E2%80%93%20APSRTC.html#admin" id="n-admin">Admin</a></nav>
</header>
<main>

<!-- USER PAGE -->
<section id="user">
<div class="hero"><h2>Plan your journey with APSRTC</h2><p>Search routes, check live bus status and share feedback.</p></div>
<div class="card"><h3>Find a bus</h3>
<div class="row">
<label>From<select id="from"><option>Guntur</option><option>Vijayawada</option><option>Tirupati</option><option>Visakhapatnam</option><option>Nellore</option><option>Kurnool</option><option>Rajahmundry</option><option>Ongole</option></select></label>
<label>To<select id="to"><option>Guntur</option><option>Vijayawada</option><option>Tirupati</option><option>Visakhapatnam</option><option>Nellore</option><option>Kurnool</option><option>Rajahmundry</option><option>Ongole</option></select></label>
<label>Bus type<select id="type"><option>Any</option><option>Palle Velugu</option><option>Express</option><option>Super Luxury</option><option>AC</option></select></label>
<button class="btn" onclick="search()">Search</button></div>
<div class="wrap" style="margin-top:12px"><table><thead><tr><th>Route</th><th>Type</th><th>Departs</th><th>Duration</th><th>Fare</th><th>Seats</th><th></th></tr></thead><tbody id="res"><tr><td>Guntur → Vijayawada</td><td>Express</td><td>06:30</td><td>1h 15m</td><td>₹65</td><td>42</td><td><button class="btn s" onclick="book(0)">Book</button></td></tr></tbody></table></div>
<div id="bk" class="msg"></div></div>
<div class="card"><h3>Live bus status</h3>
<div class="wrap"><table><thead><tr><th>Bus</th><th>Route</th><th>Status</th><th>Next stop</th></tr></thead><tbody id="live"><tr><td>AP39Z1001</td><td>Guntur → Vijayawada</td><td><span class="tag Running">Running</span></td><td>Mangalagiri</td></tr><tr><td>AP39Z1002</td><td>Guntur → Tirupati</td><td><span class="tag Running">Running</span></td><td>Tenali</td></tr><tr><td>AP16Z2003</td><td>Vijayawada → Visakhapatnam</td><td><span class="tag Running">Running</span></td><td>Chilakaluripet</td></tr><tr><td>AP39Z1004</td><td>Guntur → Ongole</td><td><span class="tag Maintenance">Maintenance</span></td><td>—</td></tr><tr><td>AP26Z3005</td><td>Nellore → Tirupati</td><td><span class="tag Running">Running</span></td><td>Renigunta</td></tr><tr><td>AP21Z4006</td><td>Kurnool → Vijayawada</td><td><span class="tag Breakdown">Breakdown</span></td><td>—</td></tr><tr><td>AP05Z5007</td><td>Rajahmundry → Visakhapatnam</td><td><span class="tag Running">Running</span></td><td>Kavali</td></tr><tr><td>AP16Z2008</td><td>Guntur → Visakhapatnam</td><td><span class="tag Depot">Depot</span></td><td>—</td></tr></tbody></table></div>
<p class="note">Demo data. In a real deployment this would come from GPS trackers on each bus.</p></div>
<div class="card"><h3>Complaint / feedback</h3>
<div class="row"><label>Name<input id="cn"></label><label>Bus number (optional)<input id="cb" placeholder="AP39Z1001"></label></div>
<label style="margin-top:10px">Message<textarea id="cm" rows="3"></textarea></label>
<button class="btn" style="margin-top:10px" onclick="sendFb()">Submit</button><div id="fbm" class="msg"></div></div>
</section>

<!-- ADMIN PAGE -->
<section id="admin" class="hide">
<div id="login" class="card" style="max-width:380px;margin:30px auto">
<h3>Admin login</h3>
<label>Username<input id="au" value="admin"></label>
<label style="margin-top:10px">Password<input id="ap" type="password" placeholder="admin123"></label>
<button class="btn" style="margin-top:12px" onclick="login()">Sign in</button>
<div id="le" class="msg" style="color:var(--bad)"></div>
<p class="note">Demo credentials: admin / admin123. Front-end demo only, not real security.</p></div>

<div id="panel" class="hide">
<div class="tabs" id="tabs"><button onclick="tab('dash')" class="on">Dashboard</button><button onclick="tab('fleet')">Fleet</button><button onclick="tab('maint')">Maintenance</button><button onclick="tab('routes')">Routes and trips</button></div>

<div id="t-dash"><div class="grid" id="kpis"></div>
<div class="card"><h3>Service alerts</h3><div id="alerts"></div></div>
<div class="card"><h3>Complaints received</h3><div id="fblist" class="note">None yet. Submit one from the User page.</div></div></div>

<div id="t-fleet" class="hide"><div class="card"><h3>Fleet</h3><div class="wrap"><table><thead><tr><th>Bus</th><th>Depot</th><th>Type</th><th>Route</th><th>Status</th><th>Fuel</th><th>Odometer</th><th>Next service</th></tr></thead><tbody id="fleet"></tbody></table></div></div></div>

<div id="t-maint" class="hide">
<div class="card"><h3>Schedule maintenance job</h3>
<div class="row"><label>Bus<select id="mb"><option>AP39Z1001</option><option>AP39Z1002</option><option>AP16Z2003</option><option>AP39Z1004</option><option>AP26Z3005</option><option>AP21Z4006</option><option>AP05Z5007</option><option>AP16Z2008</option></select></label>
<label>Job<select id="mj"><option>Oil change</option><option>Brake inspection</option><option>Tyre replacement</option><option>Engine repair</option><option>Electrical check</option><option>Body repair</option></select></label>
<label>Priority<select id="mp"><option>Normal</option><option>High</option></select></label>
<label>Date<input id="md" type="date"></label>
<label>Cost (₹)<input id="mc" type="number" value="2000"></label>
<button class="btn" onclick="addJob()">Add job</button></div></div>
<div class="card"><h3>Maintenance log</h3><div class="wrap"><table><thead><tr><th>#</th><th>Bus</th><th>Job</th><th>Priority</th><th>Date</th><th>Cost</th><th>Status</th><th>Action</th></tr></thead><tbody id="jobs"></tbody></table></div></div></div>

<div id="t-routes" class="hide">
<div class="card"><h3>Routes and trips</h3><div class="wrap"><table><thead><tr><th>Route</th><th>Type</th><th>Departs</th><th>Fare</th><th>Assigned bus</th></tr></thead><tbody id="rt"></tbody></table></div></div></div>

<button class="btn" style="background:var(--mut)" onclick="logout()">Sign out</button>
</div>
</section>
</main>

<script>
var cities=["Guntur","Vijayawada","Tirupati","Visakhapatnam","Nellore","Kurnool","Rajahmundry","Ongole"];
var routes=[["Guntur","Vijayawada","Express","06:30","1h 15m",65,42],["Guntur","Tirupati","Super Luxury","21:00","6h 30m",520,18],["Vijayawada","Visakhapatnam","AC","22:15","7h",640,12],["Guntur","Ongole","Palle Velugu","08:00","2h 30m",110,35],["Nellore","Tirupati","Express","07:45","2h",120,30],["Kurnool","Vijayawada","Super Luxury","20:30","6h",480,9],["Rajahmundry","Visakhapatnam","Express","09:10","3h 30m",230,27],["Guntur","Visakhapatnam","AC","20:00","8h",720,15]];
var buses=[["AP39Z1001","Guntur","Express",0,"Running",72,184200,"2026-12-20"],["AP39Z1002","Guntur","Super Luxury",1,"Running",55,251900,"2026-12-05"],["AP16Z2003","Vijayawada","AC",2,"Running",64,98700,"2027-01-10"],["AP39Z1004","Guntur","Palle Velugu",3,"Maintenance",20,310400,"2026-11-25"],["AP26Z3005","Nellore","Express",4,"Running",81,142300,"2027-02-01"],["AP21Z4006","Kurnool","Super Luxury",5,"Breakdown",12,276000,"2026-11-20"],["AP05Z5007","Rajahmundry","Express",6,"Running",47,167800,"2026-12-12"],["AP16Z2008","Vijayawada","AC",7,"Depot",90,45200,"2027-03-15"]];
var jobs=[{id:1,bus:"AP39Z1004",job:"Brake inspection",pr:"High",date:"2026-11-28",cost:4500,st:"Progress"},{id:2,bus:"AP21Z4006",job:"Engine repair",pr:"High",date:"2026-11-29",cost:18000,st:"Pending"},{id:3,bus:"AP39Z1001",job:"Oil change",pr:"Normal",date:"2026-11-10",cost:2200,st:"Done"}];
var fbs=[],today=new Date("2026-11-29"),stops=["Mangalagiri","Tenali","Chilakaluripet","Nellore Bypass","Renigunta","Eluru","Kavali","Anakapalle"];
function $(i){return document.getElementById(i)}
function opts(a){return a.map(function(x){return"<option>"+x+"</option>"}).join("")}
function tag(s){return'<span class="tag '+s+'">'+s+'</span>'}
function rname(r){return r[0]+" → "+r[1]}

function search(){var f=$("from").value,t=$("to").value,ty=$("type").value;
var h=routes.filter(function(r){return(r[0]==f&&r[1]==t)&&(ty=="Any"||r[2]==ty)}).map(function(r,i){var k=routes.indexOf(r);return"<tr><td>"+rname(r)+"</td><td>"+r[2]+"</td><td>"+r[3]+"</td><td>"+r[4]+"</td><td>₹"+r[5]+"</td><td>"+r[6]+"</td><td><button class='btn s' onclick='book("+k+")'>Book</button></td></tr>"}).join("");
$("res").innerHTML=h||"<tr><td colspan=7>No direct bus found for this selection. Try other cities.</td></tr>";$("bk").textContent=""}
function book(k){var r=routes[k];if(r[6]>0){r[6]--;}$("bk").textContent="Seat booked on "+rname(r)+" ("+r[2]+") at "+r[3]+". Fare ₹"+r[5]+". Demo booking only.";search()}
function renderLive(){$("live").innerHTML=buses.map(function(b,i){return"<tr><td>"+b[0]+"</td><td>"+rname(routes[b[3]])+"</td><td>"+tag(b[4])+"</td><td>"+(b[4]=="Running"?stops[i%stops.length]:"—")+"</td></tr>"}).join("")}
function sendFb(){var m=$("cm").value.trim();if(!m){$("fbm").textContent="Please write a message.";return}
fbs.push({n:$("cn").value||"Anonymous",b:$("cb").value||"-",m:m});$("cm").value="";$("fbm").textContent="Thank you. Your feedback has been sent to the admin.";renderAdmin()}

function login(){if($("au").value=="admin"&&$("ap").value=="admin123"){$("login").classList.add("hide");$("panel").classList.remove("hide");$("le").textContent="";renderAdmin()}else $("le").textContent="Invalid username or password."}
function logout(){$("panel").classList.add("hide");$("login").classList.remove("hide");$("ap").value=""}
var tabsDef=[["dash","Dashboard"],["fleet","Fleet"],["maint","Maintenance"],["routes","Routes and trips"]];
function tab(n){tabsDef.forEach(function(t){$("t-"+t[0]).classList.toggle("hide",t[0]!=n)});var bs=$("tabs").children;for(var i=0;i<bs.length;i++)bs[i].classList.toggle("on",tabsDef[i][0]==n)}
function days(d){return Math.round((new Date(d)-today)/864e5)}
function renderAdmin(){
var run=buses.filter(function(b){return b[4]=="Running"}).length,m=buses.filter(function(b){return b[4]=="Maintenance"||b[4]=="Breakdown"}).length,open=jobs.filter(function(j){return j.st!="Done"}).length,cost=jobs.reduce(function(s,j){return s+j.cost},0);
$("kpis").innerHTML=[[buses.length,"Total buses"],[run,"Running now"],[m,"Off road"],[open,"Open jobs"],["₹"+cost.toLocaleString("en-IN"),"Maintenance cost"],[fbs.length,"Complaints"]].map(function(k){return'<div class="card kpi"><b>'+k[0]+'</b><span>'+k[1]+'</span></div>'}).join("");
var al=buses.filter(function(b){return days(b[7])<=14||b[5]<25}).map(function(b){var why=[];if(days(b[7])<0)why.push("service overdue by "+(-days(b[7]))+" days");else if(days(b[7])<=14)why.push("service due in "+days(b[7])+" days");if(b[5]<25)why.push("low fuel ("+b[5]+"%)");return"<p><b>"+b[0]+"</b> ("+b[1]+"): "+why.join(", ")+"</p>"}).join("");
$("alerts").innerHTML=al||"No alerts.";
if(fbs.length)$("fblist").innerHTML=fbs.map(function(f){return"<p><b>"+esc(f.n)+"</b> (bus "+esc(f.b)+"): "+esc(f.m)+"</p>"}).join("");
$("fleet").innerHTML=buses.map(function(b){return"<tr><td>"+b[0]+"</td><td>"+b[1]+"</td><td>"+b[2]+"</td><td>"+rname(routes[b[3]])+"</td><td>"+tag(b[4])+"</td><td><div class=bar><i style='width:"+b[5]+"%'></i></div></td><td>"+b[6].toLocaleString("en-IN")+" km</td><td>"+b[7]+"</td></tr>"}).join("");
$("jobs").innerHTML=jobs.map(function(j){var nx=j.st=="Pending"?"Progress":j.st=="Progress"?"Done":"";return"<tr><td>"+j.id+"</td><td>"+j.bus+"</td><td>"+j.job+"</td><td>"+tag(j.pr)+"</td><td>"+j.date+"</td><td>₹"+j.cost+"</td><td>"+tag(j.st)+"</td><td>"+(nx?"<button class='btn s' onclick='adv("+j.id+")'>Mark "+(nx=="Done"?"done":"in progress")+"</button>":"")+"</td></tr>"}).join("");
$("rt").innerHTML=routes.map(function(r,i){var b=buses.filter(function(x){return x[3]==i})[0];return"<tr><td>"+rname(r)+"</td><td>"+r[2]+"</td><td>"+r[3]+"</td><td>₹"+r[5]+"</td><td>"+(b?b[0]+" "+tag(b[4]):"Unassigned")+"</td></tr>"}).join("");renderLive()}
function esc(s){return String(s).replace(/[&<>"]/g,function(c){return{"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;"}[c]})}
function addJob(){var b=$("mb").value;jobs.push({id:jobs.length+1,bus:b,job:$("mj").value,pr:$("mp").value,date:$("md").value||"2026-11-30",cost:+$("mc").value||0,st:"Pending"});renderAdmin()}
function adv(id){var j=jobs.filter(function(x){return x.id==id})[0],b=buses.filter(function(x){return x[0]==j.bus})[0];
if(j.st=="Pending"){j.st="Progress";if(b[4]!="Breakdown")b[4]="Maintenance";else b[4]="Maintenance"}else{j.st="Done";if(!jobs.some(function(x){return x.bus==j.bus&&x.st!="Done"})){b[4]="Running";b[7]="2027-03-01"}}renderAdmin()}

function route(){var h=location.hash=="#admin"?"admin":"user";$("user").classList.toggle("hide",h!="user");$("admin").classList.toggle("hide",h!="admin");$("n-user").classList.toggle("on",h=="user");$("n-admin").classList.toggle("on",h=="admin")}
$("from").innerHTML=opts(cities);$("to").innerHTML=opts(cities);$("from").value="Guntur";$("to").value="Vijayawada";
$("mb").innerHTML=opts(buses.map(function(b){return b[0]}));
$("tabs").innerHTML=tabsDef.map(function(t){return"<button onclick=\"tab('"+t[0]+"')\">"+t[1]+"</button>"}).join("");
tab("dash");renderLive();search();route();window.addEventListener("hashchange",route);
</script>


</body></html>
