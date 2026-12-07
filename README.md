# ocarlos-caetano.github.io

<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Obra Certa · Orçamento de obra</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:wght@600;700&family=Figtree:wght@400;500;600&display=swap" rel="stylesheet">
<style>
:root{
  --bg:#EEF2F0;--surface:#FFFFFF;--soft:#E3EAE6;--ink:#1D2B33;--mute:#5B6C74;--line:#D2DCD7;
  --brand:#1F5C7A;--brand-ink:#FFFFFF;--tape:#F2B632;--danger:#B3412F;
  box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px);
}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){
  --bg:#141C20;--surface:#1D282E;--soft:#26343B;--ink:#E8EEEC;--mute:#9DB0B8;--line:#33444C;--brand:#6BB6D6;--brand-ink:#0F1B20;--danger:#E9826F;}}
:root[data-theme="dark"]{
  --bg:#141C20;--surface:#1D282E;--soft:#26343B;--ink:#E8EEEC;--mute:#9DB0B8;--line:#33444C;--brand:#6BB6D6;--brand-ink:#0F1B20;--danger:#E9826F;}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.5 Figtree,system-ui,-apple-system,"Segoe UI",sans-serif}
h1,h2,.num{font-family:"Bricolage Grotesque",Figtree,system-ui,sans-serif}
.tape{height:14px;background:var(--tape);background-image:repeating-linear-gradient(90deg,rgba(0,0,0,.5) 0 1.5px,transparent 1.5px 12px),repeating-linear-gradient(90deg,rgba(0,0,0,.5) 0 1.5px,transparent 1.5px 60px);background-size:100% 6px,100% 11px;background-repeat:no-repeat;background-position:top,top}
.wrap{max-width:1080px;margin:0 auto;padding:24px 16px 110px}
header{display:grid;gap:14px;margin-bottom:22px}
h1{font-size:clamp(1.7rem,4vw,2.4rem);line-height:1.1;margin:0;letter-spacing:-.02em}
.brand{display:flex;align-items:center;gap:12px}.brand svg{width:46px;height:46px;flex:none}
.sub{margin:0;color:var(--mute);max-width:60ch}
.setup{display:grid;grid-template-columns:2fr 1fr 1fr 1fr;gap:12px;background:var(--surface);border:1px solid var(--line);border-radius:14px;padding:16px}
label{display:grid;gap:4px;font-size:.85rem;font-weight:600;color:var(--mute)}
input,select{font:inherit;color:var(--ink);background:var(--bg);border:1.5px solid var(--line);border-radius:10px;padding:10px 12px;min-height:44px;width:100%}
input:focus-visible,select:focus-visible,button:focus-visible{outline:3px solid var(--brand);outline-offset:1px}
.layout{display:grid;grid-template-columns:1fr 340px;gap:20px;align-items:start}
h2{font-size:1.15rem;margin:0 0 10px}
.chips{display:flex;flex-wrap:wrap;gap:8px;margin-bottom:16px}
.chip{border:1.5px solid var(--line);background:var(--surface);color:var(--ink);border-radius:999px;padding:8px 14px;min-height:40px;font:inherit;font-size:.9rem;cursor:pointer;display:inline-flex;align-items:center;gap:8px}
.chip:hover{border-color:var(--brand)}
.dot{width:10px;height:10px;border-radius:50%;background:var(--c,var(--mute));flex:none}
.item{background:var(--surface);border:1px solid var(--line);border-left:6px solid var(--c);border-radius:14px;padding:14px;margin-bottom:12px}
.top{display:grid;grid-template-columns:150px 1fr auto;gap:10px;margin-bottom:10px}
.fields{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.qty{display:grid;grid-template-columns:1fr 112px;gap:6px}
.foot{display:flex;flex-wrap:wrap;gap:6px 18px;margin-top:12px;padding-top:10px;border-top:1px dashed var(--line);font-size:.88rem;color:var(--mute)}
.foot b{color:var(--ink);font-weight:600}
.foot .t{margin-left:auto;color:var(--ink);font-size:1rem}
.x{border:0;background:transparent;color:var(--mute);width:44px;min-height:44px;border-radius:10px;font-size:1.3rem;cursor:pointer}
.x:hover{color:var(--danger);background:var(--soft)}
.empty{border:2px dashed var(--line);border-radius:14px;padding:28px 18px;text-align:center;color:var(--mute)}
aside{position:sticky;top:calc(16px + env(safe-area-inset-top,0px));background:var(--surface);border:1px solid var(--line);border-radius:14px;padding:18px}
.row{display:flex;justify-content:space-between;gap:10px;padding:7px 0;font-size:.95rem}
.row span:first-child{color:var(--mute)}
.total{margin:12px 0 4px;padding:14px;border-radius:12px;background:var(--brand);color:var(--brand-ink)}
.total small{display:block;opacity:.85}
.total .num{font-size:2rem;line-height:1.15}
.m2{font-size:.85rem;color:var(--mute);margin:0 0 14px}
.bars{display:grid;gap:10px;margin:16px 0}
.bar{display:grid;gap:4px;font-size:.88rem}
.bar div:first-child{display:flex;justify-content:space-between}
.track{height:8px;background:var(--soft);border-radius:6px;overflow:hidden}
.track i{display:block;height:100%;background:var(--c);border-radius:6px;transition:width .25s}
.btn{width:100%;min-height:46px;border-radius:10px;border:0;background:var(--tape);color:#1D2B33;font:600 1rem Figtree,sans-serif;cursor:pointer}
.btn.ghost{background:transparent;border:1.5px solid var(--line);color:var(--mute);margin-top:8px;min-height:42px;font-size:.9rem}
.mini{display:none}
.toast{position:fixed;left:50%;bottom:calc(88px + env(safe-area-inset-bottom,0px));transform:translateX(-50%);background:var(--ink);color:var(--bg);padding:10px 16px;border-radius:10px;font-size:.9rem;opacity:0;pointer-events:none;transition:opacity .2s}
.toast.on{opacity:1}
@media (max-width:860px){
  .layout{grid-template-columns:1fr}
  aside{position:static}
  .setup{grid-template-columns:1fr 1fr}.setup label:first-child{grid-column:1/-1}
  .top{grid-template-columns:1fr auto}.top input{grid-column:1/-1;grid-row:2}
  .fields{grid-template-columns:1fr}
  .mini{display:flex;position:fixed;left:0;right:0;bottom:0;justify-content:space-between;align-items:center;padding:12px 16px calc(12px + env(safe-area-inset-bottom,0px));background:var(--brand);color:var(--brand-ink);z-index:5}
  .mini .num{font-size:1.35rem}
}
@media (prefers-reduced-motion:reduce){.track i,.toast{transition:none}}
</style>
</head>
<body>
<div class="tape" aria-hidden="true"></div>
<div class="wrap">
  <header>
    <h1 class="brand"><svg viewBox="0 0 44 44" aria-hidden="true"><rect width="44" height="44" rx="11" fill="#F2B632"/><g fill="#1D2B33"><rect x="8" y="10" width="10" height="7" rx="1.5"/><rect x="20" y="10" width="16" height="7" rx="1.5"/><rect x="8" y="19" width="16" height="7" rx="1.5"/><rect x="26" y="19" width="10" height="7" rx="1.5"/><rect x="8" y="28" width="10" height="7" rx="1.5"/><rect x="20" y="28" width="16" height="7" rx="1.5"/></g></svg>Obra Certa</h1>
    <p class="sub">Monte o orçamento da sua obra: some mão de obra e material de cada serviço, acrescente imprevistos e margem, e veja o total e o custo por m².</p>
    <div class="setup">
      <label>Nome da obra<input id="name" placeholder="Ex.: Reforma da cozinha"></label>
      <label>Metragem (m²)<input id="area" type="number" inputmode="decimal" min="0" step="any" placeholder="0"></label>
      <label>Imprevistos (%)<input id="cont" type="number" inputmode="decimal" min="0" step="any"></label>
      <label>Margem / lucro (%)<input id="marg" type="number" inputmode="decimal" min="0" step="any"></label>
    </div>
  </header>

  <div class="layout">
    <main>
      <h2>Serviços</h2>
      <div class="chips" id="chips"></div>
      <div id="list"></div>
    </main>
    <aside aria-live="polite">
      <h2>Resumo</h2>
      <div class="row"><span>Mão de obra</span><b id="sL">R$ 0,00</b></div>
      <div class="row"><span>Material</span><b id="sM">R$ 0,00</b></div>
      <div class="row"><span>Subtotal</span><b id="sS">R$ 0,00</b></div>
      <div class="row"><span id="lC">Imprevistos</span><b id="sC">R$ 0,00</b></div>
      <div class="row"><span id="lG">Margem</span><b id="sG">R$ 0,00</b></div>
      <div class="total"><small>Total da obra</small><div class="num" id="sT">R$ 0,00</div></div>
      <p class="m2" id="sA"></p>
      <div class="bars" id="bars"></div>
      <button class="btn" id="copy">Copiar resumo</button>
      <button class="btn ghost" id="clear">Limpar tudo</button>
    </aside>
  </div>
</div>
<div class="mini"><span>Total da obra</span><span class="num" id="mT">R$ 0,00</span></div>
<div class="toast" id="toast" role="status"></div>

<script>
const PROS={pedreiro:['Pedreiro','#B8643A'],eletricista:['Eletricista','#C79A12'],pintor:['Pintor','#2F7F9E'],encanador:['Encanador','#3E8E6B'],outros:['Outros','#7A6FA8']};
const UNITS=['m²','m','ponto','un','dia','hora','verba'];
const PRESETS=[
 ['pedreiro','Alvenaria (levantar paredes)','m²'],['pedreiro','Reboco','m²'],['pedreiro','Assentamento de piso','m²'],
 ['eletricista','Pontos de tomada e luz','ponto'],['eletricista','Passagem de fiação','m'],
 ['pintor','Pintura de paredes','m²'],['pintor','Massa corrida e lixamento','m²'],
 ['encanador','Pontos hidráulicos','ponto'],['outros','Serviço personalizado','un']];
const KEY='orcamento-obra-v1';
let S={name:'',area:'',cont:10,marg:0,items:[]};
try{const r=localStorage.getItem(KEY);if(r)S=Object.assign(S,JSON.parse(r))}catch(e){}
const $=id=>document.getElementById(id);
const n=v=>parseFloat(String(v).replace(',','.'))||0;
const R=v=>v.toLocaleString('pt-BR',{style:'currency',currency:'BRL'});
const esc=s=>String(s).replace(/[&<>"]/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;'}[c]));
const save=()=>{try{localStorage.setItem(KEY,JSON.stringify(S))}catch(e){}};
const calc=i=>{const q=n(i.qty),L=(i.moMode==='total')?n(i.mo):q*n(i.mo),M=((i.matMode==='total')?n(i.mat):q*n(i.mat))*(1+n(i.loss)/100);return{L,M,T:L+M}};

function chips(){
  $('chips').innerHTML=PRESETS.map((p,k)=>`<button class="chip" data-p="${k}" style="--c:${PROS[p[0]][1]}"><span class="dot"></span>${esc(p[1])}</button>`).join('');
}
function add(k){
  const p=PRESETS[k];
  S.items.push({id:Date.now()+Math.random(),pro:p[0],desc:p[1]==='Serviço personalizado'?'':p[1],unit:p[2],qty:p[2]==='m²'&&n(S.area)>0?S.area:'',mo:'',mat:'',loss:p[2]==='m²'?10:0,moMode:'un',matMode:'total'});
  render();save();
  const f=document.querySelectorAll('.item');const last=f[f.length-1];if(last)last.querySelector('[data-f=qty]').focus();
}
function priceField(i,f,label){
  const m=i[f+'Mode']||'un';
  return `<label>${label}<div class="qty"><input data-f="${f}" type="number" inputmode="decimal" min="0" step="any" value="${esc(i[f])}" placeholder="R$ 0,00"><select data-f="${f}Mode" aria-label="Como cobra: ${label}"><option value="un" data-un${m==='un'?' selected':''}>por ${esc(i.unit)}</option><option value="total"${m==='total'?' selected':''}>valor total</option></select></div></label>`;
}
function itemHTML(i){
  const c=PROS[i.pro][1];
  return `<article class="item" data-id="${i.id}" style="--c:${c}">
  <div class="top">
    <select data-f="pro" aria-label="Profissional">${Object.entries(PROS).map(([k,v])=>`<option value="${k}"${k===i.pro?' selected':''}>${v[0]}</option>`).join('')}</select>
    <input data-f="desc" value="${esc(i.desc)}" placeholder="Descreva o serviço" aria-label="Descrição">
    <button class="x" data-del title="Remover serviço" aria-label="Remover serviço">×</button>
  </div>
  <div class="fields">
    <label class="qty-l">Quantidade<div class="qty"><input data-f="qty" type="number" inputmode="decimal" min="0" step="any" value="${esc(i.qty)}"><select data-f="unit" aria-label="Unidade">${UNITS.map(u=>`<option${u===i.unit?' selected':''}>${u}</option>`).join('')}</select></div></label>
    ${priceField(i,'mo','Mão de obra')}
    ${priceField(i,'mat','Material')}
    <label>Sobra de material (%)<input data-f="loss" type="number" inputmode="decimal" min="0" step="any" value="${esc(i.loss)}"></label>
  </div>
  <div class="foot"><span>Mão de obra <b data-o="L"></b></span><span>Material <b data-o="M"></b></span><span class="t">Total <b data-o="T"></b></span></div>
</article>`;
}
function render(){
  $('list').innerHTML=S.items.length?S.items.map(itemHTML).join(''):'<div class="empty">Nenhum serviço ainda. Toque em um dos botões acima para começar.</div>';
  totals();
}
function totals(){
  const by={};let L=0,M=0;
  S.items.forEach(i=>{const c=calc(i);L+=c.L;M+=c.M;by[i.pro]=(by[i.pro]||0)+c.T;
    const el=document.querySelector(`[data-id="${i.id}"]`);
    if(el){el.querySelector('[data-o=L]').textContent=R(c.L);el.querySelector('[data-o=M]').textContent=R(c.M);el.querySelector('[data-o=T]').textContent=R(c.T)}});
  const sub=L+M,C=sub*n(S.cont)/100,G=(sub+C)*n(S.marg)/100,T=sub+C+G,a=n(S.area);
  $('sL').textContent=R(L);$('sM').textContent=R(M);$('sS').textContent=R(sub);$('sC').textContent=R(C);$('sG').textContent=R(G);
  $('lC').textContent=`Imprevistos (${n(S.cont)}%)`;$('lG').textContent=`Margem (${n(S.marg)}%)`;
  $('sT').textContent=R(T);$('mT').textContent=R(T);
  $('sA').textContent=a>0?`Custo por m²: ${R(T/a)}`:'Informe a metragem para ver o custo por m².';
  $('bars').innerHTML=Object.keys(PROS).filter(k=>by[k]>0).map(k=>`<div class="bar" style="--c:${PROS[k][1]}"><div><span>${PROS[k][0]}</span><b>${R(by[k])}</b></div><div class="track"><i style="width:${sub?by[k]/sub*100:0}%"></i></div></div>`).join('');
  return{L,M,sub,C,G,T,by,a};
}
$('list').addEventListener('input',e=>{
  const el=e.target.closest('.item');if(!el)return;
  const it=S.items.find(i=>String(i.id)===el.dataset.id);it[e.target.dataset.f]=e.target.value;
  if(e.target.dataset.f==='pro')el.style.setProperty('--c',PROS[it.pro][1]);
  if(e.target.dataset.f==='unit')el.querySelectorAll('option[data-un]').forEach(o=>o.textContent='por '+it.unit);
  totals();save();
});
$('list').addEventListener('click',e=>{
  if(e.target.closest('[data-del]')){const id=e.target.closest('.item').dataset.id;S.items=S.items.filter(i=>String(i.id)!==id);render();save()}
});
$('chips').addEventListener('click',e=>{const b=e.target.closest('[data-p]');if(b)add(+b.dataset.p)});
[['name','name'],['area','area'],['cont','cont'],['marg','marg']].forEach(([id,k])=>{
  $(id).value=S[k];$(id).addEventListener('input',e=>{S[k]=e.target.value;totals();save()});
});
function toast(t){const el=$('toast');el.textContent=t;el.classList.add('on');setTimeout(()=>el.classList.remove('on'),1800)}
$('copy').onclick=()=>{
  const t=totals();
  let s=`ORÇAMENTO: ${S.name||'Obra sem nome'}\n`;if(t.a>0)s+=`Metragem: ${t.a} m²\n`;
  s+='\n'+S.items.map(i=>{const c=calc(i);return `- ${PROS[i.pro][0]} | ${i.desc||'Serviço'} | ${n(i.qty)} ${i.unit} | Mão de obra ${R(c.L)} | Material ${R(c.M)} | ${R(c.T)}`}).join('\n');
  s+=`\n\nMão de obra: ${R(t.L)}\nMaterial: ${R(t.M)}\nSubtotal: ${R(t.sub)}\nImprevistos (${n(S.cont)}%): ${R(t.C)}\nMargem (${n(S.marg)}%): ${R(t.G)}\nTOTAL: ${R(t.T)}`;
  if(t.a>0)s+=`\nCusto por m²: ${R(t.T/t.a)}`;
  const fb=()=>{const x=document.createElement('textarea');x.value=s;document.body.appendChild(x);x.select();try{document.execCommand('copy');toast('Resumo copiado')}catch(e){toast('Não foi possível copiar')}x.remove()};
  try{navigator.clipboard.writeText(s).then(()=>toast('Resumo copiado'),fb)}catch(e){fb()}
};
let armed=false;
$('clear').onclick=()=>{
  if(!armed){armed=true;$('clear').textContent='Toque de novo para confirmar';setTimeout(()=>{armed=false;$('clear').textContent='Limpar tudo'},3000);return}
  S={name:'',area:'',cont:10,marg:0,items:[]};['name','area','cont','marg'].forEach(k=>$(k).value=S[k]);
  armed=false;$('clear').textContent='Limpar tudo';render();save();
};
chips();render();
</script>
</body>
</html>
