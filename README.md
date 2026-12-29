doctype html>
<html lang="fr">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Iltereu Business</title>
<meta name="claude:search" content="Maquette d’application mobile Iltereu Business pour simuler des dépôts et retraits vers des sites de paris en FCFA. On y compose un montant, consulte l’historique et estime des gains de parrainage.">
<link href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:wght@600;800&family=Figtree:wght@400;600&display=swap" rel="stylesheet">
<style>
:root{color-scheme:light;--bg:#f3f7f5;--card:#fff;--ink:#10251f;--soft:#5b7069;--brand:#0b5d4b;--on:#fff;--sun:#ffc233;--line:#d5e2dd;box-sizing:border-box;padding-top:env(safe-area-inset-top,0);padding-bottom:env(safe-area-inset-bottom,0)}
@media(prefers-color-scheme:dark){:root:not([data-theme=light]){color-scheme:dark;--bg:#0c1714;--card:#14241f;--ink:#e8f3ef;--soft:#94ada4;--brand:#2fa98a;--on:#04120e;--line:#27403793}}
:root[data-theme=dark]{color-scheme:dark;--bg:#0c1714;--card:#14241f;--ink:#e8f3ef;--soft:#94ada4;--brand:#2fa98a;--on:#04120e;--line:#27403793}
*{box-sizing:border-box}body{margin:0;background:var(--bg);color:var(--ink);font:13px/1.35 Figtree,system-ui,sans-serif}
main{max-width:460px;margin:auto;padding:0 16px 100px}
header{display:flex;justify-content:space-between;align-items:center;margin:0 -16px;padding:14px 16px;position:sticky;top:env(safe-area-inset-top,0px);z-index:5;background:#27418f;color:#fff}header button{background:#ffffff22;color:#fff;border-color:#ffffff44}
.row{display:flex;justify-content:space-between;align-items:center;gap:10px}.tag{display:inline-block;background:#ffc23333;border-radius:8px;padding:3px 9px;font-size:13px}
h1,h2,.big{font-family:"Bricolage Grotesque",system-ui,sans-serif;margin:0}h1{font-size:16px}h2{font-size:14px;margin:14px 0 6px}
p{margin:6px 0;color:var(--soft)}
button,input,select{font:inherit;color:inherit}
button{border:1px solid var(--line);background:var(--card);border-radius:10px;padding:8px;cursor:pointer}
button.on{background:var(--brand);color:var(--on);border-color:var(--brand)}
button:focus-visible,input:focus-visible{outline:3px solid var(--sun);outline-offset:2px}
.g{display:grid;gap:8px}.c2{grid-template-columns:1fr 1fr}.c3{grid-template-columns:repeat(3,1fr)}.c4{grid-template-columns:repeat(4,1fr)}
.ticket{background:var(--sun);color:#1d1600;border-radius:16px;margin:12px 0;padding:14px 20px;text-align:center;-webkit-mask:radial-gradient(circle 11px at 0 50%,#0000 98%,#000) left/51% 100% no-repeat,radial-gradient(circle 11px at 100% 50%,#0000 98%,#000) right/51% 100% no-repeat;mask:radial-gradient(circle 11px at 0 50%,#0000 98%,#000) left/51% 100% no-repeat,radial-gradient(circle 11px at 100% 50%,#0000 98%,#000) right/51% 100% no-repeat}
.big{font-size:30px;font-variant-numeric:tabular-nums}
.box{background:var(--card);border:1px solid var(--line);border-radius:14px;padding:14px;margin:10px 0}
input{width:100%;padding:11px;border-radius:10px;border:1px solid var(--line);background:var(--card)}
input[type=range]{padding:0;accent-color:var(--brand)}
.wide{width:100%;margin-top:10px;font-weight:600}
nav{position:fixed;left:0;right:0;bottom:0;background:var(--card);border-top:1px solid var(--line);padding:8px 8px calc(8px + env(safe-area-inset-bottom,0))}
nav div{max-width:460px;margin:auto}nav button{border:0;padding:8px 0;font-size:11px}
[hidden]{display:none!important}
#auth{max-width:460px;margin:auto;padding:48px 16px}#auth h1{font-size:21px}input:not([type=range]){font-size:16px}
.logo{display:flex;align-items:center;gap:8px}.logo svg{width:32px;height:32px;flex:none}
#intro{position:fixed;inset:0;z-index:20;display:flex;flex-direction:column;align-items:center;justify-content:center;background:radial-gradient(circle at 50% 40%,#4a6fd8,#1e2e6e 75%);animation:fin .5s 2.6s forwards}
#intro .nom{color:#f7f3e8;font:800 46px Figtree,Arial,sans-serif;letter-spacing:.14em;animation:monte .7s both}
#intro .sous{color:#e9c46a;font-size:15px;letter-spacing:.6em;animation:monte .7s .3s both}
#intro .trait{width:100px;height:2px;background:#e9c46a;margin:14px 0 22px;animation:ligne .6s .6s both}
#duo{width:150px}.balle,.piece{transform-box:fill-box;transform-origin:center}.balle{animation:roule 1s .7s both}.piece{animation:piece 1s .9s both}
@keyframes monte{from{opacity:0;transform:translateY(20px)}}@keyframes ligne{from{transform:scaleX(0)}}
@keyframes roule{from{opacity:0;transform:translateX(-90px) rotate(-30deg)}}@keyframes piece{from{opacity:0;transform:translateX(90px) scaleX(-1)}}
@keyframes fin{to{opacity:0;visibility:hidden}}
.sites{display:flex;gap:12px;margin-top:22px;animation:monte .7s 1.3s both}.sites span{color:#f7f3e8;border:1px solid #f7f3e866;border-radius:8px;padding:6px 14px;font-weight:600;font-size:15px}
@media(prefers-reduced-motion:reduce){#intro *{animation:none!important}}
.club{display:flex;align-items:center;gap:8px;margin-top:6px}.club b{width:28px;height:28px;border-radius:50%;display:grid;place-items:center;color:#fff;font-size:9px}
</style>
</head>
<body>
<div id="intro" onclick="this.remove()">
<div class="nom">ILTEREU</div><div class="sous">BUSINESS</div><div class="trait"></div>
<svg id="duo" viewBox="0 0 150 82" aria-hidden="true"><g class="balle"><g transform="rotate(-12 40 41)"><rect x="3" y="18" width="76" height="46" rx="5" fill="#4f9a52" stroke="#1f5a2a" stroke-width="3"/><rect x="10" y="25" width="62" height="32" rx="3" fill="none" stroke="#cfe8c4" stroke-width="2"/><circle cx="41" cy="41" r="11" fill="#cfe8c4"/></g></g><g class="piece"><circle cx="108" cy="41" r="39" fill="#d9a93a" stroke="#8a6a20" stroke-width="3"/><circle cx="108" cy="41" r="28" fill="#f0c95c" stroke="#4f9a52" stroke-width="2"/><circle cx="108" cy="41" r="35" fill="none" stroke="#ffe9a8" stroke-width="2" stroke-dasharray="2 4"/></g></svg>
<div class="sites"><span>Melbet</span><span>1xBet</span></div>
</div>
<div id="auth">
<h1 class="logo"><svg viewBox="0 0 40 40" aria-hidden="true"><rect width="40" height="40" rx="11" fill="#ffc233"/><path d="M13 9v21M8 25l5 6 5-6M27 31V10M22 15l5-6 5 6" fill="none" stroke="#0b5d4b" stroke-width="4" stroke-linecap="round" stroke-linejoin="round"/></svg>Iltereu Business</h1>
<p>Version de démonstration. Le compte reste sur cet appareil. N’utilisez pas votre code Mobile Money.</p>
<div class="g c2" id="am"><button class="on">Se connecter</button><button>Créer un compte</button></div>
<div class="g" style="margin-top:12px">
<input id="nom" placeholder="Nom complet" autocomplete="name" hidden>
<input id="parrain" placeholder="Code de parrainage (facultatif)" hidden>
<input id="num" inputmode="tel" placeholder="Numéro de téléphone" autocomplete="tel">
<input id="mdp" type="password" placeholder="Mot de passe (6 caractères minimum)">
<button class="on" id="ok">Se connecter</button>
</div>
<p id="am2" role="status"></p>
</div>
<main id="app" hidden>
<header><h1 class="logo"><svg viewBox="0 0 40 40" aria-hidden="true"><rect width="40" height="40" rx="11" fill="#ffc233"/><path d="M13 9v21M8 25l5 6 5-6M27 31V10M22 15l5-6 5 6" fill="none" stroke="#0b5d4b" stroke-width="4" stroke-linecap="round" stroke-linejoin="round"/></svg>Iltereu Business</h1><button id="wa">WhatsApp</button></header>

<section id="t">
<div class="g c4" id="books"></div>
<div class="g c2" style="margin-top:12px" id="mode"><button class="on">Dépôt</button><button>Retrait</button></div>
<div class="ticket" aria-live="polite"><span class="big" id="amt">0</span> FCFA</div>
<p id="minh" role="status" style="text-align:center">Dépôt : minimum 300 FCFA, maximum 2 000 000 FCFA</p>
<div class="g c4" id="pad"></div>
<div class="g" style="margin-top:10px">
<input id="uid" inputmode="numeric" placeholder="Votre ID sur le site de paris">
<div class="box" id="lieu" hidden><b id="ltitre"></b><p>Ville : <b>Ouagadougou</b></p><p>Rue : <b>ILTEREU BUSINESS (24/7)</b></p><p>Confirmez, puis saisissez ci-dessous le code reçu.</p><p id="lmin">Retrait minimum : 900 FCFA.</p></div>
<input id="wcode" placeholder="Code de retrait donné par le site de paris" autocomplete="off" hidden>
<input id="tel" inputmode="tel" placeholder="Numéro Orange Money">
<div class="g" id="pay"><button class="on">Orange Money</button></div>
</div>
<button class="on wide" id="go"></button>
<p id="msg" role="status"></p>
</section>

<section id="p" hidden>
<h2 id="ptitre"></h2>
<div class="box" id="precap"></div>
<p>Paiement réel. Le crédit sur votre compte de pari n’est pas automatique.</p>
<div class="box" style="text-align:center"><p id="pinfo"></p><a id="code" class="ticket" style="display:block;font-weight:600;font-size:18px;text-decoration:none;overflow-wrap:anywhere"></a><a id="appel" target="_blank" rel="noopener" style="display:flex;align-items:center;justify-content:center;gap:10px;background:#0b5d4b;color:#fff;border-radius:12px;padding:14px;text-decoration:none;font-weight:600;font-size:15px"><svg width="24" height="24" viewBox="0 0 24 24" aria-hidden="true" fill="currentColor"><path d="M6.6 10.8a15 15 0 0 0 6.6 6.6l2.2-2.2c.3-.3.7-.4 1-.2 1.2.4 2.4.6 3.6.6.6 0 1 .4 1 1V20c0 .6-.4 1-1 1A17 17 0 0 1 3 4c0-.6.4-1 1-1h3.5c.6 0 1 .4 1 1 0 1.3.2 2.5.6 3.6.1.3 0 .7-.2 1z"/></svg>Appuyer pour payer</a>
<p id="march"></p><button class="wide" id="pcopy">Copier le code</button></div>
<div class="big" id="chrono" style="text-align:center"></div>
<p id="pmsg" role="status"></p>
<button class="on wide" id="paid">J’ai payé : prévenir sur WhatsApp</button>
<button class="wide" id="cancel">Annuler cette opération</button>
</section>

<section id="m" hidden>
<h2>Matchs du jour</h2>
<p>Exemples d’affichage. Les vrais matchs demandent une source de données.</p>
<input id="q" placeholder="Rechercher une équipe">
<div id="games"></div>
</section>

<section id="h" hidden>
<h2>Historique</h2>
<p>Seules les opérations traitées apparaissent ici. Si vous avez déjà payé, ne payez pas une seconde fois : contactez le support.</p>
<div class="g c3" id="filtre"><button class="on">Tout</button><button>Dépôts</button><button>Retraits</button></div>
<div id="list"></div>
</section>

<section id="a" hidden>
<h2>Mon compte</h2>
<div class="box"><b id="who"></b><p id="whotel"></p><p>Opérations traitées : <b id="nb">0</b></p><button class="wide" id="out">Se déconnecter</button></div>
<h2>Parrainage</h2>
<p>Invitez un ami avec votre code. Après son premier dépôt vérifié, vous recevez un bonus de 0,5 % de ce dépôt, versé par le support.</p>
<div class="box"><b id="link"></b><button class="wide" id="copy">Copier le code</button><button class="wide on" id="inviter">Inviter sur WhatsApp</button><button class="wide" id="signaler" hidden>Signaler mon parrain au support</button></div>
<div class="box">
<label>Amis invités : <b id="nv"></b><input type="range" id="n" min="1" max="50" value="5"></label>
<label>Dépôt moyen par ami et par mois : <b id="dv"></b><input type="range" id="d" min="5000" max="200000" step="5000" value="50000"></label>
<p id="gain"></p>
</div>
<h2>Aide</h2>
<button class="wide" id="help">Contacter le support</button>
<p id="note" role="status"></p>
</section>
</main>
<nav hidden><div class="g c4" id="tabs"><button class="on" data-v="t">Transaction</button><button data-v="m">Matchs</button><button data-v="h">Historique</button><button data-v="a">Compte</button></div></nav>
<script>
const WHATSAPP='22671245734';
const TAUX=0.005;         // bonus de parrainage
const $=id=>document.getElementById(id), f=n=>n.toLocaleString('fr-FR');
let amt=0, book='1xBet', hist=[];
let me='', users={};
const load=k=>{try{return JSON.parse(localStorage.getItem(k))}catch(e){return null}};
const save=(k,v)=>{try{localStorage.setItem(k,JSON.stringify(v))}catch(e){}};
users=load('iltUsers')||{};
function pick(box,cb){box.addEventListener('click',e=>{const b=e.target.closest('button');if(!b)return;[...box.children].forEach(x=>x.classList.toggle('on',x===b));cb&&cb(b)})}
const sel=id=>$(id).querySelector('.on').textContent;
['1xBet','Betwinner','Melbet','Afropari','1win','888Starz','Getpari'].forEach((n,i)=>{const b=document.createElement('button');b.textContent=n;b.style.cssText='padding:10px 2px;font-size:13px;font-weight:600';if(!i)b.className='on';$('books').append(b)});
function draw(){const mn=sel('mode')==='Dépôt'?300:900,bas=amt>0&&(amt<mn||amt>2000000);$('amt').parentElement.style.color=bas?'#b00020':'';$('minh').textContent=`${sel('mode')} : minimum ${mn} FCFA, maximum 2 000 000 FCFA`;$('minh').style.color=bas?'#d32f2f':'';$('minh').style.fontWeight=bas?'600':'';$('msg')&&($('msg').textContent='');$('lieu').hidden=sel('mode')!=='Retrait'||!['1xBet','Melbet'].includes(book);$('ltitre').textContent=`Dans ${book}, choisissez :`;$('lmin').hidden=book!=='1xBet';$('wcode').hidden=sel('mode')!=='Retrait';$('amt').textContent=f(amt);$('go').textContent=(sel('mode')==='Dépôt'?'Déposer ':'Retirer ')+f(amt)+' FCFA sur '+book}
pick($('books'),b=>{book=b.textContent;draw()});pick($('mode'),draw);pick($('pay'));
['1','2','3','+500','4','5','6','+1000','7','8','9','+5000','00','0','Effacer','+10000'].forEach(k=>{const b=document.createElement('button');b.textContent=k;if(k==='Effacer')b.style.fontSize='13px';b.onclick=()=>{if(k==='Effacer')amt=Math.floor(amt/10);else if(k[0]==='+')amt+=+k;else amt=+(String(amt)+k);amt=Math.min(amt,5000000);draw()};$('pad').append(b)});
function list(){const k=sel('filtre'),ok=hist.filter(t=>t.traite),l=ok.filter(t=>k==='Tout'||k.startsWith(t.m));$('nb').textContent=ok.length;$('list').textContent='';if(!l.length){$('list').innerHTML='<p>Aucune opération traitée.</p>';return}
const el=(tag,txt,c)=>{const e=document.createElement(tag);e.textContent=txt;if(c)e.className=c;return e};
l.forEach(t=>{const d=el('div','','box'),r=el('div','','row');r.append(el('b',t.m+' '+t.b),el('b',f(t.a)+' F'));d.append(r,el('p',`ID ${t.u}, ${t.p}, ${t.d}`),el('span',(t.s||'(traité)').replace(/[()]/g,''),'tag'));$('list').append(d)})}
pick($('filtre'),list);
$('go').onclick=()=>{const u=$('uid').value.trim(),tel=$('tel').value.replace(/\D/g,'');
if(!amt||!u||tel.length<8){$('msg').textContent='Saisissez un montant, votre ID et un numéro d’au moins 8 chiffres.';return}
if(sel('mode')==='Dépôt'){if(amt<300||amt>2000000){$('msg').textContent=amt<300?'Le dépôt minimum est de 300 FCFA.':'Le dépôt maximum est de 2 000 000 FCFA.';$('msg').style.color='#d32f2f';return}$('msg').style.color='';payer(u);return}
if(amt<900||amt>2000000){$('msg').textContent=amt<900?'Le retrait minimum est de 900 FCFA.':'Le retrait maximum est de 2 000 000 FCFA.';$('msg').style.color='#d32f2f';return}$('msg').style.color='';
const code=$('wcode').value.trim();if(!code){$('msg').textContent='Créez d’abord un retrait dans votre compte de paris, puis saisissez ici le code reçu.';return}
open('https://wa.me/'+WHATSAPP+'?text='+encodeURIComponent(`Demande de retrait ${book}\nID : ${u}\nMontant : ${amt} FCFA\nCode de retrait : ${code}\nOrange Money : ${tel}`));
hist.unshift({m:'Retrait',b:book,a:amt,u,p:'Orange Money',d:new Date().toLocaleString('fr-FR'),s:'(demande à envoyer sur WhatsApp, puis à traiter)'});
save('ilt:'+me,hist);
$('wcode').value='';amt=0;draw();list();$('msg').textContent='Appuyez sur Envoyer dans WhatsApp pour transmettre votre demande.'};
[['19:30','Tottenham','Brighton'],['19:30','Hull City','Leeds'],['20:15','Everton','Manchester City']].forEach(([h,a,b])=>{const d=document.createElement('div');d.className='box row';const s=document.createElement('span');s.textContent=`${h}  ${a} contre ${b}`;const C={Tottenham:['TOT','#14285a'],Brighton:['BHA','#0a62b8'],'Hull City':['HUL','#c4620a'],Leeds:['LEE','#8a7200'],Everton:['EVE','#1f4bb0'],'Manchester City':['MCI','#1c6f99']};
s.textContent=h;[a,b].forEach(n=>{const l=document.createElement('div'),p=document.createElement('b');l.className='club';p.textContent=C[n][0];p.style.background=C[n][1];l.append(p,n);s.append(l)});const r=document.createElement('button');r.textContent='Recharger';r.className='on';r.onclick=()=>$('tabs').firstElementChild.click();d.append(s,r);$('games').append(d)});
$('q').oninput=()=>[...$('games').children].forEach(c=>c.hidden=!c.firstChild.textContent.toLowerCase().includes($('q').value.toLowerCase()));
pick($('tabs'),b=>{clearInterval(minuteur);['t','m','h','a','p'].forEach(v=>$(v).hidden=v!==b.dataset.v);scrollTo(0,0)});
let url='';
$('inviter').onclick=()=>open('https://wa.me/?text='+encodeURIComponent('Rejoins Iltereu Business. À la création de ton compte, saisis mon code de parrainage : '+url));
$('signaler').onclick=()=>open('https://wa.me/'+WHATSAPP+'?text='+encodeURIComponent(`Bonjour, mon numéro est ${me}. Mon code de parrain est ${users[me].parrain}.`));
$('copy').onclick=()=>navigator.clipboard.writeText(url).then(()=>$('note').textContent='Code copié.').catch(()=>$('note').textContent='Sélectionnez le code pour le copier.');
function sim(){const n=+$('n').value,d=+$('d').value,g=Math.round(n*d*TAUX);$('nv').textContent=n;$('dv').textContent=f(d)+' FCFA';$('gain').textContent=`Gains estimés : ${f(g)} FCFA par mois, soit ${f(g*12)} FCFA par an.`}
$('n').oninput=$('d').oninput=sim;
$('wa').onclick=$('help').onclick=()=>{if(WHATSAPP)open('https://wa.me/'+WHATSAPP);else alertMsg()};
function alertMsg(){$('wa').textContent='Numéro à ajouter'}
draw();list();sim();
const MARCHAND='74008889';
const NOM_MARCHAND='';    // le nom affiché par Orange Money
let minuteur, op;
function payer(u){
if(sel('pay')!=='Orange Money'){$('msg').textContent='Le paiement par code est prévu pour Orange Money seulement.';return}
op={m:'Dépôt',b:book,a:amt,u,p:'Orange Money',d:new Date().toLocaleString('fr-FR'),s:MARCHAND?'(en attente de vérification)':'(démo)'};
const c=`*144*10*${MARCHAND||'CODEMARCHAND'}*${amt}#`;
$('msg').textContent='';$('t').hidden=true;$('p').hidden=false;document.querySelector('nav').hidden=true;
$('ptitre').textContent='Dépôt '+book;$('precap').textContent=`ID ${u}, montant ${f(amt)} FCFA`;
$('pinfo').textContent=MARCHAND?'Appuyez sur le code, ou copiez-le, depuis le numéro indiqué.':'Exemple : le code marchand n’est pas encore ajouté. Ne composez pas ce code.';
$('code').textContent=c;
if(MARCHAND)$('code').href='tel:'+c.replace('#','%23');else $('code').removeAttribute('href');
$('appel').href='tel:'+c.replace('#','%23');
$('march').textContent=NOM_MARCHAND?'Vérifiez le nom du marchand : '+NOM_MARCHAND:'';
$('pcopy').hidden=!MARCHAND;$('pcopy').onclick=()=>navigator.clipboard.writeText(c).then(()=>$('pmsg').textContent='Code copié.').catch(()=>$('pmsg').textContent='Sélectionnez le code pour le copier.');
$('pmsg').textContent='';const fin=Date.now()+180000;
const tic=()=>{const s=Math.max(0,Math.round((fin-Date.now())/1000));$('chrono').textContent=Math.floor(s/60)+':'+String(s%60).padStart(2,'0');if(!s){clearInterval(minuteur);$('pmsg').textContent='Délai écoulé. Si vous avez déjà payé, ne payez pas une seconde fois : appuyez sur « J’ai payé » ou contactez le support.'}};
clearInterval(minuteur);tic();minuteur=setInterval(tic,1000)}
function retour(v){document.querySelector('nav').hidden=false;document.querySelector(`[data-v=${v}]`).click()}
$('cancel').onclick=()=>retour('t');
$('paid').onclick=()=>{open('https://wa.me/'+WHATSAPP+'?text='+encodeURIComponent(`J’ai payé un dépôt ${op.b}\nID : ${op.u}\nMontant : ${op.a} FCFA\nNuméro Orange Money : ${$('tel').value}\nDate : ${op.d}`));
hist.unshift(op);save('ilt:'+me,hist);list();amt=0;draw();retour('h')};
let creer=false;
pick($('am'),b=>{creer=b.textContent==='Créer un compte';$('nom').hidden=$('parrain').hidden=!creer;$('ok').textContent=creer?'Créer mon compte':'Se connecter';$('am2').textContent=''});
function show(){const on=!!users[me];$('auth').hidden=on;$('app').hidden=!on;document.querySelector('nav').hidden=!on;if(!on)return;
$('who').textContent=users[me].nom;$('whotel').textContent=me;$('tel').value=me;$('signaler').hidden=!users[me].parrain;hash(me).then(h=>$('link').textContent=url='ILT-'+h.slice(0,6).toUpperCase());hist=load('ilt:'+me)||[];list();$('tabs').firstElementChild.click()}
const hash=async s=>[...new Uint8Array(await crypto.subtle.digest('SHA-256',new TextEncoder().encode(s)))].map(x=>x.toString(16).padStart(2,'0')).join('');
$('ok').onclick=async()=>{const tel=$('num').value.replace(/\D/g,''),mdp=$('mdp').value,nom=$('nom').value.trim(),say=t=>$('am2').textContent=t;
if(tel.length<8||mdp.length<6||(creer&&!nom))return say('Remplissez tous les champs : numéro de 8 chiffres et mot de passe de 6 caractères au minimum.');
const h=await hash(tel+':'+mdp);
if(creer){if(users[tel])return say('Ce numéro a déjà un compte. Choisissez « Se connecter ».');users[tel]={nom,h,parrain:$('parrain').value.trim().toUpperCase()};save('iltUsers',users)}
else if(!users[tel]||users[tel].h!==h)return say('Numéro ou mot de passe incorrect. Pas encore de compte ? Créez-en un.');
me=tel;save('iltMe',me);$('mdp').value='';say('');show()};
$('out').onclick=()=>{me='';save('iltMe','');amt=0;draw();$('uid').value=$('msg').textContent='';show()};
me=load('iltMe')||'';show();
document.querySelectorAll('.logo svg').forEach(s=>{const c=$('duo').cloneNode(true);c.removeAttribute('id');c.querySelectorAll('[class]').forEach(g=>g.removeAttribute('class'));c.style.cssText='width:52px;height:29px';s.replaceWith(c)});
setTimeout(()=>$('intro')?.remove(),3200);
</script>
</body>
</html>
