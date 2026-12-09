<!DOCTYPE html>
<html lang="it">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<title>Lezione interattiva: il diagramma di manovra V-n</title>
<meta name="claude:search" content="Lezione interattiva in italiano sul diagramma di manovra V-n (meccanica del volo) in sette passi: teoria, grafico animato, curva di stallo, limiti di carico, VA, VC, VD, raffiche e inviluppo con punto trascinabile. Pensata per studenti di istituto tecnico aeronautico. Tema chiaro e scuro.">
<style>
:root{--bg:#f4f7fc;--p:#fff;--tx:#14213d;--mu:#52618a;--bd:#d3dcee;--ac:#0369a1;--ok:#059669;--wa:#b45309;--or:#ea580c;--rd:#dc2626;--st:#2563eb;--pu:#7c3aed;--pk:#db2777;--gr:#d9e1f1;--cv:#eef3fb;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media(prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#0b1220;--p:#131c31;--tx:#e6edf7;--mu:#93a4c3;--bd:#263353;--ac:#38bdf8;--ok:#34d399;--wa:#fbbf24;--or:#fb923c;--rd:#f43f5e;--st:#60a5fa;--pu:#a78bfa;--pk:#f472b6;--gr:#22304f;--cv:#0d1526}}
:root[data-theme="dark"]{--bg:#0b1220;--p:#131c31;--tx:#e6edf7;--mu:#93a4c3;--bd:#263353;--ac:#38bdf8;--ok:#34d399;--wa:#fbbf24;--or:#fb923c;--rd:#f43f5e;--st:#60a5fa;--pu:#a78bfa;--pk:#f472b6;--gr:#22304f;--cv:#0d1526}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--tx);font:16px/1.55 system-ui,Segoe UI,sans-serif}
.w{max-width:1200px;margin:auto;padding:14px 16px}
h1{font-size:clamp(1.3rem,3vw,1.9rem);margin:.2em 0}h1 span{color:var(--ac)}
.sub{color:var(--mu);margin:0 0 12px}
.g{display:grid;grid-template-columns:minmax(300px,430px) 1fr;gap:16px;align-items:start}
@media(max-width:860px){.g{grid-template-columns:1fr}}
.card{background:var(--p);border:1px solid var(--bd);border-radius:14px;padding:16px}
.num{color:var(--ac);font-size:.78rem;font-weight:700;text-transform:uppercase;letter-spacing:.06em}
h2{margin:.2em 0 .5em;font-size:1.25rem}
.use{border-left:4px solid var(--ac);background:color-mix(in srgb,var(--ac) 10%,transparent);padding:8px 12px;border-radius:8px;margin:.6em 0}
code{background:color-mix(in srgb,var(--ac) 14%,transparent);padding:1px 5px;border-radius:5px;font-size:.9em}
.fi{animation:fi .5s both}@keyframes fi{from{opacity:0;transform:translateY(8px)}}
label{display:flex;justify-content:space-between;color:var(--mu);font-size:.88rem;margin-top:8px}output{color:var(--tx);font-weight:700}
input[type=range]{width:100%;accent-color:var(--ac)}
.msg{margin-top:10px;padding:10px 12px;border:1px solid var(--bd);border-left:4px solid var(--ac);border-radius:10px;font-size:.92rem;transition:border-color .3s;min-height:3em}
nav{display:flex;gap:8px;align-items:center;flex-wrap:wrap;margin-top:12px}
button{font:inherit;cursor:pointer;border:1px solid var(--bd);background:var(--p);color:var(--tx);border-radius:10px;padding:8px 14px;transition:.2s}
button:hover{transform:translateY(-2px);border-color:var(--ac)}button.pr{background:var(--ac);color:var(--bg);border-color:var(--ac);font-weight:700}
.dots{display:flex;gap:6px;margin:10px 0 0}.dots button{width:14px;height:14px;padding:0;border-radius:50%}.dots button.on{background:var(--ac);border-color:var(--ac)}
svg{width:100%;height:auto;display:block}
g.l{opacity:0;transition:opacity .7s;pointer-events:none}g.l.on{opacity:.55}g.l.cur{opacity:1}
.cur circle.pk{animation:pl 1.6s ease-in-out infinite;transform-box:fill-box;transform-origin:center}
.halo{animation:pl 1.4s infinite;transform-box:fill-box;transform-origin:center}@keyframes pl{50%{transform:scale(1.5);opacity:.4}}
</style>
</head>
<body>
<div class="w">
<h1>Il diagramma di manovra <span>V-n</span>: lezione interattiva</h1>
<p class="sub">Sette passi: a ogni passo compare un nuovo elemento del grafico, con la teoria e a cosa serve. Usa i cursori e, nell’ultimo passo, trascina il punto bianco.</p>
<div class="g">
 <div class="card">
  <div id="tx"></div><div id="ctl"></div><div class="msg" id="msg"></div>
  <nav><button id="pv">◀ Indietro</button><button id="nx" class="pr">Avanti ▶</button><button id="pl">▶ Riproduci</button></nav>
  <div class="dots" id="dots"></div>
 </div>
 <div class="card">
  <svg id="sv" viewBox="0 0 640 420" role="img" aria-label="Diagramma V-n costruito passo dopo passo">
   <g id="g0"></g><g id="g3" class="l"></g><g id="g2" class="l"></g><g id="g7" class="l"></g><g id="g1" class="l"></g><g id="g5" class="l"></g><g id="g4" class="l"></g><g id="g6" class="l"></g><g id="gd"></g>
  </svg>
 </div>
</div>
</div>
<script>
"use strict";
/* Lezione V-n: velivolo leggero fisso (S = 16,2 m², CLmax = 1,6, categoria normale); varia solo il peso.
   Formule: stallo n=(V/Vs1)²; VA=Vs1·√n+; VC≥27,67·√(W/S) km/h; VD=1,40·VC; Δn=ρ0·Kg·Ude·V·a/(2·W/S). */
const $=s=>document.querySelector(s),nf=(x,d=1)=>x.toFixed(d).replace('.',','),lerp=(a,b,u)=>a+(b-a)*u;
const RHO=1.225,KT=.514444,G=9.80665,FT=.3048,S=16.2,CL=1.6,A=5,NP=3.8,NM=-1.52;
const ML=44,MT=26,PW=584,PH=360,XM=230,Y1=6.3,Y0=-2.8;           // assi fissi: così lo spostamento delle curve si vede
const X=V=>ML+V/XM*PW,Y=n=>MT+(Y1-n)/(Y1-Y0)*PH;
let W=1100,step=0,val={},op={V:85,n:1},R,timer=0,drag=0;

/* ---------- Fisica ---------- */
function calc(){
 const WS=W*G/S,Vs1=Math.sqrt(2*WS/(RHO*CL))/KT,VsN=Vs1/.75,VA=Vs1*Math.sqrt(NP),VAn=VsN*Math.sqrt(-NM);
 const VC=Math.max(27.67*Math.sqrt(W/S)/1.852,VA),VD=1.4*VC;
 const mu=2*(W/S)/(RHO*1.5*A),Kg=.88*mu/(5.3+mu),gk=U=>RHO*Kg*U*FT*KT*A/(2*WS);
 const b=Vs1*Vs1*gk(66),VB=Math.min((b+Math.sqrt(b*b+4*Vs1*Vs1))/2,VC),gB=gk(66)*VB,gC=gk(50)*VC,gD=gk(25)*VD;
 return R={Vs1,VsN,VA,VAn,VC,VD,VB,gB,gC,gD,gk,nU:1.5*NP,nUn:1.5*NM,pg:[[0,1],[VB,1+gB],[VC,1+gC],[VD,1+gD]],ng:[[0,1],[VB,1-gB],[VC,1-gC],[VD,1-gD]]};
}
function interp(P,V){for(let i=1;i<P.length;i++)if(V<=P[i][0]){const a=P[i-1],b=P[i];return lerp(a[1],b[1],(V-a[0])/((b[0]-a[0])||1))}return P[P.length-1][1]}
const stall=V=>(V/R.Vs1)**2,stallN=V=>-((V/R.VsN)**2);
const nlim=V=>V<=R.VC?NM:lerp(NM,0,(V-R.VC)/(R.VD-R.VC));
const topN=V=>{const s=stall(V);return Math.max(Math.min(s,NP),Math.min(s,interp(R.pg,V)))};
const botN=V=>{const s=stallN(V);return Math.min(Math.max(s,nlim(V)),Math.max(s,interp(R.ng,V)))};
function zone(V,n){
 if(n>R.nU||n<R.nUn)return['var(--rd)','Oltre il carico ultimo: rottura probabile.'];
 if(V>R.VD)return['var(--rd)','Oltre VD: fuori inviluppo, rischio di flutter.'];
 if(n>stall(V)||n<stallN(V))return['var(--pu)','Stallo: l’ala non può generare questo carico.'];
 if(n>topN(V)+1e-6||n<botN(V)-1e-6)return['var(--or)','Oltre il limite: deformazioni permanenti.'];
 if(V>R.VA)return['var(--wa)','Oltre VA: dentro l’inviluppo, ma niente comandi a fondo corsa.'];
 return['var(--ok)','Zona sicura: sotto VA lo stallo ti protegge.'];
}

/* ---------- Disegno del grafico (gruppi, uno per passo) ---------- */
const L=(x1,y1,x2,y2,c,e='')=>`<line x1="${x1}" y1="${y1}" x2="${x2}" y2="${y2}" stroke="${c}" ${e}/>`;
const T=(x,y,t,c,a='middle')=>`<text x="${x}" y="${y}" text-anchor="${a}" fill="${c}" font-size="11">${t}</text>`;
const Pt=a=>a.map((p,i)=>(i?'L':'M')+X(p[0]).toFixed(1)+' '+Y(p[1]).toFixed(1)).join('');
const arc=(f,Vm)=>{const a=[];for(let i=0;i<=40;i++){const V=Vm*i/40;a.push([V,f(V)])}return a};
const Ci=(x,y,r,c,k='')=>`<circle ${k} cx="${x}" cy="${y}" r="${r}" fill="${c}" stroke="var(--cv)" stroke-width="1.5"/>`;
function drawChart(){
 const r=calc();let s=`<rect width="640" height="420" rx="10" fill="var(--cv)"/>`;
 for(let n=-2;n<=6;n++)s+=L(ML,Y(n),ML+PW,Y(n),n?'var(--gr)':'var(--mu)')+T(ML-6,Y(n)+4,n,'var(--mu)','end');
 for(let v=0;v<=XM;v+=50)s+=L(X(v),MT,X(v),MT+PH,'var(--gr)')+T(X(v),MT+PH+14,v,'var(--mu)');
 s+=T(ML+PW/2,414,'Velocità equivalente EAS [kt]','var(--mu)')+`<text transform="translate(12 ${MT+PH/2}) rotate(-90)" text-anchor="middle" fill="var(--mu)" font-size="11">Fattore di carico n [g]</text>`;
 $('#g0').innerHTML=s;
 $('#g1').innerHTML=L(ML,Y(1),ML+PW,Y(1),'var(--mu)','stroke-width="1.5" stroke-dasharray="4 4"')+T(ML+PW-4,Y(1)-5,'n = 1: volo livellato','var(--mu)','end');
 const Vp=r.Vs1*Math.sqrt(Y1),Vn=r.VsN*Math.sqrt(-Y0),ap=Pt(arc(stall,Vp)),an=Pt(arc(stallN,Vn));
 $('#g2').innerHTML=`<path d="${ap}L${X(Vp)} ${Y(Y1)}L${X(0)} ${Y(Y1)}Z" fill="var(--pu)" fill-opacity=".16"/><path d="${an}L${X(Vn)} ${Y(Y0)}L${X(0)} ${Y(Y0)}Z" fill="var(--pu)" fill-opacity=".16"/><path d="${ap}" fill="none" stroke="var(--st)" stroke-width="2.6"/><path d="${an}" fill="none" stroke="var(--st)" stroke-width="2.6"/>`+
  L(X(r.Vs1),Y(1),X(r.Vs1),MT+PH,'var(--st)','stroke-dasharray="3 4"')+Ci(X(r.Vs1),Y(1),5,'var(--st)','class="pk"')+T(X(r.Vs1),MT+PH-6,'Vs1 '+nf(r.Vs1,0),'var(--st)')+T(X(14),Y(5.5),'STALLO','var(--pu)','start');
 const bd=(a,b,c)=>`<rect x="${ML}" y="${Y(Math.max(a,b))}" width="${PW}" height="${Math.abs(Y(a)-Y(b))}" fill="${c}" fill-opacity=".14"/>`;
 $('#g3').innerHTML=bd(Y1,r.nU,'var(--rd)')+bd(r.nU,NP,'var(--or)')+bd(Y0,r.nUn,'var(--rd)')+bd(r.nUn,NM,'var(--or)')+
  [[NP,'var(--or)','limite +3,8'],[NM,'var(--or)','limite −1,52'],[r.nU,'var(--rd)','ultimo +5,7'],[r.nUn,'var(--rd)','ultimo −2,28']].map(([n,c,t])=>L(ML,Y(n),ML+PW,Y(n),c,'stroke-width="1.8" stroke-dasharray="7 4"')+T(ML+PW-4,Y(n)-4,t,c,'end')).join('');
 $('#g4').innerHTML=L(X(r.VA),Y(NP),X(r.VA),MT+PH,'var(--ac)','stroke-dasharray="3 4"')+Ci(X(r.VA),Y(NP),6,'var(--ac)','class="pk"')+Ci(X(r.VAn),Y(NM),6,'var(--ac)','class="pk"')+T(X(r.VA),MT+PH-6,'VA '+nf(r.VA,0),'var(--ac)')+T(X(r.VA)-10,Y(NP)-8,'A','var(--ac)');
 $('#g5').innerHTML=L(X(r.VC),MT,X(r.VC),MT+PH,'var(--ok)','stroke-width="1.8" stroke-dasharray="3 4"')+L(X(r.VD),MT,X(r.VD),MT+PH,'var(--rd)','stroke-width="2.4"')+T(X(r.VC),MT+12,'VC '+nf(r.VC,0),'var(--ok)')+T(X(r.VD),MT+12,'VD '+nf(r.VD,0),'var(--rd)');
 $('#g6').innerHTML=[['B',r.VB,r.gB,'var(--pu)'],['C',r.VC,r.gC,'var(--ac)'],['D',r.VD,r.gD,'var(--pk)']].map(([k,V,g,c])=>[1,-1].map(sg=>L(X(0),Y(1),X(V),Y(1+sg*g),c,'stroke-width="1.6" stroke-dasharray="6 4"')+Ci(X(V),Y(1+sg*g),5,c,'class="pk"')).join('')+T(X(V)+7,Y(1+g)-6,k,c)).join('');
 const Vs=[];for(let i=0;i<=200;i++)Vs.push(r.VD*i/200);[r.VA,r.VAn,r.VB,r.VC].forEach(v=>Vs.push(v));Vs.sort((a,b)=>a-b);
 $('#g7').innerHTML=`<path d="${Pt(Vs.map(V=>[V,topN(V)]))}${Pt(Vs.map(V=>[V,botN(V)]).reverse()).replace('M','L')}Z" fill="var(--ok)" fill-opacity=".22" stroke="var(--ok)" stroke-width="2.6" stroke-linejoin="round"/>`+T(X(r.VC*.5),Y(1.9),'INVILUPPO DI VOLO','var(--ok)');
}

/* ---------- Passi della lezione ---------- */
const ST=[
{t:'Gli assi: velocità e fattore di carico',u:'Ogni punto del grafico è una condizione di volo: dice a che velocità vola l’aereo e quanto carico stanno sopportando le ali in quell’istante.',
 h:'In orizzontale c’è la velocità (EAS, in nodi); in verticale il <b>fattore di carico</b> <code>n = L/W</code>, cioè portanza divisa per peso. In volo livellato <code>n = 1</code> (“1 g”); con <code>n = 3</code> la struttura sostiene il triplo del peso. In virata coordinata <code>n = 1/cos φ</code>: prova a inclinare l’aereo.',
 c:()=>({l:'Inclinazione φ',min:0,max:75,s:1,v:45,u:'°'})},
{t:'La curva di stallo',u:'È il confine aerodinamico: sopra la curva l’ala non riesce a produrre abbastanza portanza, quindi quel punto non si può raggiungere.',
 h:'<code>n = ρ₀·V²·S·CLmax/(2W) = (V/Vs1)²</code>: il carico massimo cresce con il quadrato della velocità. <b>Vs1</b> è la velocità di stallo a n = 1. Sotto lo zero c’è la curva speculare (stallo a portanza negativa, in volo rovescio). Più l’aereo pesa, più velocità serve per sostenerlo.',
 c:()=>({l:'Peso W',min:700,max:1500,s:10,v:W,u:' kg'})},
{t:'Limite e carico ultimo',u:'Sono i confini strutturali: dicono quanto carico può sopportare la struttura, indipendentemente dall’aerodinamica.',
 h:'Il <b>fattore di carico limite</b> (categoria normale: <code>n+ = 3,8</code>, <code>n− = −1,52</code>) è il massimo atteso in servizio: la struttura lo regge senza deformazioni permanenti. Il <b>fattore ultimo</b> vale <code>1,5 × limite</code>: oltre, la struttura cede. Fascia arancione: danni permanenti. Fascia rossa: rottura.'},
{t:'VA: la velocità di manovra',u:'VA è la velocità sotto cui l’aereo stalla prima di danneggiarsi. Il punto A è dove stallo e limite strutturale coincidono.',
 h:'La curva di stallo incontra la linea <code>n+</code> nel punto A, a <code>VA = Vs1·√n+</code>. Sotto VA, anche tirando la barra a fondo, l’ala stalla prima di superare il limite. Sopra VA un comando brusco può superarlo. Muovi la velocità e guarda il carico massimo che l’ala potrebbe produrre.',
 c:r=>({l:'Velocità EAS',min:Math.round(r.Vs1),max:Math.round(r.VC),s:1,v:Math.round(r.VA*.85),u:' kt'})},
{t:'VC e VD: dove finisce il diagramma',u:'Chiudono il diagramma a destra: indicano fino a quale velocità vale il progetto strutturale.',
 h:'<b>VC</b> è la velocità di crociera di progetto: <code>VC ≥ 27,67·√(W/S)</code> km/h. <b>VD</b> è la massima in picchiata: <code>VD = 1,40·VC</code> (categoria normale). A destra di VD non c’è garanzia (flutter). Tra VC e VD il limite negativo si riduce fino a 0.',
 c:r=>({l:'Velocità EAS',min:Math.round(r.Vs1),max:Math.round(r.VD*1.1),s:1,v:Math.round(r.VC),u:' kt'})},
{t:'Le raffiche',u:'Mostrano il carico extra provocato dall’aria turbolenta: può superare quello delle manovre e comandare il progetto.',
 h:'Una folata verticale <i>Ude</i> cambia l’angolo d’attacco: <code>Δn = ρ₀·Kg·Ude·V·a/(2·W/S)</code>, quindi <code>n = 1 ± Δn</code>. Le raffiche di progetto sono 66 ft/s a VB, 50 ft/s a VC e 25 ft/s a VD; le rette partono da n = 1 e crescono con la velocità. Prova a variare la raffica a VC.',
 c:()=>({l:'Raffica Ude a VC',min:0,max:66,s:1,v:50,u:' ft/s'})},
{t:'L’inviluppo di volo',u:'È il risultato finale: l’area verde è dove l’aereo può trovarsi in sicurezza. Fuori servono manovre o raffiche non previste.',
 h:'L’<b>inviluppo combinato</b> prende, per ogni velocità, il carico più gravoso tra manovra e raffica. Trascina il punto bianco nel grafico e osserva in che zona finisce: sicura, oltre VA, stallo, oltre il limite o oltre il carico ultimo.'}];
const GR=['g1','g2','g3','g4','g5','g6','g7'];

function drawDyn(){
 const r=R,v=val[step];let s='',m='',col='var(--ac)';
 if(step==0){const n=1/Math.cos(v*Math.PI/180);s=L(ML,Y(n),ML+PW,Y(n),col,'stroke-width="2"')+Ci(ML,Y(n),7,col)+T(ML+12,Y(n)-7,'n = '+nf(n,2),col,'start');
  m=`φ = ${v}° → n = 1/cos φ = <b>${nf(n,2)} g</b>. ${v>=60?'Da 60° in su la struttura sostiene almeno il doppio del peso.':'A 60° di inclinazione n vale già 2.'}`}
 else if(step==1)m=`Peso ${W} kg → Vs1 = <b>${nf(r.Vs1,0)} kt</b>, VA = ${nf(r.VA,0)} kt. Più peso: la curva si sposta a destra e si stalla a velocità maggiore.`;
 else if(step==2)m=`Limite +3,8 g → ultimo ${nf(r.nU,1)} g. La fascia arancione è il margine di sicurezza tra “limite” e “rottura”.`;
 else if(step==3){const ns=(v/r.Vs1)**2,ok=ns<=NP;col=ok?'var(--ok)':ns<=r.nU?'var(--or)':'var(--rd)';
  s=L(X(v),Y(0),X(v),Y(Math.min(ns,Y1)),col,'stroke-width="2" stroke-dasharray="4 3"')+Ci(X(v),Y(Math.min(ns,Y1)),7,col);
  m=ok?`A ${v} kt l’ala può dare al massimo <b>n = ${nf(ns,2)}</b> prima di stallare: sotto il limite 3,8. Sei sotto VA, lo stallo ti protegge.`:`A ${v} kt, tirando a fondo, l’ala potrebbe dare n = ${nf(ns,1)}: <b>oltre il limite 3,8</b>. Sei sopra VA: evita comandi a fondo corsa.`}
 else if(step==4){col=v<=r.VC?'var(--ok)':v<=r.VD?'var(--wa)':'var(--rd)';s=L(X(v),MT,X(v),MT+PH,col,'stroke-width="2.4"')+T(X(v),MT+PH-22,nf(v,0)+' kt',col);
  m=v<=r.VC?`${v} kt: sei in crociera, dentro il progetto.`:v<=r.VD?`${v} kt: zona di picchiata tra VC e VD. Solo aria calma e comandi dolci.`:`${v} kt: <b>oltre VD</b>. Fuori dal diagramma, con rischio di flutter e collasso.`}
 else if(step==5){const d=r.gk(v)*r.VC;col=1+d>NP?'var(--or)':'var(--ok)';
  s=L(X(r.VC),Y(1),X(r.VC),Y(1+d),col,'stroke-width="3"')+L(X(r.VC),Y(1),X(r.VC),Y(1-d),col,'stroke-width="3"')+Ci(X(r.VC),Y(1+d),6,col)+Ci(X(r.VC),Y(1-d),6,col);
  m=`Ude = ${v} ft/s a VC (${nf(r.VC,0)} kt): Δn = ${nf(d,2)} → n = <b>${nf(1+d,2)}</b> / <b>${nf(1-d,2)}</b>. ${1+d>NP?'Supera il limite di manovra 3,8: qui la raffica comanda il progetto.':'Resta entro il limite di manovra.'}`}
 else{const z=zone(op.V,op.n);col=z[0];
  s=`<circle class="halo" cx="${X(op.V)}" cy="${Y(op.n)}" r="12" fill="${col}" opacity=".3"/>`+Ci(X(op.V),Y(op.n),8,col).replace('var(--cv)','#fff')+`<circle id="op" cx="${X(op.V)}" cy="${Y(op.n)}" r="20" fill="transparent" style="cursor:grab;touch-action:none"/>`;
  m=`<b>${z[1]}</b><br>V = ${nf(op.V,0)} kt, n = ${nf(op.n,2)} g`}
 $('#gd').innerHTML=s;$('#msg').innerHTML=m;$('#msg').style.borderLeftColor=col;
 const o=$('#co');if(o){const c=ST[step].c(r);o.textContent=nf(+$('#cs').value,0)+c.u}
}
function go(i){
 step=Math.max(0,Math.min(6,i));const s=ST[step];calc();
 $('#tx').innerHTML=`<div class="fi"><div class="num">Passo ${step+1} di 7</div><h2>${s.t}</h2><div class="use"><b>A cosa serve.</b> ${s.u}</div><p>${s.h}</p></div>`;
 if(s.c){const c=s.c(R);if(val[step]==null)val[step]=c.v;
  $('#ctl').innerHTML=`<label>${c.l}<output id="co"></output></label><input type="range" id="cs" min="${c.min}" max="${c.max}" step="${c.s}" value="${val[step]}">`;
  $('#cs').oninput=e=>{val[step]=+e.target.value;if(step==1){W=val[1];val[3]=val[4]=null;drawChart()}drawDyn()}}
 else $('#ctl').innerHTML='';
 GR.forEach((g,j)=>{const e=$('#'+g);e.classList.toggle('on',j<=step);e.classList.toggle('cur',j==step)});
 [...$('#dots').children].forEach((b,j)=>b.classList.toggle('on',j==step));
 drawDyn();
}
/* ---------- Interazione ---------- */
$('#dots').innerHTML=ST.map((s,i)=>`<button aria-label="Passo ${i+1}" data-i="${i}"></button>`).join('');
$('#dots').onclick=e=>{const b=e.target.closest('button');if(b){stop();go(+b.dataset.i)}};
$('#pv').onclick=()=>{stop();go(step-1)};$('#nx').onclick=()=>{stop();go(step+1)};
function stop(){clearInterval(timer);timer=0;$('#pl').textContent='▶ Riproduci'}
$('#pl').onclick=()=>{if(timer){stop();return}$('#pl').textContent='⏸ Pausa';if(step>=6)go(0);timer=setInterval(()=>{if(step>=6)stop();else go(step+1)},7000)};
const sv=$('#sv');
function toData(e){const q=sv.createSVGPoint();q.x=e.clientX;q.y=e.clientY;const p=q.matrixTransform(sv.getScreenCTM().inverse());
 return{V:Math.min(XM,Math.max(0,(p.x-ML)/PW*XM)),n:Math.min(Y1,Math.max(Y0,Y1-(p.y-MT)/PH*(Y1-Y0)))}}
sv.addEventListener('pointerdown',e=>{if(e.target.id==='op'){drag=1;stop();e.preventDefault()}});
addEventListener('pointermove',e=>{if(drag){op=toData(e);drawDyn()}});addEventListener('pointerup',()=>drag=0);
drawChart();go(0);
</script>
</body>
</html>
