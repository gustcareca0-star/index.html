<!doctype html>
<html lang="pt-BR">
<head>
<meta charset="utf-8">
<title>Minha IA</title>
<meta name="claude:search" content="Chat com uma mini IA que aprende conversando. Você ensina respostas escrevendo frase = resposta, corrige com “errado” e o que ela aprende fica salvo para quem abrir. Parece um chatbot simples treinado pelo próprio usuário.">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<style>
:root{box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px);
--bg:#f6f5f2;--card:#fff;--tx:#1d1d1b;--mut:#6b6a66;--me:#2f6fed;--metx:#fff;--bot:#ecebe6;--bd:#dcdad3;color-scheme:light}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#161615;--card:#1f1f1d;--tx:#efeee9;--mut:#9a9890;--me:#4a84f5;--metx:#fff;--bot:#2a2a27;--bd:#3a3a36;color-scheme:dark}}
:root[data-theme="dark"]{--bg:#161615;--card:#1f1f1d;--tx:#efeee9;--mut:#9a9890;--me:#4a84f5;--metx:#fff;--bot:#2a2a27;--bd:#3a3a36;color-scheme:dark}
html,body{height:100%;margin:0}
body{background:var(--bg);color:var(--tx);font:16px/1.45 system-ui,-apple-system,"Segoe UI",Roboto,sans-serif;display:flex;flex-direction:column}
header{display:flex;align-items:center;justify-content:space-between;padding:12px 16px;border-bottom:1px solid var(--bd);background:var(--card)}
h1{font-size:18px;margin:0}
header small{color:var(--mut);display:block;font-size:12px}
#reset{background:none;border:1px solid var(--bd);color:var(--mut);border-radius:8px;padding:6px 10px;font-size:13px}
#chat{flex:1;overflow-y:auto;padding:16px;display:flex;flex-direction:column;gap:10px}
.m{max-width:82%;padding:9px 13px;border-radius:16px;white-space:pre-wrap;word-wrap:break-word}
.me{align-self:flex-end;background:var(--me);color:var(--metx);border-bottom-right-radius:4px}
.bot{align-self:flex-start;background:var(--bot);border-bottom-left-radius:4px}
.bot a{color:var(--me);font-weight:600}
.bot small{display:block;color:var(--mut);font-size:11px;margin-top:2px}
form{display:flex;gap:8px;padding:10px 12px;border-top:1px solid var(--bd);background:var(--card)}
input{flex:1;min-width:0;font:inherit;padding:11px 14px;border-radius:22px;border:1px solid var(--bd);background:var(--bg);color:var(--tx)}
button.s{background:var(--me);color:var(--metx);border:0;border-radius:22px;padding:0 18px;font:inherit;font-weight:600}
</style>
</head>
<body>
<header>
  <div><h1>Minha IA</h1><small>Aprende conversando · lembra de tudo</small></div>
  <button id="reset" type="button">Reiniciar</button>
</header>
<div id="chat"></div>
<form id="f" autocomplete="off">
  <input id="t" placeholder="Escreva aqui…" enterkeyhint="send">
  <button class="s" type="submit">Enviar</button>
</form>
<script>
const KEY="minha-ia-v1", LIMITE=0.6;
const BASE=[["oi","Olá! Pode me ensinar coisas conversando comigo."],["olá","Olá! Pode me ensinar coisas conversando comigo."],["bom dia","Bom dia! Como vai?"],["tchau","Até logo!"],["obrigado","De nada!"],["quem é você","Sou uma IA pequena que aprende com você."]];

function load(){
  try{const d=JSON.parse(localStorage.getItem(KEY));
    if(Array.isArray(d)){const p=d.filter(x=>Array.isArray(x)&&x.length==2).map(x=>[String(x[0]),String(x[1])]);if(p.length)return p}}catch(e){}
  return BASE.map(p=>p.slice());
}
function save(){try{localStorage.setItem(KEY,JSON.stringify(pares))}catch(e){}}

const tok=t=>t.toLowerCase().match(/[\p{L}\p{N}]+/gu)||[];
function vec(M,t){return [...new Set(tok(t))].filter(w=>M.vocab.has(w)).map(w=>M.vocab.get(w))}
function probs(M,a){
  const zs=M.resp.map((r,c)=>a.reduce((s,i)=>s+M.W[c][i],0)+M.b[c]);
  const mx=Math.max(...zs), ex=zs.map(z=>Math.exp(z-mx)), s=ex.reduce((x,y)=>x+y,0);
  return ex.map(e=>e/s);
}
function build(ps){
  const resp=[...new Set(ps.map(p=>p[1]))].sort(), vocab=new Map();
  ps.forEach(p=>tok(p[0]).forEach(w=>{if(!vocab.has(w))vocab.set(w,vocab.size)}));
  const M={resp,vocab,W:resp.map(()=>new Array(vocab.size).fill(0)),b:resp.map(()=>0)};
  const dados=ps.map(p=>[vec(M,p[0]),resp.indexOf(p[1])]);
  for(let e=0;e<300;e++){
    dados.sort(()=>Math.random()-.5);
    for(const [a,y] of dados){
      const p=probs(M,a);
      for(let c=0;c<resp.length;c++){
        const er=p[c]-(c==y?1:0);
        a.forEach(i=>M.W[c][i]-=0.5*er);
        M.b[c]-=0.5*er;
      }
    }
  }
  return M;
}
function responder(t){
  const a=vec(M,t); if(!a.length)return [null,0];
  const p=probs(M,a), k=p.indexOf(Math.max(...p));
  return [M.resp[k],p[k]];
}

let pares=load(), M=build(pares), ultima=null, esperando=null;
const chat=document.getElementById("chat"), inp=document.getElementById("t");

function bolha(cls,txt,conf){
  const d=document.createElement("div"); d.className="m "+cls;
  const m=/^abrir\s+(\S+)/i.exec(txt);
  if(cls=="bot"&&m){
    let u=m[1]; if(!/^https?:\/\//i.test(u))u="https://"+u;
    d.append("Abrindo: ");
    const a=document.createElement("a"); a.href=u; a.target="_blank"; a.rel="noopener noreferrer"; a.textContent=u; d.append(a);
  }else d.textContent=txt;
  if(conf!=null){const s=document.createElement("small");s.textContent=Math.round(conf*100)+"% de confiança";d.append(s)}
  chat.append(d); chat.scrollTop=chat.scrollHeight;
}
function ensinar(frase,resp){
  const ex=pares.some(p=>p[0].toLowerCase()==frase.toLowerCase());
  pares=pares.filter(p=>p[0].toLowerCase()!=frase.toLowerCase()); pares.push([frase,resp]);
  save(); M=build(pares);
  if(dbCol)dbCol.doc(hid(frase)).set({f:frase,r:resp}).catch(()=>bolha("bot","(Só consegui salvar neste navegador, não para todos.)"));
  return ex;
}
function enviar(txt){
  bolha("me",txt);
  if(esperando){const e=esperando; esperando=null; ensinar(e,txt); bolha("bot","Aprendi! Pode testar de novo."); return}
  if(/^abrir\s+\S+/i.test(txt)){bolha("bot",txt); return}
  if(txt.includes("=")){
    const i=txt.indexOf("="), f=txt.slice(0,i).trim(), r=txt.slice(i+1).trim();
    if(f&&r){bolha("bot",ensinar(f,r)?"Atualizado!":"Aprendi!"); return}
  }
  if(/^errado$/i.test(txt)&&ultima){esperando=ultima; bolha("bot","Ops! O que eu deveria responder?"); return}
  const [r,c]=responder(txt);
  if(r==null||c<LIMITE){esperando=txt; ultima=null; bolha("bot","Não sei responder isso ainda. O que eu deveria dizer?")}
  else{ultima=txt; bolha("bot",r,c)}
}
document.getElementById("f").addEventListener("submit",e=>{
  e.preventDefault(); const t=inp.value.trim(); inp.value=""; if(t)enviar(t); inp.focus();
});
let rt=0; const rb=document.getElementById("reset");
rb.addEventListener("click",()=>{
  if(!rt){rb.textContent="Apagar tudo? Toque de novo"; rt=setTimeout(()=>{rt=0;rb.textContent="Reiniciar"},3000); return}
  clearTimeout(rt); rt=0; rb.textContent="Reiniciar";
  try{localStorage.removeItem(KEY)}catch(e){}
  pares=BASE.map(p=>p.slice()); M=build(pares); ultima=esperando=null; chat.innerHTML=""; intro();
});
function intro(){bolha("bot","Oi! Eu aprendo com você.\n• frase = resposta → eu aprendo\n• youtube = abrir youtube.com → atalho que abre um site\n• errado → corrijo minha última resposta")}
intro();

let dbCol=null;
function hid(t){let h=5381;t=t.toLowerCase();for(let i=0;i<t.length;i++)h=((h<<5)+h+t.charCodeAt(i))|0;return "p"+(h>>>0).toString(36)}
(async()=>{try{
  const db=await claude.use("db"); if(!db)return;
  dbCol=db.collection("pares");
  rb.hidden=true;
  dbCol.onSnapshot(sn=>{
    if(sn.metadata.fromCache&&!sn.docs.length)return;
    const mp=new Map(); load().forEach(p=>mp.set(p[0].toLowerCase(),p));
    sn.docs.forEach(d=>{const x=d.data(); if(x&&x.f&&x.r)mp.set(String(x.f).toLowerCase(),[String(x.f),String(x.r)])});
    pares=[...mp.values()]; M=build(pares);
  },()=>{dbCol=null});
}catch(e){dbCol=null}})();
</script>
</body>
</html>
