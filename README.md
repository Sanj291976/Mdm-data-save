# Mdm-data-save<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>MDM Stock Book</title>
<style>
*{box-sizing:border-box;margin:0;padding:0;}
body{font-family:Arial,sans-serif;background:#0a0e0c;color:#c8d8c0;font-size:14px;}

.hdr{background:#0d2a18;padding:10px 14px;border-bottom:2px solid #3dcc78;}
.hdr h1{color:#3dcc78;font-size:16px;}
.hdr p{color:#555;font-size:10px;}

.tabs{display:flex;}
.tab{flex:1;padding:10px;text-align:center;font-weight:700;font-size:13px;cursor:pointer;color:#555;border-bottom:3px solid transparent;}
.tab.on-m{color:#3dcc78;border-bottom-color:#3dcc78;}
.tab.on-b{color:#f5b731;border-bottom-color:#f5b731;}
.tab.on-c{color:#4488ff;border-bottom-color:#4488ff;}

.pg{display:none;padding:12px;}
.pg.on{display:block;}

/* SUMMARY BOXES */
.boxes{display:grid;grid-template-columns:1fr 1fr;gap:8px;margin-bottom:12px;}
.box{background:#111a11;border-radius:8px;padding:10px;text-align:center;}
.box-lbl{font-size:9px;color:#555;text-transform:uppercase;letter-spacing:0.5px;margin-bottom:4px;}
.box-val{font-size:20px;font-weight:700;}

/* FORM */
.form{background:#111a11;border-radius:8px;padding:12px;margin-bottom:12px;}
.form h3{font-size:12px;color:#3dcc78;margin-bottom:10px;text-transform:uppercase;}
.form h3.b{color:#f5b731;}
.row{display:grid;grid-template-columns:1fr 1fr;gap:8px;margin-bottom:8px;}
.row.full{grid-template-columns:1fr;}
.lbl{font-size:10px;color:#555;text-transform:uppercase;margin-bottom:3px;}
input{width:100%;background:#0a0e0c;border:1px solid #1a3a20;border-radius:6px;color:#c8d8c0;font-size:15px;font-weight:700;padding:12px 8px;font-family:Arial,sans-serif;outline:none;}
input:focus{border-color:#3dcc78;}
input.bfocus:focus{border-color:#f5b731;}
input[readonly]{background:#0a1a10;color:#3dcc78;border-color:#1a3a20;}
input[readonly].bro{background:#1a1000;color:#f5b731;border-color:#2e1e00;}
input.blue[readonly]{background:#0a0a1a;color:#4488ff;border-color:#1a1a3a;}
input.cyan[readonly]{background:#0a1a14;color:#00e5ff;border-color:#0a2a1a;}

.btn{width:100%;padding:14px;border:none;border-radius:8px;font-size:15px;font-weight:700;cursor:pointer;font-family:Arial,sans-serif;margin-bottom:12px;}
.btn-m{background:#3dcc78;color:#0a0e0c;}
.btn-b{background:#f5b731;color:#1a0800;}
.btn:active{opacity:0.8;}

/* TABLE */
.tbl-box{background:#111a11;border-radius:8px;overflow:hidden;}
.tbl-top{display:flex;justify-content:space-between;align-items:center;padding:8px 12px;border-bottom:1px solid #1a3a20;}
.tbl-top span{font-size:12px;color:#3dcc78;font-weight:700;}
.tbl-top span.b{color:#f5b731;}
.clr-btn{background:none;border:1px solid #333;border-radius:5px;color:#555;font-size:10px;padding:3px 8px;cursor:pointer;font-family:Arial,sans-serif;}
table{width:100%;border-collapse:collapse;font-size:11px;}
th{padding:6px 4px;text-align:center;color:#3dcc78;border-bottom:1px solid #1a3a20;font-size:9px;text-transform:uppercase;}
th.b{color:#f5b731;}
td{padding:7px 4px;text-align:center;border-bottom:1px solid #0f1a10;}
.xbtn{background:none;border:none;color:#333;cursor:pointer;font-size:13px;}
.xbtn:active{color:#f06060;}

/* COMBINED */
.cbox{background:#111a11;border-radius:8px;overflow:hidden;margin-bottom:10px;}
.cbox-hdr{padding:8px 14px;font-weight:700;font-size:13px;}
.crow{display:flex;justify-content:space-between;padding:9px 14px;border-bottom:1px solid #1a3a20;}
.crow:last-child{border-bottom:none;}
.crow span{color:#888;font-size:13px;}
.crow strong{font-size:14px;}
.grand{background:#0d2a18;border-radius:8px;padding:14px;text-align:center;margin-bottom:10px;}
.grand p{font-size:10px;color:#555;text-transform:uppercase;letter-spacing:1px;margin-bottom:4px;}
.grand h2{font-size:28px;font-weight:700;color:#3dcc78;}

.toast{display:none;position:fixed;bottom:70px;left:50%;transform:translateX(-50%);background:#1a6b3a;color:white;padding:9px 22px;border-radius:20px;font-size:13px;font-weight:700;z-index:9999;}
</style>
</head>
<body>

<div class="hdr" style="display:flex;justify-content:space-between;align-items:center;">
  <div><h1>🌾 MDM Stock Book</h1><p>MDM · Balvatika Daily Stock</p></div>
  <div style="display:flex;gap:6px;">
    <button ontouchstart="exportData()" style="background:#1a3a20;border:1px solid #3dcc78;color:#3dcc78;border-radius:7px;padding:5px 8px;font-size:11px;font-weight:700;cursor:pointer;">📤 Backup</button>
    <button ontouchstart="showImport()" style="background:#1a3a20;border:1px solid #4488ff;color:#4488ff;border-radius:7px;padding:5px 8px;font-size:11px;font-weight:700;cursor:pointer;">📥 Restore</button>
  </div>
</div>

<div class="tabs">
  <div class="tab on-m" id="t-m" ontouchstart="sw('m')">🌾 MDM</div>
  <div class="tab" id="t-b" ontouchstart="sw('b')">🌱 Balvatika</div>
  <div class="tab" id="t-c" ontouchstart="sw('c')">📊 Combined</div>
</div>

<!-- MDM PAGE -->
<div class="pg on" id="pg-m">
  <div class="boxes">
    <div class="box"><div class="box-lbl">Opening Bal</div><div class="box-val" style="color:#888;" id="s-m-ob">0.000</div></div>
    <div class="box"><div class="box-lbl">Received</div><div class="box-val" style="color:#3dcc78;" id="s-m-rec">0.000</div></div>
    <div class="box"><div class="box-lbl">Total Stock</div><div class="box-val" style="color:#4488ff;" id="s-m-tot">0.000</div></div>
    <div class="box"><div class="box-lbl">Closing Bal</div><div class="box-val" id="s-m-cl">0.000</div></div>
  </div>
  <div class="form">
    <h3>➕ Add MDM Entry</h3>
    <div class="row full"><div class="lbl">📅 Date</div><input type="date" id="m-date"></div>
    <div class="row">
      <div><div class="lbl">Opening Bal</div><input type="text" id="m-ob" readonly></div>
      <div><div class="lbl">Received (Qtl)</div><input type="text" inputmode="decimal" id="m-rec" placeholder="0.000" oninput="calc('m')" ontouchend="calc('m')"></div>
    </div>
    <div class="row">
      <div><div class="lbl">Total (auto)</div><input type="text" id="m-tot" readonly class="blue"></div>
      <div><div class="lbl">Issued OUT</div><input type="text" inputmode="decimal" id="m-out" placeholder="0.000" oninput="calc('m')" ontouchend="calc('m')"></div>
    </div>
    <div class="row full"><div class="lbl">Closing Bal (auto)</div><input type="text" id="m-cl" readonly class="cyan"></div>
  </div>
  <button class="btn btn-m" onclick="save('m')" ontouchstart="">💾 Save MDM Entry</button>
  <div class="tbl-box">
    <div class="tbl-top"><span>📋 History</span><button class="clr-btn" ontouchstart="clrAll('m')">🗑 Clear</button></div>
    <table><thead><tr><th>Date</th><th>Open</th><th>Recd</th><th>Total</th><th>Out</th><th>Close</th><th></th></tr></thead>
    <tbody id="m-tbody"></tbody></table>
  </div>
</div>

<!-- BALVATIKA PAGE -->
<div class="pg" id="pg-b" style="background:#0e0a00;min-height:100vh;">
  <div class="boxes">
    <div class="box" style="background:#1a1000;"><div class="box-lbl">Opening Bal</div><div class="box-val" style="color:#888;" id="s-b-ob">0.000</div></div>
    <div class="box" style="background:#1a1000;"><div class="box-lbl">Received</div><div class="box-val" style="color:#f5b731;" id="s-b-rec">0.000</div></div>
    <div class="box" style="background:#1a1000;"><div class="box-lbl">Total Stock</div><div class="box-val" style="color:#4488ff;" id="s-b-tot">0.000</div></div>
    <div class="box" style="background:#1a1000;"><div class="box-lbl">Closing Bal</div><div class="box-val" id="s-b-cl">0.000</div></div>
  </div>
  <div class="form" style="background:#1a1000;">
    <h3 class="b">➕ Add Balvatika Entry</h3>
    <div class="row full"><div class="lbl">📅 Date</div><input type="date" id="b-date" class="bfocus"></div>
    <div class="row">
      <div><div class="lbl">Opening Bal</div><input type="text" id="b-ob" readonly class="bro"></div>
      <div><div class="lbl">Received (Qtl)</div><input type="text" inputmode="decimal" id="b-rec" placeholder="0.000" oninput="calc('b')" ontouchend="calc('b')" class="bfocus"></div>
    </div>
    <div class="row">
      <div><div class="lbl">Total (auto)</div><input type="text" id="b-tot" readonly class="blue"></div>
      <div><div class="lbl">Issued OUT</div><input type="text" inputmode="decimal" id="b-out" placeholder="0.000" oninput="calc('b')" ontouchend="calc('b')" class="bfocus"></div>
    </div>
    <div class="row full"><div class="lbl">Closing Bal (auto)</div><input type="text" id="b-cl" readonly class="cyan"></div>
  </div>
  <button class="btn btn-b" onclick="save('b')" ontouchstart="">💾 Save Balvatika Entry</button>
  <div class="tbl-box" style="background:#1a1000;">
    <div class="tbl-top"><span class="b">📋 History</span><button class="clr-btn" ontouchstart="clrAll('b')">🗑 Clear</button></div>
    <table><thead><tr><th class="b">Date</th><th class="b">Open</th><th class="b">Recd</th><th class="b">Total</th><th class="b">Out</th><th class="b">Close</th><th></th></tr></thead>
    <tbody id="b-tbody"></tbody></table>
  </div>
</div>

<!-- COMBINED PAGE -->
<div class="pg" id="pg-c" style="min-height:100vh;padding:12px;">
  <div class="cbox">
    <div class="cbox-hdr" style="background:#0d2a18;color:#3dcc78;">🌾 MDM Summary</div>
    <div class="crow"><span>Opening Balance</span><strong style="color:#888;" id="c-m-ob">0.000 Qtl</strong></div>
    <div class="crow"><span>Total Received</span><strong style="color:#3dcc78;" id="c-m-rec">0.000 Qtl</strong></div>
    <div class="crow"><span>Total Stock</span><strong style="color:#4488ff;" id="c-m-tot">0.000 Qtl</strong></div>
    <div class="crow"><span>Total Issued</span><strong style="color:#f06060;" id="c-m-out">0.000 Qtl</strong></div>
    <div class="crow"><span>Closing Balance</span><strong style="color:#00e5ff;" id="c-m-cl">0.000 Qtl</strong></div>
  </div>
  <div class="cbox">
    <div class="cbox-hdr" style="background:#2a1800;color:#f5b731;">🌱 Balvatika Summary</div>
    <div class="crow"><span>Opening Balance</span><strong style="color:#888;" id="c-b-ob">0.000 Qtl</strong></div>
    <div class="crow"><span>Total Received</span><strong style="color:#f5b731;" id="c-b-rec">0.000 Qtl</strong></div>
    <div class="crow"><span>Total Stock</span><strong style="color:#4488ff;" id="c-b-tot">0.000 Qtl</strong></div>
    <div class="crow"><span>Total Issued</span><strong style="color:#f06060;" id="c-b-out">0.000 Qtl</strong></div>
    <div class="crow"><span>Closing Balance</span><strong style="color:#00e5ff;" id="c-b-cl">0.000 Qtl</strong></div>
  </div>
  <div class="grand">
    <p>MDM + Balvatika Grand Total</p>
    <h2 id="grand">0.000 Qtl</h2>
  </div>
</div>

<div class="toast" id="toast">✅ Saved!</div>

<script>
var KEY={m:'mdm_v4',b:'blv_v4'};
var data={m:[],b:[]};

function pf(s){return parseFloat(String(s).replace(',','.'))||0;}
function fm(n){return parseFloat(n||0).toFixed(3);}
function pad(n){return String(n).padStart(2,'0');}
function today(){var d=new Date();return d.getFullYear()+'-'+pad(d.getMonth()+1)+'-'+pad(d.getDate());}
function fmD(s){if(!s)return'';var p=s.split('-');var mo=['Jan','Feb','Mar','Apr','May','Jun','Jul','Aug','Sep','Oct','Nov','Dec'];return p[2]+'-'+mo[parseInt(p[1])-1];}

function loadAll(){
  try{var d=localStorage.getItem(KEY.m);data.m=d?JSON.parse(d):[];}catch(e){data.m=[];}
  try{var d=localStorage.getItem(KEY.b);data.b=d?JSON.parse(d):[];}catch(e){data.b=[];}
}
function saveData(t){try{localStorage.setItem(KEY[t],JSON.stringify(data[t]));}catch(e){}}

function getLastCl(t){
  if(data[t].length===0)return 0;
  return data[t][data[t].length-1].cl;
}

function setOBField(t){
  var cl=getLastCl(t);
  document.getElementById(t+'-ob').value=fm(cl);
  calc(t);
}

function calc(t){
  var ob=pf(document.getElementById(t+'-ob').value);
  var rec=pf(document.getElementById(t+'-rec').value);
  var out=pf(document.getElementById(t+'-out').value);
  var tot=ob+rec;
  var cl=tot-out;
  document.getElementById(t+'-tot').value=fm(tot);
  document.getElementById(t+'-cl').value=fm(cl);
}

function save(t){
  var date=document.getElementById(t+'-date').value||today();
  var ob=pf(document.getElementById(t+'-ob').value);
  var rec=pf(document.getElementById(t+'-rec').value);
  var out=pf(document.getElementById(t+'-out').value);
  if(rec===0&&out===0){alert('Enter Received or Issued!');return;}
  var tot=ob+rec;
  var cl=tot-out;
  data[t].push({id:Date.now(),date:date,ob:ob,rec:rec,tot:tot,out:out,cl:cl});
  data[t].sort(function(a,b){return a.date.localeCompare(b.date);});
  saveData(t);
  // Clear rec and out fields
  document.getElementById(t+'-rec').value='';
  document.getElementById(t+'-out').value='';
  // Set new OB from closing
  document.getElementById(t+'-ob').value=fm(cl);
  calc(t);
  render(t);
  toast();
}

function del(t,id){
  if(!confirm('Delete?'))return;
  data[t]=data[t].filter(function(e){return e.id!==id;});
  saveData(t);
  render(t);
  setOBField(t);
}

function clrAll(t){
  if(!confirm('Clear ALL?'))return;
  data[t]=[];
  saveData(t);
  render(t);
  document.getElementById(t+'-ob').value='';
  document.getElementById(t+'-rec').value='';
  document.getElementById(t+'-out').value='';
  document.getElementById(t+'-tot').value='';
  document.getElementById(t+'-cl').value='';
}

function render(t){
  var e=data[t];
  var tRec=0,tOut=0;
  e.forEach(function(x){tRec+=x.rec;tOut+=x.out;});
  var ob=e.length>0?e[0].ob:0;
  var tot=ob+tRec;
  var cl=e.length>0?e[e.length-1].cl:0;
  document.getElementById('s-'+t+'-ob').textContent=fm(ob);
  document.getElementById('s-'+t+'-rec').textContent=fm(tRec);
  document.getElementById('s-'+t+'-tot').textContent=fm(tot);
  var clEl=document.getElementById('s-'+t+'-cl');
  clEl.textContent=fm(cl);
  clEl.style.color=cl>=0?'#00e5ff':'#f06060';

  var tbody=document.getElementById(t+'-tbody');
  if(e.length===0){tbody.innerHTML='<tr><td colspan="7" style="padding:16px;color:#333;text-align:center;">No entries yet</td></tr>';updateCom();return;}
  var html='';
  e.forEach(function(x){
    var cc=x.cl>=0?'#00e5ff':'#f06060';
    var rc=t==='m'?'#3dcc78':'#f5b731';
    html+='<tr>'+
      '<td style="color:#7a92aa;font-size:10px;">'+fmD(x.date)+'</td>'+
      '<td style="color:#888;">'+fm(x.ob)+'</td>'+
      '<td style="color:'+rc+';font-weight:700;">'+fm(x.rec)+'</td>'+
      '<td style="color:#4488ff;font-weight:700;">'+fm(x.tot)+'</td>'+
      '<td style="color:#f06060;">'+fm(x.out)+'</td>'+
      '<td style="color:'+cc+';font-weight:700;">'+fm(x.cl)+'</td>'+
      '<td><button class="xbtn" onclick="del(\''+t+'\','+x.id+')">✕</button></td>'+
    '</tr>';
  });
  tbody.innerHTML=html;
  updateCom();
}

function updateCom(){
  function s(t){
    var e=data[t];
    if(e.length===0)return{ob:0,rec:0,tot:0,out:0,cl:0};
    var rec=0,out=0;
    e.forEach(function(x){rec+=x.rec;out+=x.out;});
    var ob=e[0].ob;
    return{ob:ob,rec:rec,tot:ob+rec,out:out,cl:e[e.length-1].cl};
  }
  var m=s('m'),b=s('b');
  document.getElementById('c-m-ob').textContent=fm(m.ob)+' Qtl';
  document.getElementById('c-m-rec').textContent=fm(m.rec)+' Qtl';
  document.getElementById('c-m-tot').textContent=fm(m.tot)+' Qtl';
  document.getElementById('c-m-out').textContent=fm(m.out)+' Qtl';
  document.getElementById('c-m-cl').textContent=fm(m.cl)+' Qtl';
  document.getElementById('c-b-ob').textContent=fm(b.ob)+' Qtl';
  document.getElementById('c-b-rec').textContent=fm(b.rec)+' Qtl';
  document.getElementById('c-b-tot').textContent=fm(b.tot)+' Qtl';
  document.getElementById('c-b-out').textContent=fm(b.out)+' Qtl';
  document.getElementById('c-b-cl').textContent=fm(b.cl)+' Qtl';
  document.getElementById('grand').textContent=fm(m.cl+b.cl)+' Qtl';
}

function sw(t){
  document.querySelectorAll('.pg').forEach(function(p){p.classList.remove('on');});
  document.querySelectorAll('.tab').forEach(function(b){b.classList.remove('on-m','on-b','on-c');});
  document.getElementById('pg-'+t).classList.add('on');
  document.getElementById('t-'+t).classList.add('on-'+t);
  if(t==='c')updateCom();
}

function toast(){
  var el=document.getElementById('toast');
  el.style.display='block';
  setTimeout(function(){el.style.display='none';},1800);
}

// INIT
document.getElementById('m-date').value=today();
document.getElementById('b-date').value=today();
loadAll();
render('m');render('b');
setOBField('m');setOBField('b');
</script>

<!-- IMPORT MODAL -->
<div id="imp-modal" style="display:none;position:fixed;inset:0;background:rgba(0,0,0,0.85);z-index:999;align-items:flex-end;justify-content:center;">
  <div style="background:#111a11;border-radius:14px 14px 0 0;padding:16px;width:100%;max-width:480px;border-top:2px solid #4488ff;">
    <div style="font-size:15px;font-weight:700;color:#4488ff;margin-bottom:10px;">📥 Restore Backup</div>
    <div style="font-size:11px;color:#555;margin-bottom:8px;">Paste your backup text below:</div>
    <textarea id="imp-txt" style="width:100%;height:120px;background:#0a0e0c;border:1px solid #1a3a20;border-radius:7px;color:#c8d8c0;font-size:12px;padding:8px;font-family:Arial,sans-serif;outline:none;" placeholder="Paste backup data here..."></textarea>
    <div style="display:flex;gap:8px;margin-top:10px;">
      <button ontouchstart="hideImport()" style="flex:1;padding:10px;background:#0a0e0c;border:1px solid #333;border-radius:7px;color:#555;font-size:13px;font-weight:700;cursor:pointer;">Cancel</button>
      <button ontouchstart="importData()" style="flex:1;padding:10px;background:#1a3a6a;border:none;border-radius:7px;color:#4488ff;font-size:13px;font-weight:700;cursor:pointer;">✅ Restore</button>
    </div>
  </div>
</div>

<script>
function exportData(){
  var backup={m:data.m,b:data.b,exported:new Date().toLocaleDateString('en-IN')};
  var txt='MDM_BACKUP::'+JSON.stringify(backup);
  if(navigator.share){
    navigator.share({title:'MDM Stock Backup',text:txt});
  } else {
    navigator.clipboard&&navigator.clipboard.writeText(txt);
    alert('Backup copied! Save it in WhatsApp or Notes!');
  }
}

function showImport(){
  var m=document.getElementById('imp-modal');
  m.style.display='flex';
  document.getElementById('imp-txt').value='';
}

function hideImport(){
  document.getElementById('imp-modal').style.display='none';
}

function importData(){
  var txt=document.getElementById('imp-txt').value.trim();
  if(!txt.startsWith('MDM_BACKUP::')){alert('Invalid backup data!');return;}
  try{
    var backup=JSON.parse(txt.replace('MDM_BACKUP::',''));
    if(backup.m)data.m=backup.m;
    if(backup.b)data.b=backup.b;
    saveData('m');saveData('b');
    hideImport();
    render('m');render('b');
    setOBField('m');setOBField('b');
    alert('✅ Data restored successfully!');
  }catch(e){alert('Error restoring data! Please check backup text.');}
}
</script>
</body>
</html>
