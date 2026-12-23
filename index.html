
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>GTP CONTROL</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#101820;color:#f1f5f9;font-family:Arial,sans-serif}
header{background:#172635;padding:22px 18px;border-bottom:2px solid #16a085}
header h1{margin:0;font-size:25px;letter-spacing:1px}
header p{color:#9fb0bf;font-size:12px;margin:7px 0 0}
main{padding:18px;max-width:850px;margin:auto}
.card{background:#1b2b3a;padding:17px;border-radius:13px;margin-bottom:15px}
h2{font-size:18px;margin:0 0 15px}
label{display:block;color:#aebdca;font-size:13px;margin:12px 0 6px}
select,input{width:100%;padding:13px;border-radius:8px;border:1px solid #405365;background:#101c28;color:white;font-size:16px}
button{border:0;border-radius:8px;padding:13px 16px;background:#087f68;color:white;font-size:15px;font-weight:bold;cursor:pointer}
button.secondary{background:#34495e}
button:active{opacity:.8}
.row{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.tabs{display:flex;gap:10px}
.tabs button{flex:1}
table{width:100%;border-collapse:collapse;margin-top:12px;font-size:13px}
th,td{padding:7px 4px;border-bottom:1px solid #405365;text-align:center}
th{color:#aebdca}
td input{padding:9px 3px;min-width:0;font-size:14px;text-align:center}
.actions{display:flex;gap:8px;flex-wrap:wrap;margin-top:13px}
.hidden{display:none}
.small{font-size:12px;color:#aebdca}
#status{color:#55d6a6;margin-top:12px;font-size:13px}
</style>
</head>
<body>

<header>
<h1>GTP CONTROL</h1>
<p>ORTALYK EDITION · ГЕОТЕХНОЛОГИЧЕСКИЙ ПОЛИГОН</p>
</header>

<main>
<div class="card">
<h2>Выбор участка</h2>
<label>Участок</label>
<select id="site">
<option>Запад-2</option>
</select>

<label>УПРР</label>
<select id="uprr">
<option>35</option>
<option>36</option>
<option>10-57-1</option>
<option>10-59-1</option>
</select>

<label>Смена</label>
<div class="tabs">
<button onclick="setShift('day')" id="dayBtn">☀ Дневная</button>
<button class="secondary" onclick="setShift('night')" id="nightBtn">☾ Ночная</button>
</div>
</div>

<div class="card">
<h2 id="formTitle">Показатели дневной смены</h2>

<div id="dayFields">
<h3>Откачные скважины (ПР)</h3>
<div id="prTable"></div>
<button class="secondary" onclick="addWell('pr')">+ Добавить ПР</button>

<h3>Закачные скважины (ВР)</h3>
<div id="vrTable"></div>
<button class="secondary" onclick="addWell('vr')">+ Добавить ВР</button>

<h3>Давление и расход кислоты</h3>
<div class="row">
<div><label>Рвр</label><input id="rvr" type="number" step="any"></div>
<div><label>Ркис</label><input id="rkis" type="number" step="any"></div>
<div><label>Q1</label><input id="q1" type="number" step="any"></div>
<div><label>Q2</label><input id="q2" type="number" step="any"></div>
<div><label>Сч1</label><input id="sc1" type="number" step="any"></div>
<div><label>Сч2</label><input id="sc2" type="number" step="any"></div>
</div>
</div>

<div id="nightFields" class="hidden">
<h3>Откачные скважины (ПР)</h3>
<div id="nightPrTable"></div>
<button class="secondary" onclick="addWell('night')">+ Добавить ПР</button>

<h3>Счётчики кислоты</h3>
<div class="row">
<div><label>Сч1</label><input id="nsc1" type="number"></div>
<div><label>Сч2</label><input id="nsc2" type="number"></div>
</div>
</div>

<div class="actions">
<button onclick="saveData()">Сохранить данные</button>
<button class="secondary" onclick="clearForm()">Очистить форму</button>
</div>
<div id="status"></div>
</div>

<div class="card">
<h2>Сохранённые записи</h2>
<div id="records" class="small">Пока записей нет.</div>
</div>
</main>

<script>
let shift = "day";
let prCount = 4;
let vrCount = 5;
let nightCount = 4;

function makeTable(id, type, count, counter=false){
let html='<table><thead><tr><th>№</th><th>Дебит</th>';
if(counter) html+='<th>Счётчик</th>';
html+='</tr></thead><tbody>';

for(let i=1;i<=count;i++){
let number = type==='vr' ? i : String(i).padStart(2,'0');
html+=`<tr><td>${number}</td>
<td><input type="number" step="any" id="${id}_debit_${i}" placeholder="0"></td>`;
if(counter) html+=`<td><input type="number" id="${id}_counter_${i}" placeholder="0"></td>`;
html+='</tr>';
}
html+='</tbody></table>';
document.getElementById(id).innerHTML=html;
}

function renderTables(){
makeTable('prTable','pr',prCount);
makeTable('vrTable','vr',vrCount);
makeTable('nightPrTable','pr',nightCount,true);
}

function addWell(type){
if(type==='pr')prCount++;
if(type==='vr')vrCount++;
if(type==='night')nightCount++;
renderTables();
}

function setShift(value){
shift=value;
document.getElementById('dayFields').classList.toggle('hidden',value!=='day');
document.getElementById('nightFields').classList.toggle('hidden',value!=='night');
document.getElementById('formTitle').textContent=
value==='day'?'Показатели дневной смены':'Показатели ночной смены';
document.getElementById('dayBtn').className=value==='day'?'':'secondary';
document.getElementById('nightBtn').className=value==='night'?'':'secondary';
}

function getValue(id){
return document.getElementById(id)?.value || '';
}

function saveData(){
let record={
date:new Date().toLocaleString('ru-RU'),
site:getValue('site'),
uprr:getValue('uprr'),
shift,
data:{}
};

if(shift==='day'){
record.data.pr=[];
record.data.vr=[];
for(let i=1;i<=prCount;i++){
record.data.pr.push({
well:String(i).padStart(2,'0'),
debit:getValue('prTable_debit_'+i)
});
}
for(let i=1;i<=vrCount;i++){
record.data.vr.push({
well:i,
debit:getValue('vrTable_debit_'+i)
});
}
record.data.pressure={
rvr:getValue('rvr'),
rkis:getValue('rkis'),
q1:getValue('q1'),
q2:getValue('q2'),
sc1:getValue('sc1'),
sc2:getValue('sc2')
};
}else{
record.data.pr=[];
for(let i=1;i<=nightCount;i++){
record.data.pr.push({
well:String(i).padStart(2,'0'),
debit:getValue('nightPrTable_debit_'+i),
counter:getValue('nightPrTable_counter_'+i)
});
}
record.data.acid={
sc1:getValue('nsc1'),
sc2:getValue('nsc2')
};
}

let records=JSON.parse(localStorage.getItem('gtp_records')||'[]');
records.push(record);
localStorage.setItem('gtp_records',JSON.stringify(records));
document.getElementById('status').textContent='✓ Данные сохранены на устройстве';
showRecords();
}

function showRecords(){
let records=JSON.parse(localStorage.getItem('gtp_records')||'[]');
document.getElementById('records').innerHTML=records.length
?records.map(r=>`<p>${r.date} · ${r.site} · УПРР ${r.uprr} · ${r.shift==='day'?'День':'Ночь'}</p>`).join('')
:'Пока записей нет.';
}

function clearForm(){
document.querySelectorAll('input').forEach(i=>i.value='');
document.getElementById('status').textContent='Форма очищена';
}

renderTables();
showRecords();
</script>
</body>
</html>
