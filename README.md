<!doctype html>
<html lang="es"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1"><title>Tracker 2027</title>
<style>
:root{--bg:#eef1f4;--card:#fff;--ink:#16222e;--mut:#566675;--line:#c3ced8;--acc:#0b6e8a;--on:#fff;color-scheme:light dark}
@media(prefers-color-scheme:dark){:root{--bg:#111a22;--card:#1b2731;--ink:#e8eef3;--mut:#a3b4c1;--line:#384a58;--acc:#54c6e2;--on:#08222b}}
*{box-sizing:border-box}body{margin:0 auto;max-width:720px;padding:16px;background:var(--bg);color:var(--ink);font:16px/1.45 system-ui,sans-serif}
h1{margin:0;font-size:1.7rem}h2{font-size:1.1rem;margin:22px 0 8px}p{color:var(--mut);margin:6px 0}
button,select,input{font:inherit;color:inherit;background:var(--card);border:1px solid var(--line);border-radius:6px;padding:8px}
button{cursor:pointer}button.on{background:var(--acc);color:var(--on);border-color:var(--acc)}button:disabled{opacity:.4}
.row{display:flex;gap:6px;flex-wrap:wrap;margin:8px 0}.item input{flex:1;min-width:180px}
.item{border-left:6px solid var(--line);padding-left:8px}.s1{border-color:#e6a21c}.s2{border-color:#2e9b60}
#dias{display:grid;grid-template-columns:repeat(7,1fr);gap:4px}#min{width:100%}
</style></head><body>
<h1>Plan 2027</h1><p>Conectar → programar → probar → aprobado. Un solo ítem en prueba a la vez.</p>
<div class="row" id="tri"></div><div class="row" id="mes"></div><p id="meta"></p>
<h2>Mínimo diario de racha</h2><input id="min" aria-label="Mínimo diario">
<h2 id="tit"></h2><div id="lista"></div><button id="add">Agregar entregable</button><p id="aviso"></p>
<h2>Racha del mes</h2><p id="racha"></p><div id="dias"></div>
<h2>Respaldo</h2><div class="row"><button id="exp">Exportar JSON</button><label>Importar JSON <input type="file" id="imp" accept=".json"></label></div><p id="estado"></p>
<script>
const N="Enero Febrero Marzo Abril Mayo Junio Julio Agosto Septiembre Octubre Noviembre Diciembre".split(" ");
const Q=["T1: arrancar sin sobrecargarte (viaje, empleo, clases).","T2: mudanza y rutina. Pocos proyectos nuevos.","T3: tramo de producción: productos, Lab y contenido.","T4: vender lo validado y cerrar el año."];
const D=[
"15 min: un boceto o un reto de Tinkercad (desde el 17)|CV actualizado y 8 postulaciones|4 prácticas CAD desde planos|2 shorts publicados|Calendario y presupuesto del año en una hoja",
"20 min: CAD o Arduino|Soporte magnético para botella: prototipo probado|2 ejercicios del Lab aprobados|4 shorts publicados|12 postulaciones o seguimientos",
"15 min: repasar apuntes|Horario de cursado y estudio armado|Soporte magnético validado (2 semanas de uso)|3 prácticas CAD|4 shorts publicados",
"15 min: una tarea chica del Lab o de la casa|Presupuesto de mudanza y colchón definido|Mudanza hecha, si hay sueldo fijo|1 ejercicio del Lab aprobado|2 shorts publicados",
"15 min: estudio o CAD|Taller armado y calibrado (0.4 y 0.6)|Producto 2: encastre o imán validado|4 prácticas CAD|Primer aporte de ahorro",
"20 min: estudio (parciales primero)|Parciales o trabajos del cuatrimestre entregados|Producto 3 validado|4 shorts publicados|Aporte de ahorro",
"20 min: CAD|2 productos validados|2 ejercicios del Lab aprobados|6 shorts publicados|Aporte de ahorro",
"25 min: Arduino|Producto 6 validado|2 ejercicios del Lab aprobados|Visitar 5 comercios con muestras|8 shorts y aporte de ahorro",
"25 min: CAD o Arduino|Producto 7 validado|2 ejercicios del Lab aprobados|5 prácticas CAD|8 shorts y aporte de ahorro",
"20 min: producir o publicar|Producto 8 validado|Catálogo B2B de 1 página|2 ejercicios del Lab aprobados|8 shorts y aporte de ahorro",
"15 min: estudio (finales primero)|Producto 9 validado|1 ejercicio del Lab aprobado|8 shorts publicados|Aporte de ahorro",
"15 min: ordenar o registrar|Producto 10 validado|Revisión del año y 3 metas 2028|4 shorts publicados|Aporte de ahorro"];
const K="tracker2027",E=["Pendiente","En prueba","Aprobado"],$=i=>document.getElementById(i);
const el=(t,p,...c)=>{const e=Object.assign(document.createElement(t),p);e.append(...c);return e};
let S={m:new Date().getFullYear()==2027?new Date().getMonth():0,meses:D.map(s=>{const[min,...i]=s.split("|");return{min,items:i.map(t=>({t,e:0})),dias:[]}})};
const ok=d=>d&&Array.isArray(d.meses)&&d.meses.length==12&&d.meses.every(x=>x&&Array.isArray(x.items)&&x.items.every(i=>i&&typeof i.t=="string")&&Array.isArray(x.dias))&&d.m>=0&&d.m<12&&Number.isInteger(d.m);
try{const d=JSON.parse(localStorage.getItem(K));if(ok(d))S=d}catch(e){}
function save(){try{localStorage.setItem(K,JSON.stringify(S));$("estado").textContent="Guardado en este navegador."}catch(e){$("estado").textContent="Acá no se puede guardar: exportá el JSON antes de cerrar."}}
function upd(){save();render()}
function btn(t,on,f){return el("button",{textContent:t,className:on?"on":"",onclick:f})}
function render(){
const m=S.m,q=Math.floor(m/3),M=S.meses[m];
$("tri").replaceChildren(...[0,1,2,3].map(i=>btn("T"+(i+1),i==q,()=>{S.m=i*3;upd()})));
$("mes").replaceChildren(...[0,1,2].map(i=>btn(N[q*3+i],q*3+i==m,()=>{S.m=q*3+i;upd()})));
$("meta").textContent=Q[q];$("min").value=M.min;
$("tit").textContent=`Entregables: ${M.items.filter(i=>i.e==2).length} de ${M.items.length} aprobados`;
$("lista").replaceChildren(...M.items.map((it,n)=>{
const s=el("select",{onchange:()=>{it.e=+s.value;upd()}},...E.map((x,v)=>el("option",{value:v},x)));s.value=it.e;s.setAttribute("aria-label","Estado");
const t=el("input",{value:it.t,onchange:()=>{it.t=t.value;save()}});
return el("div",{className:"row item s"+Number(it.e)},t,s,el("button",{textContent:"Borrar",onclick:()=>{M.items.splice(n,1);upd()}}))}));
$("add").disabled=M.items.length>=5;
$("aviso").textContent=M.items.filter(i=>i.e==1).length>1?"Hay más de uno en prueba: cerrá uno antes de abrir otro.":"";
let r=0,best=0;const total=new Date(2027,m+1,0).getDate();
$("dias").replaceChildren(...Array.from({length:total},(_,i)=>{const d=i+1,h=M.dias.includes(d);r=h?r+1:0;best=Math.max(best,r);return btn(d,h,()=>{M.dias=h?M.dias.filter(x=>x!=d):[...M.dias,d];upd()})}));
$("racha").textContent=`${M.dias.length} días cumplidos. Mejor racha: ${best}. Si cortás, retomás hoy.`}
$("min").onchange=e=>{S.meses[S.m].min=e.target.value;save()};
$("add").onclick=()=>{S.meses[S.m].items.push({t:"Nuevo entregable",e:0});upd()};
$("exp").onclick=()=>{const a=el("a",{href:URL.createObjectURL(new Blob([JSON.stringify(S,null,1)],{type:"application/json"})),download:"respaldo-2027.json"});document.body.append(a);a.click();a.remove()};
$("imp").onchange=async e=>{try{const d=JSON.parse(await e.target.files[0].text());if(!ok(d))throw 0;S=d;upd()}catch(x){$("estado").textContent="Ese archivo no es un respaldo válido."}e.target.value=""};
render();
</script></body></html>
