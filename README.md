<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<script>try{var t=localStorage.getItem("pharmacy_theme");if(t)document.documentElement.setAttribute("data-theme",t)}catch(e){}</script>
<title>صيدلية - صرف الأدوية</title>
<link rel="manifest" href="manifest.json">
<meta name="theme-color" content="#00897b">
<meta name="mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="default">
<meta name="apple-mobile-web-app-title" content="صرف الأدوية">
<link rel="apple-touch-icon" href="icon-192.png">
<style>
:root{--bg:#eef4fb;--card:#fff;--ink:#14263d;--mut:#62758d;--pri:#1565c0;--pri-d:#0d47a1;--tint:#e3eefb;--line:#d8e3f0;--danger:#d32f2f;--warn:#b45309;--warn-bg:#fff4e0;--r:16px;--g1:#00897b;--g2:#1565c0;--c0:#e0f2f1;--c0b:#00897b;--c1:#e3f2fd;--c1b:#1e88e5;--c2:#f3e5f5;--c2b:#8e24aa;--c3:#fff3e0;--c3b:#ef6c00;--c4:#fce4ec;--c4b:#d81b60;--c5:#e8f5e9;--c5b:#43a047}
@media(prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#0c1522;--card:#142235;--ink:#e6eef8;--mut:#93a6bf;--pri:#64a8f5;--pri-d:#90c2fa;--tint:#1a2f4a;--line:#25395a;--danger:#ef7070;--warn:#f0a94a;--warn-bg:#33291a;--c0:#12332f;--c1:#14304d;--c2:#2b1d38;--c3:#38271a;--c4:#38202b;--c5:#1a3320}}
:root[data-theme="dark"]{--bg:#0c1522;--card:#142235;--ink:#e6eef8;--mut:#93a6bf;--pri:#64a8f5;--pri-d:#90c2fa;--tint:#1a2f4a;--line:#25395a;--danger:#ef7070;--warn:#f0a94a;--warn-bg:#33291a;--c0:#12332f;--c1:#14304d;--c2:#2b1d38;--c3:#38271a;--c4:#38202b;--c5:#1a3320}
:root[data-theme="light"]{color-scheme:light}
:root[data-theme="dark"]{color-scheme:dark}
*{box-sizing:border-box;-webkit-tap-highlight-color:transparent}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
body{margin:0;background:var(--bg);color:var(--ink);font-family:'Segoe UI',Tahoma,'Noto Naskh Arabic',Arial,sans-serif;font-size:16px;line-height:1.5;padding:env(safe-area-inset-top,0px) 0 calc(84px + env(safe-area-inset-bottom,0px))}
button,input{font:inherit;color:inherit}
button{cursor:pointer;border:0}
:focus-visible{outline:3px solid var(--pri);outline-offset:2px}
header{background:linear-gradient(135deg,var(--g1),var(--g2));color:#fff;padding:14px 16px;display:flex;justify-content:space-between;align-items:center;gap:10px;flex-wrap:wrap}
header h1{margin:0;font-size:19px}
.pill{background:rgba(255,255,255,.2);padding:4px 12px;border-radius:99px;font-size:14px;white-space:nowrap}
main{max-width:1180px;margin:0 auto;padding:14px;display:grid;gap:14px}
section{background:var(--card);border-radius:var(--r);padding:16px;border:1px solid var(--line);box-shadow:0 2px 10px rgba(21,101,192,.07)}
#s-pat{border-top:5px solid var(--g1)}
.two{display:grid;gap:10px}
.two .field{margin-bottom:0}
.lbl{font-size:13px;color:var(--mut);font-weight:700;margin:0 0 4px}
h2{margin:0 0 12px;font-size:17px;display:flex;justify-content:space-between;align-items:center;gap:8px;flex-wrap:wrap}
.lnk{background:none;color:var(--mut);font-size:13px;text-decoration:underline;padding:6px}
.field{width:100%;padding:12px 14px;border:1.5px solid var(--line);border-radius:10px;background:var(--bg);margin-bottom:10px}
.field:focus{border-color:var(--pri);outline:none}
.row{display:flex;gap:8px}
.row .field{margin-bottom:0;min-width:0}
.btn{padding:12px 16px;border-radius:12px;font-weight:700;background:linear-gradient(135deg,var(--g1),var(--g2));color:#fff;white-space:nowrap}
.btn:active{filter:brightness(.9)}
.btn.sec{background:var(--tint);color:var(--pri-d)}
.btn.sec:active{filter:none;background:var(--line)}
.btn.dng{background:transparent;color:var(--danger);border:1.5px solid var(--danger)}
.grid{display:grid;grid-template-columns:repeat(2,1fr);gap:10px;margin:12px 0}
.tile{position:relative;background:var(--tb,var(--tint));border:0;border-bottom:4px solid var(--ta,var(--pri));border-radius:12px;padding:14px 10px;text-align:center;font-weight:700;color:var(--ink);min-height:74px;width:100%;direction:ltr}
.tile small{display:block;font-weight:400;color:var(--mut);margin-top:3px}
.tile:active{transform:scale(.96)}
.c0{--tb:var(--c0);--ta:var(--c0b)}.c1{--tb:var(--c1);--ta:var(--c1b)}.c2{--tb:var(--c2);--ta:var(--c2b)}.c3{--tb:var(--c3);--ta:var(--c3b)}.c4{--tb:var(--c4);--ta:var(--c4b)}.c5{--tb:var(--c5);--ta:var(--c5b)}
.tile .x{position:absolute;top:5px;left:5px;width:26px;height:26px;border-radius:50%;background:var(--danger);color:#fff;font-size:16px;line-height:26px;text-align:center;display:none}
.editing .tile .x{display:block}
details{border-top:1px dashed var(--line);margin-top:12px;padding-top:12px}
summary{font-weight:700;cursor:pointer;padding:4px 0;color:var(--pri-d)}
details .row{margin-top:10px;flex-wrap:wrap}
.item{display:grid;grid-template-columns:1fr auto;gap:6px 10px;padding:12px 0;border-bottom:1px solid var(--line);align-items:center}
.item b{direction:ltr;text-align:right;unicode-bidi:plaintext}
.item .sub{color:var(--mut);font-size:13px}
.step{display:flex;align-items:center;gap:2px;background:var(--bg);border-radius:10px}
.step button{width:40px;height:40px;background:none;font-size:22px;color:var(--pri-d)}
.step span{min-width:26px;text-align:center;font-weight:700}
.line-total{font-weight:700;font-variant-numeric:tabular-nums}
.rm{background:none;color:var(--danger);font-size:13px;padding:6px 0}
.total{display:flex;justify-content:space-between;align-items:baseline;font-size:20px;font-weight:700;margin:14px 0}
.total span:last-child{color:var(--pri-d);font-variant-numeric:tabular-nums}
.actions{display:flex;gap:8px}
.actions .btn{flex:1}
.banner{display:none;background:var(--warn-bg);color:var(--warn);border-radius:10px;padding:10px 12px;margin-bottom:12px;font-weight:700;justify-content:space-between;align-items:center;gap:8px}
.empty{text-align:center;color:var(--mut);padding:22px 8px;background:var(--bg);border-radius:10px}
.pt{display:flex;justify-content:space-between;align-items:center;gap:10px;padding:12px 0;border-bottom:1px solid var(--line);flex-wrap:wrap}
.pt .meta{flex:1 1 200px}
.pt .nm{font-weight:700}
.pt .sub{color:var(--mut);font-size:13px}
.pt .bt{display:flex;gap:6px}
.pt .bt button{padding:9px 14px;font-size:14px}
.bar{position:fixed;inset:auto 0 calc(62px + env(safe-area-inset-bottom,0px)) 0;margin:0 10px;background:linear-gradient(135deg,var(--g1),var(--g2));color:#fff;border-radius:14px;padding:10px 14px;display:none;justify-content:space-between;align-items:center;box-shadow:0 6px 20px rgba(0,0,0,.25)}
.bar button{background:#fff;color:#0d47a1;padding:9px 14px;border-radius:10px;font-weight:700}
nav{position:fixed;inset:auto 0 0 0;background:var(--card);border-top:1px solid var(--line);display:flex;padding-bottom:env(safe-area-inset-bottom,0px)}
nav button{flex:1;background:none;padding:10px 4px;color:var(--mut);font-size:13px;font-weight:700;position:relative}
nav button.on{color:var(--pri)}
nav button.on::before{content:"";position:absolute;top:0;left:25%;right:25%;height:3px;background:var(--pri);border-radius:0 0 3px 3px}
nav i{font-style:normal;display:block;font-size:20px}
nav em{position:absolute;top:4px;right:calc(50% - 26px);background:var(--danger);color:#fff;font-style:normal;font-size:11px;min-width:18px;height:18px;border-radius:9px;line-height:18px;padding:0 4px}
#toast{position:fixed;top:calc(12px + env(safe-area-inset-top,0px));left:50%;transform:translate(-50%,-90px);background:#12302f;color:#fff;padding:10px 18px;border-radius:99px;font-size:14px;transition:transform .25s;z-index:9;max-width:90%;text-align:center}
#toast.show{transform:translate(-50%,0)}
@media(max-width:899px){
 section{display:none}
 body[data-tab=meds] #s-meds,body[data-tab=meds] #s-inv,body[data-tab=meds] #s-pat,body[data-tab=pts] #s-pts{display:block}
 body[data-tab=meds] .bar.has{display:flex}
}
@media(min-width:900px){
 body{padding-bottom:30px}
 main{grid-template-columns:1.3fr 1fr;align-items:start}
 #s-pts,#s-pat{grid-column:1/-1}
 .two{grid-template-columns:1fr 1fr}
 nav,.bar{display:none!important}
 .grid{grid-template-columns:repeat(3,1fr)}
 .item{grid-template-columns:1fr auto auto auto}
}
@media(prefers-reduced-motion:reduce){*{transition:none!important}}
#printArea{display:none}
.pa{font-family:Arial,Tahoma,sans-serif;direction:rtl;color:#000}
.pa h1{text-align:center;color:#0d47a1;margin:0 0 10px}
.pa table{width:100%;border-collapse:collapse;margin-top:12px}
.pa th{background:#1565c0;color:#fff;border:1px solid #333;padding:8px;-webkit-print-color-adjust:exact;print-color-adjust:exact}
.pa td{border:1px solid #333;padding:7px;vertical-align:top;unicode-bidi:plaintext}
.pa h2{color:#c62828;margin-top:16px}
@page{margin:14mm}
@media print{body>*:not(#printArea){display:none!important}#printArea{display:block!important}body{background:#fff;padding:0}}
#saveBtn{width:100%;padding:18px;font-size:20px;border-radius:14px;box-shadow:0 4px 14px rgba(21,101,192,.3)}
.daynav{display:flex;gap:8px;margin-bottom:8px}.daynav .btn{padding:10px 12px;font-size:14px}.daynav input{flex:1;min-width:0;margin:0;text-align:center}
.ck{display:flex;align-items:center;padding:4px}.ck input{width:26px;height:26px;accent-color:var(--pri)}
.selbar{display:flex;gap:8px;margin-bottom:6px}.selbar .btn{flex:1;padding:10px 12px;font-size:14px}.selbar .btn:disabled{opacity:.45}
.toolbar-grp{display:flex;gap:6px;flex-wrap:wrap}
</style>
</head>
<body data-tab="meds">
<div id="toast" role="status"></div>
<header><h1>صرف الأدوية</h1><div style="display:flex;gap:8px;align-items:center;flex-wrap:wrap"><span class="pill">اليوم: <span id="cnt">0</span></span><button class="pill" id="theme" style="border:0;color:#fff">🌙 ليلي</button><button class="pill" id="fs" style="border:0;color:#fff">ملء الشاشة</button></div></header>

<main>
<section id="s-pat">
 <h2><span>بيانات المريض</span></h2>
 <div class="banner" id="banner"><span id="bannerTxt"></span><button class="btn sec" style="padding:6px 12px" id="cancelEdit">إلغاء</button></div>
 <div class="two">
  <div><p class="lbl">اسم المريض</p><input class="field" id="pName" list="names" placeholder="اكتب أو اختر اسم المريض" autocomplete="off"><datalist id="names"></datalist></div>
  <div><p class="lbl">التشخيص</p><input class="field" id="diag" placeholder="التشخيص (اختياري)" autocomplete="off"></div>
 </div>
</section>

<section id="s-inv">
 <h2><span>الأدوية الحالية</span></h2>
 <div id="items"></div>
 <div class="total"><span>المجموع</span><span><span id="total">0</span> د.ع</span></div>
 <div class="actions"><button class="btn" id="saveBtn">حفظ السجل</button></div>
</section>

<section id="s-meds">
 <h2><span>الأدوية السريعة</span></h2>
 <div class="grid" id="quick"></div>
 <div style="display:flex;justify-content:center;gap:18px"><button class="lnk" id="editQ">تعديل الأزرار</button><button class="lnk" id="resetQ">استعادة الافتراضي</button></div>
 <details><summary>إضافة زر دواء جديد</summary>
  <div class="row"><input class="field" id="nqName" placeholder="اسم الدواء" style="flex:2 1 160px"><input class="field" id="nqPrice" type="number" inputmode="numeric" placeholder="السعر" style="flex:1 1 90px"><button class="btn" id="nqAdd">إضافة</button></div>
 </details>
 <details><summary>إضافة دواء مرة واحدة</summary>
  <div class="row"><input class="field" id="mName" placeholder="اسم الدواء" style="flex:2 1 160px"><input class="field" id="mPrice" type="number" inputmode="numeric" placeholder="السعر" style="flex:1 1 80px"><input class="field" id="mQty" type="number" inputmode="numeric" value="1" min="1" style="flex:0 0 70px"><button class="btn" id="mAdd">إضافة للفاتورة</button></div>
 </details>
</section>

<section id="s-pts">
 <h2>
  <span>سجل المرضى اليومي</span>
  <span class="toolbar-grp">
   <button class="btn sec" id="printAll" style="padding:8px 12px;font-size:14px">طباعة PDF</button>
   <button class="btn sec" id="export" style="padding:8px 12px;font-size:14px">Word</button>
   <button class="btn sec" id="backupJson" style="padding:8px 12px;font-size:14px">نسخ JSON</button>
   <button class="btn sec" id="restoreJsonBtn" style="padding:8px 12px;font-size:14px">استعادة JSON</button>
   <input type="file" id="restoreJsonFile" accept=".json,application/json" style="display:none">
  </span>
 </h2>
 <div class="daynav" id="daynav"><button class="btn sec" id="dPrev">اليوم السابق</button><input class="field" id="pd" type="date"><button class="btn sec" id="dNext">اليوم التالي</button></div>
 <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:10px"><b id="dayInfo" style="color:var(--pri-d)"></b><span><button class="lnk" id="dAll">عرض كل المرضى</button><button class="lnk" id="dToday">العودة إلى اليوم</button></span></div>
 <input class="field" id="ps" type="search" placeholder="ابحث باسم المريض...">
 <div class="selbar"><button class="btn sec" id="selAll">تحديد الكل</button><button class="btn" id="printSel" disabled>طباعة المحدَّدين (0)</button></div>
 <div id="pts"></div>
 <div style="text-align:center;margin-top:12px"><button class="lnk" id="resetAll">حذف سجلات هذا اليوم</button></div>
</section>
</main>

<nav>
 <button data-t="meds" class="on"><i>💊</i>الرئيسية</button>
 <button data-t="pts"><i>👥</i>المرضى</button>
</nav>
<div id="printArea"></div>

<script>
const $=id=>document.getElementById(id);
const esc=s=>String(s).replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
const fmt=n=>Number(n).toLocaleString('en-US');
const load=(k,d)=>{try{return JSON.parse(localStorage.getItem(k))||d}catch(e){return d}};
const store=(k,v)=>{try{localStorage.setItem(k,JSON.stringify(v))}catch(e){}};
const KQ='pharmacy_quick_meds',KR='pharmacy_records_en_v3',KT='pharmacy_theme';
const DEF=[{name:"Paracetamol 500mg",price:1500},{name:"Amoxicillin 500mg",price:4000},{name:"Ibuprofen 400mg",price:2500},{name:"Omeprazole 20mg",price:3500},{name:"Vitamin C Effervescent",price:5000},{name:"Cough Syrup",price:3000}];
const iso=d=>new Date(d.getTime()-d.getTimezoneOffset()*60000).toISOString().slice(0,10);
let quick=load(KQ,DEF),items=[],recs=load(KR,[]),editing=null,showAll=false,viewDate=iso(new Date());
if(recs.some(r=>!r.date)){recs.forEach(r=>{if(!r.date)r.date=iso(new Date())});store(KR,recs)}
const dayList=()=>recs.map((r,i)=>({r,i})).filter(o=>showAll||o.r.date===viewDate);

function toast(m){const t=$('toast');t.textContent=m;t.classList.add('show');clearTimeout(toast.h);toast.h=setTimeout(()=>t.classList.remove('show'),2200)}
function tab(t){document.body.dataset.tab=t;document.querySelectorAll('nav button').forEach(b=>b.classList.toggle('on',b.dataset.t===t));window.scrollTo(0,0)}
document.querySelector('nav').onclick=e=>{const b=e.target.closest('button');if(b)tab(b.dataset.t)};

function renderQuick(){
 const box=$('quick');
 const list=quick.map((m,i)=>({m,i}));
 box.innerHTML=list.length?list.map(o=>`<div style="position:relative"><button class="tile c${o.i%6}" data-add="${o.i}">${esc(o.m.name)}<small>${fmt(o.m.price)} د.ع</small></button><span class="x" data-del="${o.i}" role="button" aria-label="حذف">×</span></div>`).join(''):`<div class="empty" style="grid-column:1/-1">لا توجد أزرار أدوية. أضف زرًا جديدًا من الأسفل.</div>`;
 box.querySelectorAll('.x').forEach(x=>x.style.cssText='position:absolute;top:5px;left:5px;width:26px;height:26px;border-radius:50%;background:var(--danger);color:#fff;text-align:center;line-height:26px;display:'+(box.classList.contains('editing')?'block':'none'));
}
$('editQ').onclick=()=>{const b=$('quick');b.classList.toggle('editing');$('editQ').textContent=b.classList.contains('editing')?'تم':'تعديل الأزرار';renderQuick()};
$('quick').onclick=e=>{
 const d=e.target.closest('[data-del]');
 if(d){const i=+d.dataset.del;if(confirm(`حذف "${quick[i].name}" من الأزرار السريعة؟`)){quick.splice(i,1);store(KQ,quick);renderQuick()}return}
 const a=e.target.closest('[data-add]');
 if(a){const m=quick[+a.dataset.add];addItem(m.name,m.price,1)}
};
$('resetQ').onclick=()=>{if(confirm('استعادة قائمة الأدوية الافتراضية؟')){quick=DEF.map(x=>({...x}));store(KQ,quick);renderQuick()}};
$('nqAdd').onclick=()=>{
 const n=$('nqName').value.trim(),p=parseFloat($('nqPrice').value);
 if(!n||!(p>0))return toast('أدخل اسم الدواء وسعرًا صحيحًا');
 quick.push({name:n,price:p});store(KQ,quick);renderQuick();$('nqName').value='';$('nqPrice').value='';toast('تمت إضافة الزر')
};
$('mAdd').onclick=()=>{
 const n=$('mName').value.trim(),p=parseFloat($('mPrice').value),q=parseInt($('mQty').value)||1;
 if(!n||!(p>0))return toast('أدخل اسم الدواء وسعرًا صحيحًا');
 addItem(n,p,q);$('mName').value='';$('mPrice').value='';$('mQty').value=1
};

function addItem(n,p,q){
 const e=items.find(i=>i.name===n&&i.price===p);
 let cur;if(e){e.qty+=q;cur=e.qty}else{items.push({name:n,price:p,qty:q});cur=q}
 renderInv();toast('أضيف: '+n+' — العدد: '+cur)
}
const sum=()=>items.reduce((s,i)=>s+i.price*i.qty,0);
function renderInv(){
 const box=$('items');
 box.innerHTML=items.length?items.map((it,i)=>`<div class="item"><b>${esc(it.name)}</b><span class="line-total">${fmt(it.price*it.qty)}</span><span class="sub">${fmt(it.price)} × ${it.qty}</span><span style="display:flex;gap:8px;align-items:center"><span class="step"><button data-m="${i}" aria-label="أنقص">−</button><span>${it.qty}</span><button data-p="${i}" aria-label="زِد">+</button></span><button class="rm" data-r="${i}">حذف</button></span></div>`).join(''):`<div class="empty">الفاتورة فارغة. اختر دواءً من تبويب الأدوية.</div>`;
 const t=sum();
 $('total').textContent=fmt(t);
}
$('items').onclick=e=>{
 const b=e.target.closest('button');if(!b)return;
 const d=b.dataset;
 if(d.p!==undefined)items[+d.p].qty++;
 else if(d.m!==undefined){const it=items[+d.m];if(--it.qty<1)items.splice(+d.m,1)}
 else if(d.r!==undefined)items.splice(+d.r,1);
 renderInv()
};

const sel=new Set();let visibleRecs=[];
function updSel(){
 const n=recs.filter(r=>sel.has(r)).length;
 $('printSel').textContent='طباعة المحدَّدين ('+n+')';$('printSel').disabled=!n;
 $('selAll').textContent=(visibleRecs.length&&visibleRecs.every(r=>sel.has(r)))?'إلغاء تحديد الكل':'تحديد الكل';
}
function renderPts(){
 const f=$('ps').value.trim(),box=$('pts'),day=dayList();
 sel.forEach(r=>{if(!recs.includes(r))sel.delete(r)});
 $('cnt').textContent=recs.filter(r=>r.date===iso(new Date())).length;
 $('pd').value=viewDate;
 $('dayInfo').textContent=`${showAll?'كل الأيام — ':''}المرضى: ${day.length} · المجموع: ${fmt(day.reduce((t,o)=>t+o.r.total,0))} د.ع`;
 $('dToday').style.display=(showAll||viewDate===iso(new Date()))?'none':'';
 $('dAll').textContent=showAll?'عرض يوم محدد':'عرض كل المرضى';
 $('daynav').style.cssText=showAll?'opacity:.4;pointer-events:none':'';
 $('resetAll').textContent=showAll?'حذف كل سجلات المرضى':'حذف سجلات هذا اليوم';
 $('names').innerHTML=[...new Set(recs.map(r=>r.patient.trim()))].sort().map(n=>'<option value="'+esc(n)+'">').join('');
 if(!day.length){box.innerHTML=`<div class="empty">${showAll?'لا يوجد مرضى محفوظون بعد.':'لا يوجد مرضى محفوظون في هذا اليوم.'}</div>`;visibleRecs=[];updSel();return}
 const list=day.map((o,j)=>({...o,j})).filter(o=>o.r.patient.includes(f));
 visibleRecs=list.map(o=>o.r);
 box.innerHTML=list.length?list.map(o=>{const r=o.r,n=r.items.reduce((t,i)=>t+i.qty,0);return `<div class="pt"><label class="ck"><input type="checkbox" data-s="${o.i}" ${sel.has(o.r)?'checked':''} aria-label="تحديد"></label><div class="meta"><div class="nm">${o.j+1}. ${esc(r.patient)}</div><div class="sub">${showAll?r.date+' · ':''}${esc(r.diagnosis)} · ${n} قطعة · ${fmt(r.total)} د.ع</div></div><div class="bt"><button class="btn sec" data-e="${o.i}">تعديل</button><button class="btn dng" data-d="${o.i}">حذف</button></div></div>`}).join(''):`<div class="empty">لا نتائج لهذا الاسم.</div>`;
 updSel();
}
const shiftDay=n=>{const d=new Date(viewDate+'T00:00:00');d.setDate(d.getDate()+n);viewDate=iso(d);renderPts()};
$('dAll').onclick=()=>{showAll=!showAll;renderPts()};
$('dPrev').onclick=()=>shiftDay(-1);$('dNext').onclick=()=>shiftDay(1);
$('dToday').onclick=()=>{viewDate=iso(new Date());renderPts()};
$('pd').onchange=()=>{if($('pd').value){viewDate=$('pd').value;renderPts()}};
$('ps').oninput=renderPts;
$('pts').onclick=e=>{
 const b=e.target.closest('button');if(!b)return;
 if(b.dataset.e!==undefined){
  const i=+b.dataset.e,r=recs[i];editing=i;
  $('pName').value=r.patient;$('diag').value=r.diagnosis==='-'?'':r.diagnosis;
  items=r.items.map(x=>({...x}));renderInv();
  $('banner').style.display='flex';$('bannerTxt').textContent='تعديل: '+r.patient;$('saveBtn').textContent='حفظ التعديلات';tab('meds')
 }else if(b.dataset.d!==undefined){
  const i=+b.dataset.d;
  if(confirm(`حذف سجل "${recs[i].patient}"؟`)){recs.splice(i,1);store(KR,recs);if(editing===i)endEdit();else if(editing!==null&&editing>i)editing--;renderPts();toast('تم حذف السجل')}
 }
};
$('pName').onchange=()=>{
 const n=$('pName').value.trim().toLowerCase();if(!n||$('diag').value.trim())return;
 const r=[...recs].reverse().find(x=>x.patient.trim().toLowerCase()===n&&x.diagnosis&&x.diagnosis!=='-');
 if(r)$('diag').value=r.diagnosis
};
function endEdit(){editing=null;$('banner').style.display='none';$('saveBtn').textContent='حفظ السجل';clearInv()}
$('cancelEdit').onclick=endEdit;
function clearInv(){items=[];['pName','diag','mName','mPrice','nqName','nqPrice'].forEach(i=>$(i).value='');$('mQty').value=1;renderInv();window.scrollTo(0,0)}

$('saveBtn').onclick=()=>{
 const patient=$('pName').value.trim(),diagnosis=$('diag').value.trim()||'-';
 if(!patient){$('pName').focus();return toast('أدخل اسم المريض قبل الحفظ')}
 if(!items.length)return toast('الفاتورة فارغة');
 const rec={patient,diagnosis,date:(editing!==null&&recs[editing]&&recs[editing].date)||iso(new Date()),items:items.map(i=>({...i})),total:sum()};
 const norm=x=>x.replace(/\s+/g,' ').trim().toLowerCase();
 if(recs.some((r,i)=>i!==editing&&r.date===rec.date&&norm(r.patient)===norm(patient))){$('pName').focus();return toast('هذا المريض مسجّل مسبقًا في هذا اليوم. عدّل سجله من تبويب المرضى')}
 if(editing!==null&&recs[editing]){recs[editing]=rec;store(KR,recs);toast('تم تحديث: '+patient);endEdit()}
 else{recs.push(rec);viewDate=iso(new Date());store(KR,recs);toast('تم حفظ: '+patient);clearInv()}
 renderPts()
};
$('resetAll').onclick=()=>{
 if(confirm(showAll?'حذف كل سجلات المرضى في جميع الأيام؟ صدّر ملف JSON أو Word أولًا.':'حذف سجلات هذا اليوم ('+viewDate+')؟ صدّر ملف JSON أو Word أولًا.')){recs=showAll?[]:recs.filter(r=>r.date!==viewDate);store(KR,recs);editing=null;$('banner').style.display='none';$('saveBtn').textContent='حفظ السجل';renderPts()}
};

/* نسخ احتياطي واستعادة بصيغة JSON */
$('backupJson').onclick=()=>{
 const payload={
  app:'pharmacy-dispense',
  version:1,
  exportedAt:new Date().toISOString(),
  records:recs,
  quickMeds:quick,
  theme:document.documentElement.getAttribute('data-theme')||localStorage.getItem(KT)||'auto'
 };
 const blob=new Blob([JSON.stringify(payload,null,2)],{type:'application/json;charset=utf-8'});
 const url=URL.createObjectURL(blob);
 const a=document.createElement('a');
 a.href=url;
 a.download=`نسخة_احتياطية_الصيدلية_${iso(new Date())}.json`;
 document.body.appendChild(a);a.click();a.remove();
 setTimeout(()=>URL.revokeObjectURL(url),1000);
 toast('تم تصدير النسخة الاحتياطية JSON')
};

$('restoreJsonBtn').onclick=()=>$('restoreJsonFile').click();
$('restoreJsonFile').onchange=e=>{
 const file=e.target.files&&e.target.files[0];
 e.target.value='';
 if(!file)return;
 const reader=new FileReader();
 reader.onload=()=>{
  try{
   const parsed=JSON.parse(reader.result);
   const importedRecs=Array.isArray(parsed)?parsed:parsed.records;
   if(!Array.isArray(importedRecs))return toast('ملف JSON غير صالح للسجلات');
   const validRecs=importedRecs.filter(r=>r&&typeof r.patient==='string'&&Array.isArray(r.items)).map(r=>({
    patient:String(r.patient).trim(),
    diagnosis:r.diagnosis?String(r.diagnosis):'-',
    date:r.date||iso(new Date()),
    items:r.items.map(x=>({name:String(x.name||''),price:Number(x.price)||0,qty:Number(x.qty)||1})).filter(x=>x.name),
    total:Number.isFinite(Number(r.total))?Number(r.total):r.items.reduce((s,x)=>s+(Number(x.price)||0)*(Number(x.qty)||1),0)
   }));
   if(!confirm(`سيتم استبدال السجلات الحالية بـ (${validRecs.length}) سجل مريض من الملف. هل تريد المتابعة؟`))return;
   recs=validRecs;
   store(KR,recs);
   if(!Array.isArray(parsed)&&Array.isArray(parsed.quickMeds)&&parsed.quickMeds.length){
    quick=parsed.quickMeds.filter(m=>m&&m.name).map(m=>({name:String(m.name),price:Number(m.price)||0}));
    store(KQ,quick);
    renderQuick();
   }
   if(!Array.isArray(parsed)&&(parsed.theme==='dark'||parsed.theme==='light')){
    document.documentElement.setAttribute('data-theme',parsed.theme);
    try{localStorage.setItem(KT,parsed.theme)}catch(err){}
    paintTheme();
   }
   editing=null;$('banner').style.display='none';$('saveBtn').textContent='حفظ السجل';
   if(recs.length&&!recs.some(r=>r.date===viewDate))viewDate=recs[recs.length-1].date;
   renderPts();
   toast('تمت استعادة البيانات بنجاح')
  }catch(err){
   toast('تعذّر قراءة ملف JSON')
  }
 };
 reader.readAsText(file,'utf-8')
};

$('export').onclick=()=>{
 const day=dayList();if(!day.length)return toast('لا توجد سجلات في هذا اليوم');
 let all=0,rows='';
 day.forEach((o,i)=>{const r=o.r;
  all+=r.total;
  const meds=r.items.map(x=>`• ${esc(x.name)} (${x.qty} × ${fmt(x.price)})`).join('<br>');
  rows+=`<tr><td style="border:1px solid #333;padding:8px;text-align:center">${i+1}</td><td style="border:1px solid #333;padding:8px;font-weight:bold;text-align:right">${esc(r.patient)}${showAll?'<br><small>'+r.date+'</small>':''}</td><td style="border:1px solid #333;padding:8px;text-align:center">${esc(r.diagnosis)}</td><td style="border:1px solid #333;padding:8px;text-align:right;line-height:1.6">${meds}</td><td style="border:1px solid #333;padding:8px;text-align:center;font-weight:bold">${fmt(r.total)}</td></tr>`
 });
 const doc=`<html xmlns:o='urn:schemas-microsoft-com:office:office' xmlns:w='urn:schemas-microsoft-com:office:word' xmlns='http://www.w3.org/TR/REC-html40' dir='rtl'><head><meta charset='utf-8'><title>ملخص صرف ادوية الجناح الخاص</title><style>body{font-family:Arial,sans-serif;direction:rtl;text-align:right}table{width:100%;border-collapse:collapse;margin-top:15px;direction:rtl}th{background-color:#0277bd;color:white;border:1px solid #333;padding:10px;text-align:center}td{border:1px solid #333;padding:8px;vertical-align:top}</style></head><body><h1 style="text-align:center;color:#0277bd">ملخص صرف ادوية الجناح الخاص</h1><p style="text-align:center">التاريخ: ${showAll?'جميع الأيام':viewDate}</p><table dir="rtl"><thead><tr><th>#</th><th>اسم المريض</th><th>التشخيص</th><th>الأدوية المصروفة</th><th>المجموع (د.ع)</th></tr></thead><tbody>${rows}</tbody></table><h2 style="color:#d32f2f;margin-top:20px">المجموع الكلي لجميع المرضى: ${fmt(all)} د.ع</h2></body></html>`;
 const blob=new Blob(['\ufeff',doc],{type:'application/msword;charset=utf-8'});
 const a=document.createElement('a');a.href=URL.createObjectURL(blob);
 a.download=`ملخص_صرف_ادوية_الجناح_الخاص_${showAll?'كل_الايام':viewDate}.doc`;
 document.body.appendChild(a);a.click();a.remove()
};

$('fs').onclick=()=>{
 const d=document,e=d.documentElement,rf=e.requestFullscreen||e.webkitRequestFullscreen;
 if(d.fullscreenElement||d.webkitFullscreenElement){(d.exitFullscreen||d.webkitExitFullscreen).call(d);return}
 if(!rf)return toast('المتصفح لا يدعم ملء الشاشة');
 const r=rf.call(e);if(r&&r.catch)r.catch(()=>toast('تعذّر تفعيل ملء الشاشة'))
};
['fullscreenchange','webkitfullscreenchange'].forEach(ev=>document.addEventListener(ev,()=>{$('fs').textContent=(document.fullscreenElement||document.webkitFullscreenElement)?'إنهاء ملء الشاشة':'ملء الشاشة'}));

const isDark=()=>{const t=document.documentElement.getAttribute('data-theme');return t?t==='dark':matchMedia('(prefers-color-scheme:dark)').matches};
function paintTheme(){$('theme').textContent=isDark()?'☀️ نهاري':'🌙 ليلي'}
$('theme').onclick=()=>{const t=isDark()?'light':'dark';document.documentElement.setAttribute('data-theme',t);try{localStorage.setItem(KT,t)}catch(e){}paintTheme()};
paintTheme();

function doPrint(html){$('printArea').innerHTML='<div class="pa">'+html+'</div>';setTimeout(()=>window.print(),150)}
$('printAll').onclick=()=>{
 const day=dayList();if(!day.length)return toast('لا توجد سجلات في هذا اليوم');
 let all=0;
 const rows=day.map((o,i)=>{const r=o.r;all+=r.total;return `<tr><td style="text-align:center">${i+1}</td><td><b>${esc(r.patient)}</b>${showAll?'<br><small>'+r.date+'</small>':''}</td><td>${esc(r.diagnosis)}</td><td>${r.items.map(x=>`• ${esc(x.name)} (${x.qty} × ${fmt(x.price)})`).join('<br>')}</td><td style="text-align:center"><b>${fmt(r.total)}</b></td></tr>`}).join('');
 doPrint(`<h1>ملخص صرف ادوية الجناح الخاص</h1><p><b>التاريخ:</b> ${showAll?'جميع الأيام':viewDate}</p><table><thead><tr><th>#</th><th>المريض</th><th>التشخيص</th><th>الأدوية المصروفة</th><th>المجموع (د.ع)</th></tr></thead><tbody>${rows}</tbody></table><h2>المجموع الكلي لجميع المرضى: ${fmt(all)} د.ع</h2>`)
};

$('pts').onchange=e=>{
 const c=e.target.closest('[data-s]');if(!c)return;
 const r=recs[+c.dataset.s];if(!r)return;
 c.checked?sel.add(r):sel.delete(r);updSel()
};
$('selAll').onclick=()=>{
 const all=visibleRecs.length&&visibleRecs.every(r=>sel.has(r));
 visibleRecs.forEach(r=>all?sel.delete(r):sel.add(r));renderPts()
};
$('printSel').onclick=()=>{
 const ch=recs.filter(r=>sel.has(r));
 if(!ch.length)return toast('حدّد مريضًا واحدًا على الأقل');
 const dates=[...new Set(ch.map(r=>r.date))],multi=dates.length>1;let all=0;
 const rows=ch.map((r,i)=>{all+=r.total;return `<tr><td style="text-align:center">${i+1}</td><td><b>${esc(r.patient)}</b>${multi?'<br><small>'+r.date+'</small>':''}</td><td>${esc(r.diagnosis)}</td><td>${r.items.map(x=>`• ${esc(x.name)} (${x.qty} × ${fmt(x.price)})`).join('<br>')}</td><td style="text-align:center"><b>${fmt(r.total)}</b></td></tr>`}).join('');
 doPrint(`<h1>ملخص صرف ادوية المرضى المحددين</h1><p><b>التاريخ:</b> ${multi?'عدة أيام':dates[0]}</p><table><thead><tr><th>#</th><th>المريض</th><th>التشخيص</th><th>الأدوية المصروفة</th><th>المجموع (د.ع)</th></tr></thead><tbody>${rows}</tbody></table><h2>المجموع الكلي: ${fmt(all)} د.ع</h2>`)
};

/* تسجيل Service Worker لتطبيق PWA */
if('serviceWorker' in navigator){
 window.addEventListener('load',()=>{
  navigator.serviceWorker.register('./sw.js').catch(()=>{});
 });
}

renderQuick();renderInv();renderPts();
</script>
</body>
</html>
