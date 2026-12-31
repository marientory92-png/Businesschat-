<!doctype html>
<html lang="fr"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Businesschat</title>
<meta name="claude:search" content="Application mobile pour commerçants : clients, commandes, livraisons, paiements et messages WhatsApp. En-tête bleu, liste en cartes et barre d’onglets en bas.">
<link rel="manifest" href="manifest.json"><link rel="icon" href="icon-192.png"><link rel="apple-touch-icon" href="icon-192.png"><meta name="theme-color" content="#003bc9">
<style>
:root{box-sizing:border-box;padding-top:env(safe-area-inset-top,0);padding-bottom:env(safe-area-inset-bottom,0);--b:#003bc9;--bg:#f6f8fd;--c:#fff;--t:#090d1a;--m:#535d7e;--l:#e1e5f3;--s:#dbe8fd;--a:#003bc9;color-scheme:light}
@media(prefers-color-scheme:dark){:root:not([data-theme=light]){--bg:#0c1122;--c:#161d33;--t:#eef1fb;--m:#a7b0d0;--l:#29324f;--s:#1d2a52;--a:#8fb0ff;color-scheme:dark}}
:root[data-theme=dark]{--bg:#0c1122;--c:#161d33;--t:#eef1fb;--m:#a7b0d0;--l:#29324f;--s:#1d2a52;--a:#8fb0ff;color-scheme:dark}
*{box-sizing:border-box}body{margin:0;background:var(--bg);color:var(--t);font:16px system-ui,sans-serif;padding-bottom:90px}
header{background:var(--b);color:#fff;padding:20px;border-radius:0 0 20px 20px;font-size:1.6rem;font-weight:700}
main{max-width:600px;margin:auto;padding:14px}
.top{display:flex;justify-content:space-between;align-items:center;gap:8px}h1{font-size:1.4rem}
button,input,select,.wa{font:inherit;border-radius:12px;border:1px solid var(--l);padding:10px 14px;background:var(--c);color:var(--t)}
button,.wa{cursor:pointer;color:var(--a);font-weight:600;text-decoration:none}
.new{background:var(--s);border:0}
form{display:grid;gap:8px;margin-bottom:14px}form[hidden]{display:none}
.card{display:flex;gap:12px;background:var(--c);border:1px solid var(--l);border-radius:18px;padding:14px;margin-bottom:10px}
.av{width:52px;height:52px;flex:none;border-radius:50%;background:var(--b);color:#fff;display:grid;place-items:center;font-size:1.3rem;font-weight:700}
.in{flex:1;min-width:0;overflow-wrap:anywhere}.in small{display:block;color:var(--m);margin:3px 0 8px}
.row{display:flex;flex-wrap:wrap;gap:6px}.row>*{padding:6px 10px;font-size:.85rem}
nav{position:fixed;left:0;right:0;bottom:0;background:var(--c);border-top:1px solid var(--l);display:flex;padding-bottom:env(safe-area-inset-bottom,0)}
nav button{flex:1;border:0;border-radius:0;color:var(--m);font-size:.8rem;padding:10px 2px;border-bottom:4px solid transparent;background:none}
nav button span{display:block;font-size:1.5rem}nav button[aria-current=page]{color:var(--a);border-color:var(--a)}
.item{display:flex;gap:12px;width:100%;text-align:left;align-items:center;margin-bottom:8px;color:var(--t)}.item small{display:block;color:var(--m);font-weight:400}.bubble{background:var(--b);color:#fff;border-radius:16px 16px 4px 16px;padding:10px 14px;margin:0 0 8px auto;max-width:85%;width:fit-content;overflow-wrap:anywhere;white-space:pre-wrap}.bubble small{display:block;opacity:.8;font-size:.7rem}.send{display:flex;gap:8px}.send input{flex:1;min-width:0}
header{padding:12px 16px;font-size:1.15rem;border-radius:0 0 12px 12px}h1{font-size:1.2rem}h3{font-size:.95rem;color:var(--m);font-weight:500}button,.wa{font-weight:500;font-size:.9rem}.row>*{background:transparent}.new{background:var(--s)}.av{width:42px;height:42px;font-size:1rem}.card{border-radius:14px;padding:12px}nav button{font-size:.72rem;padding:6px 2px;border-bottom-width:2px}nav button span{font-size:1.1rem;filter:grayscale(1);opacity:.7}nav button[aria-current=page] span{filter:none;opacity:1}
.opt{border-bottom:1px solid var(--l);font-size:.9rem}.opt summary{display:flex;justify-content:space-between;padding:12px 2px;cursor:pointer}.opt summary span{color:var(--m)}.opt button{display:block;width:100%;text-align:left;border:0;background:transparent;color:var(--t);padding:10px 16px}a.tap{color:var(--t);text-decoration:none;align-items:center}a.tap small{margin-bottom:0}[data-a=dc],[data-a=do]{border-color:transparent;color:var(--m)}
.row .state{width:100%;margin:0;padding:0}.row .main{width:100%;text-align:center;background:var(--b);color:#fff;border-color:transparent;padding:10px}[data-a=paid],[data-a=undo]{border-color:transparent}
.logo{display:inline-grid;place-items:center;width:34px;height:34px;margin-right:6px;vertical-align:middle;border-radius:10px;background:#fff;color:var(--b);font-weight:800;font-size:.95rem}
</style></head><body>
<header><span class="logo">BC</span> Businesschat</header><main></main><nav></nav>
<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2.45.4/dist/umd/supabase.js"></script>
<script>
let d={clients:[],orders:[],shop:''},tab=0,open=false,chat=null,list=null;
const sb=supabase.createClient('https://vofhwbnlvadyogsxahuy.supabase.co','sb_publishable_lCCnTrxlv2dBhnFxhFKQqA_vUveGbQM');
const empty=JSON.stringify(d);let user=null,ready=false,sync='',info='',timer;
async function push(){const{error}=await sb.from('businesschat_data').upsert({user_id:user.id,data:d,updated_at:new Date().toISOString()});sync=error?'Échec, vérifie ta connexion internet':new Date().toLocaleString('fr-FR');if(tab==3)render()}
const save=()=>{if(!ready)return;sync='En cours…';clearTimeout(timer);timer=setTimeout(push,400)};
const esc=s=>String(s).replace(/[&<>"]/g,c=>'&#'+c.charCodeAt(0)+';');
const S=['À préparer','En livraison','Livrée'],P=['Non payé','Partiel','Payé'];
const f=n=>Number(n).toLocaleString('fr-FR')+' FCFA';
const wa=(c,m)=>`<a class="wa" target="_blank" rel="noopener" href="https://wa.me/${c.tel.replace(/\D/g,'')}?text=${encodeURIComponent(m)}">WhatsApp</a>`;
const num=t=>{const n=t.replace(/\D/g,'');return n.length==9&&n[0]=='0'?'242'+n:n};
const link=(c,m)=>`https://wa.me/${num(c.tel)}?text=${encodeURIComponent(m)}`;
const L={all:['Commandes',o=>1],paid:['Payées',o=>o.p==2],todo:['À livrer',o=>o.s<2],done:['Livrées',o=>o.s==2]};
const COL={Bleu:'#003bc9',Vert:'#0b7a4b',Violet:'#6b2fc2',Rouge:'#b3263b'};
const BG={Aucun:'none',Points:'radial-gradient(#8894c022 1px,transparent 1px) 0 0/26px 26px',Rayures:'repeating-linear-gradient(45deg,#8894c00c 0 10px,transparent 10px 24px)',Ciel:'linear-gradient(#4c9dff22,transparent) fixed'};
function look(){const r=document.documentElement;if(d.mode)r.dataset.theme=d.mode;else delete r.dataset.theme;r.style.setProperty('--b',COL[d.col]||COL.Bleu);document.body.style.background=(BG[d.bg]&&d.bg!='Aucun'?BG[d.bg]+',':'')+'var(--bg)'}
const opts=(label,k,a,cur)=>`<details class="opt" name="o"><summary>${label}<span>${a.find(x=>x[0]==cur)[1]}</span></summary>${a.map(([v,n])=>`<button data-a="set" data-k="${k}" data-v="${v}">${n}${cur==v?' ✓':''}</button>`).join('')}</details>`;
const card=(n,title,sub,act)=>`<div class="card"><div class="av">${esc(n[0].toUpperCase())}</div><div class="in"><b>${esc(title)}</b><small>${esc(sub)}</small><div class="row">${act}</div></div></div>`;
const head=(t,b)=>`<div class="top"><h1>${t}</h1>${b?`<button class="new" data-a="form">✏️ ${b}</button>`:''}</div>`;
function render(){
const m=document.querySelector('main'),n=document.querySelector('nav');
if(!ready){n.hidden=true;look();m.innerHTML=user?`<p>${info||'Chargement…'}</p>${info?'<button data-auth="retry">Réessayer</button>':''}`:`<h1>Mon compte</h1><button data-auth="google" style="width:100%;margin-bottom:12px">Continuer avec Google</button><form id="auth"><input name="email" type="email" placeholder="Adresse e-mail" required><input name="pw" type="password" minlength="6" placeholder="Mot de passe (6 caractères ou plus)" required><button name="act" value="in">Se connecter</button><button name="act" value="up">Créer un compte</button></form><p>${info}</p>`;return}
n.hidden=false;
let h='';
if(tab==0){h=head('Mes clients','Nouveau client')+`<form id="fc" ${open?'':'hidden'}><input name="nom" placeholder="Nom du client" required><input name="tel" type="tel" placeholder="WhatsApp avec l’indicatif : 242…" required><button>Ajouter le client</button></form>`
+(d.clients.map(c=>`<a class="card tap" target="_blank" rel="noopener" href="${link(c,`Bonjour ${c.nom} !`)}"><div class="av">${esc(c.nom[0].toUpperCase())}</div><div class="in"><b>${esc(c.nom)}</b><small>${esc(c.tel)}</small></div></a>`).join('')||'<p>Ajoute ton premier client avec le bouton « Nouveau client ».</p>')}
if(tab==1){h=head('Mes commandes','Nouvelle commande')+(open&&!d.clients.length?'<p>Ajoute d’abord un client.</p>':'')+`<form id="fo" ${open&&d.clients.length?'':'hidden'}><select name="c">${d.clients.map(c=>`<option value="${c.id}">${esc(c.nom)}</option>`).join('')}</select><input name="art" placeholder="Articles" required><input name="adr" placeholder="Adresse de livraison"><input name="prix" type="number" min="0" placeholder="Prix en FCFA" required><button>Enregistrer la commande</button></form>`
+(d.orders.map((o,i)=>{const c=d.clients.find(x=>x.id==o.c)||{nom:o.nom,tel:''};const go=(act,tel,msg,label)=>`<a class="wa main" data-go="${i}" data-act="${act}" target="_blank" rel="noopener" href="${link({tel},msg)}">${label}</a>`;
const btn=(act,label)=>`<button class="main" data-a="${act}" data-i="${i}">${label}</button>`;
const bill=`${d.shop?d.shop+'\n':''}Facture du ${o.date}\nArticles : ${o.art}\nTotal : ${f(o.prix)}\nPaiement : Payé`;
const drive=`Livraison ${d.shop}\nClient : ${c.nom}\nTéléphone : ${c.tel}\nAdresse : ${o.adr||'à demander au client'}\nArticles : ${o.art}\nDate de commande : ${o.date}\n${o.p==2?'Déjà payé':'À encaisser : '+f(o.prix)}`;
let next;
if(o.s==0)next=d.liv?go('liv',d.liv,drive,'Envoyer au livreur'):btn('s','Partir en livraison');
else if(o.s==1)next=btn('s','Confirmer la livraison');
else if(c.tel)next=go('pay',c.tel,bill,o.p==2?'Envoyer la facture':'Payé : envoyer la facture');
else next=o.p==2?'':btn('paid','Confirmer le paiement');
return card(c.nom,c.nom,`${o.art}, ${f(o.prix)}, le ${o.date}`,`<small class="state">${S[o.s]}, ${o.p==2?'payé':'non payé'}</small>${next}${o.p!=2&&o.s<2?`<button data-a="paid" data-i="${i}">Déjà payé</button>`:''}${o.s||o.p?`<button data-a="undo" data-i="${i}">Annuler l’étape</button>`:''}<button data-a="do" data-i="${i}">Supprimer</button>`)}).join('')||'<p>Aucune commande pour le moment.</p>')}
if(tab==2)h=head('Découvrir')+Object.entries(L).map(([k,[n,t]])=>`<button class="item" data-a="list" data-v="${k}"><div class="av">${d.orders.filter(t).length}</div><div>${n}<small>Voir la liste</small></div></button>`).join('');
if(tab==3)h=head('Paramètres')+`<form id="fs"><input name="shop" placeholder="Nom de ta boutique" value="${esc(d.shop)}"><input name="liv" type="tel" placeholder="WhatsApp du livreur : 06…" value="${esc(d.liv||'')}"><button>Enregistrer</button></form>${opts('Thème','mode',[['','Automatique'],['light','Clair'],['dark','Sombre']],d.mode||'')}${opts('Couleur','col',Object.keys(COL).map(x=>[x,x]),d.col||'Bleu')}${opts('Fond d’écran','bg',Object.keys(BG).map(x=>[x,x]),d.bg||'Aucun')}<h3>Connexion</h3><p>Compte : ${esc(user.email)}<br>Dernière sauvegarde : ${sync||'aucune depuis l’ouverture'}</p><button data-auth="out">Se déconnecter</button>`;
if(list)h=`<button data-a="back">← Retour</button><h1>${L[list][0]}</h1>`+(d.orders.filter(L[list][1]).map(o=>`<a class="card tap" target="_blank" rel="noopener" ${(x=>x?`href="${link(x,'Bonjour '+x.nom+' !')}"`:'')(d.clients.find(c=>c.id==o.c))}><div class="av">${esc(o.nom[0].toUpperCase())}</div><div class="in">${esc(o.nom)}<small>${esc(o.art)}</small><small>${S[o.s]}, ${P[o.p].toLowerCase()}, ${o.date}</small></div></a>`).join('')||'<p>Aucune commande ici.</p>');
const c=d.clients.find(x=>x.id==chat);
if(c)h=`<button data-a="back">← Retour</button><h1>${esc(c.nom)}</h1>`+(((d.msg||{})[c.id]||[]).map(m=>`<div class="bubble">${esc(m.t)}<small>${m.h}</small></div>`).join('')||'<p>Écris ton premier message. Il partira par WhatsApp.</p>')+`<div class="send"><input id="txt" placeholder="Message"><a class="wa" id="go" target="_blank" rel="noopener">Envoyer</a></div>`;
look();
document.querySelector('main').innerHTML=h;
document.querySelector('nav').innerHTML=[['👤','Clients'],['📦','Commandes'],['🔲','Découvrir'],['⚙️','Paramètres']].map(([e,n],i)=>`<button data-a="tab" data-i="${i}" ${i==tab?'aria-current="page"':''}><span>${e}</span>${n}</button>`).join('');
}
document.addEventListener('click',e=>{const b=e.target.closest('[data-a]');if(!b)return;const a=b.dataset.a,i=+b.dataset.i;
if(a=='tab'){tab=i;open=false;chat=list=null}
if(a=='chat'){if(!d.clients.some(x=>x.id==i))return;chat=i}
if(a=='list')list=b.dataset.v;
if(a=='back'){if(chat)chat=null;else list=null}
if(a=='set')d[b.dataset.k]=b.dataset.v;
if(a=='form')open=!open;
if(a=='paid')d.orders[i].p=2;
if(a=='undo'){const o=d.orders[i];if(o.s==2&&o.p==2)o.p=0;else if(o.s)o.s--;else o.p=0}
if(a=='s')d.orders[i].s=(d.orders[i].s+1)%3;
if(a=='p')d.orders[i].p=(d.orders[i].p+1)%3;
if(a=='dc'||a=='do'){if(!b.dataset.ok){b.dataset.ok=1;b.textContent='Confirmer ?';return}
if(a=='do')d.orders.splice(i,1);else d.clients.splice(i,1)}
save();render()});
document.addEventListener('change',e=>{const k=e.target.dataset.k;if(!k)return;d[k]=e.target.value;save();render()});
document.addEventListener('input',e=>{if(e.target.id!='txt')return;const g=document.getElementById('go'),t=e.target.value.trim(),c=d.clients.find(x=>x.id==chat);if(t)g.href=link(c,t);else g.removeAttribute('href')});
document.addEventListener('click',e=>{if(e.target.id!='go'||!e.target.href)return;const t=document.getElementById('txt').value.trim();d.msg=d.msg||{};(d.msg[chat]=d.msg[chat]||[]).push({t,h:new Date().toLocaleString('fr-FR')});save();setTimeout(render,300)});
document.addEventListener('click',e=>{const g=e.target.closest('[data-go]');if(!g)return;const o=d.orders[g.dataset.go];if(g.dataset.act=='liv')o.s=1;else o.p=2;save();setTimeout(render,300)});
document.addEventListener('submit',e=>{e.preventDefault();if(e.target.id=='auth')return auth(e);const x=Object.fromEntries(new FormData(e.target)),id=e.target.id;
if(id=='fc')d.clients.unshift({id:Date.now(),...x});
if(id=='fo')d.orders.unshift({...x,nom:d.clients.find(c=>c.id==x.c).nom,s:0,p:0,date:new Date().toLocaleDateString('fr-FR')});
if(id=='fs'){d.shop=x.shop;d.liv=x.liv}
open=false;save();render()});
async function load(){info='';render();const{data,error}=await sb.from('businesschat_data').select('data').eq('user_id',user.id).maybeSingle();
if(error){info='Impossible de charger tes données. Vérifie internet.';return render()}
d=data?data.data:JSON.parse(empty);ready=true;render()}
async function auth(e){const x=Object.fromEntries(new FormData(e.target,e.submitter)),c={email:x.email,password:x.pw};
const{data,error}=x.act=='up'?await sb.auth.signUp(c):await sb.auth.signInWithPassword(c);
if(error){info='Erreur : '+esc(error.message);render()}else if(!data.session){info='Compte créé. Confirme avec le lien reçu par e-mail, puis reviens te connecter.';render()}}
document.addEventListener('click',async e=>{const a=e.target.dataset.auth;if(a=='retry')load();if(a=='google'){const{error}=await sb.auth.signInWithOAuth({provider:'google',options:{redirectTo:location.origin}});if(error){info='Erreur : '+error.message;render()}}if(a=='out'){clearTimeout(timer);if(sync=='En cours…')await push();await sb.auth.signOut()}});
sb.auth.onAuthStateChange((ev,session)=>setTimeout(()=>{const u=session&&session.user;if(u){if(!user||user.id!=u.id){user=u;ready=false;load()}}else{user=null;ready=false;d=JSON.parse(empty);tab=0;chat=list=null;sync='';render()}}));
render();
</script></body></html>
