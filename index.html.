<!doctype html>
<html lang="ru"><head><meta charset="utf-8"><title>Монтаж</title>
<meta name="claude:search" content="Мобильный видеоредактор в браузере. Добавляйте клипы, режьте и делите, меняйте скорость и звук, накладывайте текст, стикеры, фильтры и музыку, затем экспортируйте ролик. Тёмная лента монтажа как в CapCut или InShot.">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<meta name="apple-mobile-web-app-capable" content="yes"><meta name="mobile-web-app-capable" content="yes"><meta name="apple-mobile-web-app-title" content="Монтаж"><meta name="apple-mobile-web-app-status-bar-style" content="black-translucent"><meta name="theme-color" content="#121316">
<link href="https://fonts.googleapis.com/css2?family=Manrope:wght@500;700;800&family=Montserrat:wght@800&family=Oswald:wght@700&family=Rubik:wght@800&family=Comfortaa:wght@700&family=Russo+One&family=Playfair+Display:wght@800&family=Lobster&family=Pacifico&family=Caveat:wght@700&family=Marck+Script&display=swap" rel="stylesheet">
<style>
:root{--bg:#121316;--pn:#1c1e23;--ln:#2c2f36;--tx:#eceae4;--dm:#8d9099;--ac:#ffc83d;color-scheme:dark;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
*{box-sizing:border-box;-webkit-tap-highlight-color:transparent}
html,body{height:100%;margin:0;background:var(--bg);color:var(--tx);font:500 14px Manrope,system-ui,sans-serif;overscroll-behavior:none;user-select:none;-webkit-user-select:none}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
[hidden]{display:none!important}
#app{height:100%;display:flex;flex-direction:column}
button{font:inherit;color:inherit;background:var(--pn);border:1px solid var(--ln);border-radius:10px;padding:8px 12px;cursor:pointer}
button:disabled{opacity:.35}
.pri{background:var(--ac);color:#17140a;border-color:var(--ac);font-weight:800}
header{display:flex;align-items:center;gap:6px;padding:8px 10px}
header h1{font-size:16px;font-weight:800;margin:0 auto 0 4px}
#stage{flex:1;min-height:0;display:flex;align-items:center;justify-content:center;position:relative}
#cv{background:#000;border-radius:6px;touch-action:none}
#empty{position:absolute;inset:0;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:10px;color:var(--dm);text-align:center;padding:20px;pointer-events:none}
#empty button{pointer-events:auto;font-size:16px;padding:14px 22px}
#bar{display:flex;align-items:center;gap:10px;padding:6px 12px}
#play{width:44px;height:36px;padding:0}
#tm{font-variant-numeric:tabular-nums;color:var(--dm)}
#tlw{position:relative;height:160px;border-top:1px solid var(--ln);background:#0d0e10}
#tl{height:100%;overflow-x:scroll;overflow-y:hidden;scrollbar-width:none}
#tl::-webkit-scrollbar{display:none}
#ph{position:absolute;left:50%;top:0;bottom:0;width:2px;margin-left:-1px;background:var(--tx);pointer-events:none;z-index:5}
#tin{position:relative;height:100%}
#tin b{position:absolute;display:block;border-radius:6px;overflow:hidden;white-space:nowrap;text-overflow:ellipsis;font-size:11px;padding:0 6px;border:2px solid transparent}
#tin b.on{border-color:var(--ac)}
.cl{top:26px;height:48px;line-height:44px;background:#3a3f4b}
.ol{height:22px;line-height:18px;background:#6b4fd8}
.ml{top:132px;height:22px;line-height:18px;background:#1f7a5c}
.tk{position:absolute;top:4px;height:14px;font-size:10px;line-height:14px;color:var(--dm);font-style:normal;border-left:1px solid var(--ln);padding-left:3px}
#panel{padding:10px 12px;border-top:1px solid var(--ln);background:var(--pn);max-height:32vh;overflow:auto}
.hint{color:var(--dm);margin:4px 0}
.sl{display:flex;align-items:center;gap:10px;margin:6px 0}
.sl span{width:92px;flex:none}
.sl input{flex:1;accent-color:var(--ac)}
.sl em{width:54px;text-align:right;font-style:normal;color:var(--dm);font-variant-numeric:tabular-nums}
.chips{display:flex;flex-wrap:wrap;gap:6px;margin:6px 0}
.chip{padding:7px 11px}
.chip.on{border-color:var(--ac);color:var(--ac)}
.sw{width:30px;height:30px;border-radius:50%;padding:0;border:2px solid var(--ln)}
.sw.on{border-color:var(--ac)}
.emo{font-size:24px;padding:4px 8px}
textarea,select{width:100%;background:var(--bg);color:var(--tx);border:1px solid var(--ln);border-radius:10px;padding:8px;font:inherit;margin:4px 0;user-select:text;-webkit-user-select:text}
.ck{display:flex;align-items:center;gap:8px;margin:8px 0}
.ck input{accent-color:var(--ac);width:18px;height:18px}
nav{display:flex;overflow-x:auto;padding:6px 4px;border-top:1px solid var(--ln);scrollbar-width:none}
nav::-webkit-scrollbar{display:none}
nav button{flex:0 0 64px;display:flex;flex-direction:column;align-items:center;gap:2px;font-size:11px;color:var(--dm);background:none;border:0;padding:4px 0}
nav button i{font-style:normal;font-size:20px;line-height:26px;color:var(--tx)}
nav button.on,nav button.on i{color:var(--ac)}
#toast{position:fixed;left:50%;bottom:110px;transform:translateX(-50%);background:var(--tx);color:#111;padding:9px 14px;border-radius:20px;z-index:30;font-weight:700}
#ex{position:fixed;inset:0;background:#000d;display:flex;align-items:center;justify-content:center;z-index:20;padding:20px}
#ex .bx{background:var(--pn);border-radius:16px;padding:16px;width:100%;max-width:380px;display:flex;flex-direction:column;gap:12px}
#ex progress{width:100%;accent-color:var(--ac)}
#exv{width:100%;max-height:50vh;background:#000;border-radius:8px}
#ex .rw{display:flex;gap:8px;justify-content:flex-end}
header button{padding:8px 10px}
#pn{flex:1;min-width:0;background:none;border:0;color:var(--tx);font:800 15px Manrope,system-ui,sans-serif;padding:6px 2px;user-select:text;-webkit-user-select:text}
#mg{margin-left:auto}
#tin b.cl,#tin b.ol{padding:0 16px}
#tin u{position:absolute;top:0;bottom:0;width:16px;display:none;background:var(--ac);touch-action:none;cursor:ew-resize;z-index:2;text-decoration:none}
#tin u::after{content:'';position:absolute;left:7px;top:28%;bottom:28%;width:2px;background:#17140a}
#tin u.hl{left:0;border-radius:4px 0 0 4px}#tin u.hr{right:0;border-radius:0 4px 4px 0}
#tin b.on u,#tin b:hover u{display:block}
#tin b.lift{opacity:.85;box-shadow:0 4px 14px #000a;z-index:9}
#home{position:fixed;inset:0;background:var(--bg);z-index:15;overflow:auto;padding:calc(env(safe-area-inset-top,0px) + 16px) 16px 24px}
#home h2{margin:8px 0 16px;font-size:26px;font-weight:800}
#home .nw{width:100%;padding:16px;font-size:16px;margin-bottom:16px}
.two{display:flex;gap:10px}.two .nw{width:auto;flex:1}
.ph #tlw,.ph #bar{display:none}
#bar .chip{padding:7px 10px}#mg{margin-left:auto}
#tin s.tj{position:absolute;top:3px;width:22px;height:22px;border-radius:50%;background:var(--pn);border:1px solid var(--dm);text-decoration:none;font-size:12px;line-height:20px;text-align:center;z-index:6;cursor:pointer}
#tin s.tj.on{background:var(--ac);color:#17140a;border-color:var(--ac)}
.kd{position:absolute;bottom:1px;width:8px;height:8px;background:var(--ac);transform:rotate(45deg);pointer-events:none}
.pc{display:flex;align-items:center;gap:12px;background:var(--pn);border:1px solid var(--ln);border-radius:14px;padding:14px;margin-bottom:10px;cursor:pointer}
.pc div{flex:1;min-width:0}.pc b{display:block;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}.pc small{color:var(--dm)}
</style></head><body>
<div id="app">
<header><button id="bk">‹</button><input id="pn" maxlength="40" aria-label="Название проекта"><button id="undo">↶</button><button id="redo">↷</button><button id="sv">💾</button><button id="exb" class="pri">Экспорт</button></header>
<div id="stage"><canvas id="cv" width="720" height="1280"></canvas>
<div id="empty"><button class="pri" data-a="add">Добавить видео</button><span>Выберите ролики из галереи, чтобы начать монтаж</span></div></div>
<div id="bar"><button id="play">▶</button><span id="tm">0:00.0 / 0:00.0</span><button id="mg" class="chip on">🧲</button><button id="kf" class="chip" title="Ключевой кадр">◆</button><button id="rec" class="chip" title="Запись движения">⏺</button></div>
<div id="tlw"><div id="tl"><div id="tin"></div></div><div id="ph"></div></div>
<section id="panel" hidden></section>
<nav id="tools"></nav>
</div>
<div id="ex" hidden><div class="bx"><b id="exm">Идёт запись ролика…</b><progress id="exp" max="1" value="0"></progress><video id="exv" controls playsinline hidden></video><div class="rw"><button id="exc">Отмена</button><button id="exs" class="pri" hidden>Сохранить</button></div></div></div>
<div id="home"><h2>Мои проекты</h2><div class="two"><button class="pri nw" data-a="pnew" data-v="video">🎞 Видео</button><button class="pri nw" data-a="pnew" data-v="photo">🖼 Фото</button></div><div id="pl"></div></div>
<div id="toast" hidden></div>
<input type="file" id="fv" accept="video/*,image/*" multiple hidden><input type="file" id="fa" accept="audio/*" hidden><input type="file" id="fo" accept="video/*,image/*" hidden>
<script>
const $=s=>document.querySelector(s),esc=s=>String(s).replace(/[&<>"']/g,c=>'&#'+c.charCodeAt(0)+';'),cl=(v,a,b)=>Math.max(a,Math.min(b,v)),sleep=ms=>new Promise(r=>setTimeout(r,ms));
const R={'9:16':[720,1280],'16:9':[1280,720],'1:1':[960,960],'4:5':[864,1080],'3:4':[810,1080],'4:3':[1080,810]};
const F={none:['Оригинал',''],bw:['Ч/Б','grayscale(1) contrast(1.1)'],sepia:['Сепия','sepia(.85)'],vivid:['Яркий','saturate(1.6) contrast(1.1)'],cool:['Холод','hue-rotate(-15deg) saturate(1.1) brightness(1.03)'],warm:['Тепло','sepia(.35) saturate(1.3)'],fade:['Выцвет.','contrast(.85) brightness(1.1) saturate(.8)'],noir:['Нуар','grayscale(1) contrast(1.5) brightness(.9)']};
const TB=[['a','add','🎞','Медиа'],['a','split','✂️','Разделить'],['t','trim','⏱','Обрезка'],['t','speed','⚡','Скорость'],['t','vol','🔊','Звук'],['t','flt','🎨','Фильтры'],['t','adj','☀️','Коррекция'],['t','fx','✨','Эффекты'],['t','anim','🎬','Анимация'],['t','ovl','🗂','Наложение'],['t','tr','⇄','Переходы'],['t','draw','🖌','Рисунок'],['t','text','Aa','Текст'],['t','sub','💬','Субтитры'],['t','stk','😀','Стикеры'],['t','music','🎵','Музыка'],['t','fmt','▭','Формат'],['a','dup','⧉','Дубль'],['a','del','🗑','Удалить']];
const COL=['#ffffff','#ffc83d','#ff5a4d','#4de1a6','#4da3ff','#c77dff','#000000'],EMO=['😀','😂','😍','🔥','❤️','⭐','👍','🎉','💥','✨','😎','🙌','👀','💯','🚀','🌈'];
const PPS=56,cv=$('#cv'),g=cv.getContext('2d'),tl=$('#tl'),tin=$('#tin');
let P=null,lastSaved='',dg=null,S={clips:[],ov:[],mus:null,ratio:'9:16',mag:1},sel=null,tool=null,t=0,playing=false,hist=[],fut=[],srcs={},vids={},bbox={},last=0,prog=0,exp=null,drag=null,n=0,AC,outBlob,outExt;
const musEl=new Audio();musEl.loop=true;
const uid=()=>'i'+(++n)+Date.now().toString(36);
const lay=()=>{let s=0;return S.clips.map(c=>{s+=c.g||0;const d=(c.out-c.in)/c.speed,x={c,s,d};s+=d;return x})};
const total=()=>{const L=lay(),x=L[L.length-1];return x?x.s+x.d:0};
const act=()=>{const L=lay();return L.length?(L.find(x=>t>=x.s&&t<x.s+x.d-1e-6)||(t>=total()-1e-6?L[L.length-1]:null)):null};
const cur=()=>{if(sel&&sel.k=='c'){const c=S.clips.find(c=>c.id==sel.id);if(c)return c}const a=act();return a&&a.c};
const curO=()=>sel&&sel.k=='o'?S.ov.find(x=>x.id==sel.id):null;
const fmt=x=>{const m=Math.floor(x/60),s=x%60;return m+':'+(s<10?'0':'')+s.toFixed(1)};
function toast(m){const e=$('#toast');e.textContent=m;e.hidden=false;clearTimeout(toast.h);toast.h=setTimeout(()=>e.hidden=true,2200)}
function getVid(c){let v=vids[c.id];if(!v){if(c.img){v=vids[c.id]=new Image();v.src=srcs[c.src].url;v.readyState=4;Object.defineProperty(v,'videoWidth',{get:()=>v.naturalWidth});Object.defineProperty(v,'videoHeight',{get:()=>v.naturalHeight});v.pause=()=>{};v.play=()=>Promise.resolve();v.currentTime=0}else{v=vids[c.id]=document.createElement('video');v.src=srcs[c.src].url;v.playsInline=true;v.preload='auto'}}return v}
const snap=()=>{hist.push(JSON.stringify(S));if(hist.length>60)hist.shift();fut=[]};
const exists=s=>s.k=='c'?S.clips.some(c=>c.id==s.id):s.k=='o'?S.ov.some(o=>o.id==s.id):!!S.mus;
function all(){pause();t=cl(t,0,total());$('#mg').classList.toggle('on',!!S.mag);document.body.classList.toggle('ph',S.kind=='photo');buildTools();$('#exb').textContent=S.kind=='photo'?'Скачать':'Экспорт';if(sel&&!exists(sel))sel=null;setRatio();sMus();renderTL();renderPanel();setScroll()}
function undo(){if(!hist.length)return;fut.push(JSON.stringify(S));S=JSON.parse(hist.pop());all()}
function redo(){if(!fut.length)return;hist.push(JSON.stringify(S));S=JSON.parse(fut.pop());all()}
function setRatio(){const[W,H]=R[S.ratio];if(cv.width!=W||cv.height!=H){cv.width=W;cv.height=H}fit()}
function fit(){const st=$('#stage'),bw=st.clientWidth-20,bh=st.clientHeight-8,r=cv.width/cv.height;let w=bw,h=w/r;if(h>bh){h=bh;w=h*r}cv.style.width=Math.max(w,0)+'px';cv.style.height=Math.max(h,0)+'px'}
function sMus(){if(S.mus){const u=srcs[S.mus.id].url;if(musEl.getAttribute('src')!=u)musEl.src=u;musEl.volume=S.mus.vol}else{musEl.pause();musEl.removeAttribute('src')}}
function setScroll(){const x=t*PPS;if(Math.abs(tl.scrollLeft-x)>.5){prog=1;tl.scrollLeft=x;setTimeout(()=>prog=0,80)}}
/* ---------- playback ---------- */
function play(){if(!S.clips.length)return;if(t>=total()-.05)t=0;playing=true;last=performance.now();if(S.mus){musEl.currentTime=t%(musEl.duration||1e9);musEl.play().catch(()=>{})}$('#play').textContent='⏸'}
function pause(){playing=false;if(recOn){recOn=0;$('#rec').classList.remove('on')}musEl.pause();$('#play').textContent='▶'}
const fade=a=>a.c.fade?cl(Math.min((t-a.s)/.4,(a.s+a.d-t)/.4),0,1):1;
function sync(){const a=act();Object.keys(vids).forEach(id=>{if(!a||a.c.id!=id)vids[id].pause()});if(!a)return;const c=a.c,v=getVid(c),lt=c.in+(t-a.s)*c.speed;
 v.volume=cl(c.vol*fade(a),0,1);
 if(playing){v.playbackRate=c.speed;if(v.paused){v.currentTime=lt;v.play().catch(()=>{})}else if(Math.abs(v.currentTime-lt)>.3)v.currentTime=lt}
 else{v.pause();if(Math.abs(v.currentTime-lt)>.03)v.currentTime=lt}}
const fstr=c=>`${F[c.filter][1]} brightness(${1+c.b/100}) contrast(${1+c.c/100}) saturate(${1+c.s/100})`;
function draw(){const W=cv.width,H=cv.height;g.globalAlpha=1;g.fillStyle='#000';g.fillRect(0,0,W,H);const a=act();
 if(a){const c=a.c,v=getVid(c);if(v.readyState>=2&&v.videoWidth){const odd=c.rot%2,bw=odd?H:W,bh=odd?W:H,vw=v.videoWidth,vh=v.videoHeight,s=(c.fit?Math.min:Math.max)(bw/vw,bh/vh);
  drawClip(a,v,W,H,s,vw,vh);trans(a,W,H);cap(a,W,H)}}
 S.ov.forEach(o=>{if(o.type=='f'&&t>=o.s&&t<o.e)fxApply(o)});(S.ink||[]).forEach(k=>{g.strokeStyle=k.c;g.lineWidth=k.w*W/540;g.lineCap=g.lineJoin='round';g.beginPath();k.p.forEach((q,i)=>i?g.lineTo(q[0]*W,q[1]*H):g.moveTo(q[0]*W,q[1]*H));if(k.p.length==1)g.lineTo(k.p[0][0]*W+.1,k.p[0][1]*H);g.stroke()});
 S.ov.forEach(o=>{if(t<o.s||t>=o.e){delete bbox[o.id];return}if(o.type=='f'){delete bbox[o.id];return}if(o.type=='m'){drawM(o);return}
  const fs=o.size*W/540;g.font=`800 ${fs}px "${o.font||'Manrope'}",sans-serif`;g.textAlign='center';g.textBaseline='middle';
  const ls=o.text.split('\n'),lh=fs*1.2,w=Math.max(...ls.map(l=>g.measureText(l).width),fs*.5),h=ls.length*lh,p=fs*.3,K=kfAt(o),cx=K.x*W,cy=K.y*H,b=bbox[o.id]={x:cx-w/2-p,y:cy-h/2-p,w:w+2*p,h:h+2*p};
  const A=oanim(o);g.save();g.globalAlpha=A.a*K.a;g.translate(cx+A.dx*W,cy+A.dy*H);g.rotate(A.r+K.r);g.scale(A.k*K.k,A.k*K.k);g.translate(-cx,-cy);if(o.bg){g.fillStyle='rgba(0,0,0,.65)';if(g.roundRect){g.beginPath();g.roundRect(b.x,b.y,b.w,b.h,fs*.25);g.fill()}else g.fillRect(b.x,b.y,b.w,b.h)}
  ls.forEach((l,i)=>{const y=cy-h/2+lh*(i+.5);if(!o.bg&&o.type=='t'){g.lineWidth=fs*.14;g.lineJoin='round';g.strokeStyle='rgba(0,0,0,.55)';g.strokeText(l,cx,y)}g.fillStyle=o.col||'#fff';g.fillText(l,cx,y)});g.restore();
  if(!exp&&sel&&sel.id==o.id)drawSel(b)})}
function tick(now){const dt=Math.min((now-last)/1000,.1);last=now;
 if(playing){t+=dt;if(stopAt&&t>=stopAt){stopAt=0;pause()}const T=total();if(t>=T){t=T;pause();setScroll();if(asr)stopAsr();if(exp)setTimeout(()=>exp&&exp.rec.state=='recording'&&exp.rec.stop(),300)}else setScroll()}
 sync();syncM();draw();$('#tm').textContent=fmt(t)+' / '+fmt(total());if(exp)$('#exp').value=total()?t/total():0;requestAnimationFrame(tick)}
/* ---------- timeline ---------- */
function renderTL(){const L=lay(),h=tl.clientWidth/2,T=total();$('#empty').hidden=S.clips.length>0;
 let s=`<div style="width:${T*PPS+h*2}px;height:100%;position:relative">`;
 for(let i=0;i<=Math.ceil(T);i++)s+=`<i class="tk" style="left:${h+i*PPS}px">${i%2?'':Math.floor(i/60)+':'+('0'+i%60).slice(-2)}</i>`;
 L.forEach(x=>s+=`<b class="cl${sel&&sel.id==x.c.id?' on':''}" data-k="c" data-id="${x.c.id}" style="left:${h+x.s*PPS}px;width:${Math.max(x.d*PPS-3,6)}px">${x.d.toFixed(1)}с ${esc(x.c.name)}${HD}</b>`);
 L.forEach((x,i)=>{if(i&&!x.c.g)s+=`<s class="tj${x.c.tr?' on':''}" data-j="${x.c.id}" style="left:${h+x.s*PPS-11}px">⇄</s>`});
 S.ov.forEach((o,i)=>s+=`<b class="ol${sel&&sel.id==o.id?' on':''}" data-k="o" data-id="${o.id}" style="top:${80+(i%2)*24}px;left:${h+o.s*PPS}px;width:${Math.max((o.e-o.s)*PPS-3,10)}px">${o.type=='t'?'Aa ':''}${esc(o.text)}${(o.kf||[]).map(q=>`<em class="kd" style="left:${(q.t-o.s)*PPS-4}px"></em>`).join('')}${HD}</b>`);
 if(S.mus)s+=`<b class="ml${sel&&sel.k=='m'?' on':''}" data-k="m" data-id="m" style="left:${h}px;width:${Math.max(T*PPS,10)}px">🎵 ${esc(S.mus.name)}</b>`;
 tin.innerHTML=s+'</div>';setScroll()}
tl.addEventListener('scroll',()=>{if(prog||playing)return;t=cl(tl.scrollLeft/PPS,0,total())});
tl.addEventListener('touchstart',()=>{if(playing)pause()},{passive:true});
tl.addEventListener('click',e=>{if(e.target.closest('[data-k]'))return;const j=e.target.closest('[data-j]');if(j){sel={k:'c',id:j.dataset.j};tool='tr';renderTL();return renderPanel()}sel=null;renderTL();renderPanel()});
tl.addEventListener('touchmove',e=>{if(dg&&dg.on)e.preventDefault()},{passive:false});
/* ---------- panel ---------- */
const sl=(k,l,mn,mx,st,v,u='')=>`<label class="sl"><span>${l}</span><input type="range" data-k="${k}" min="${mn}" max="${mx}" step="${st}" value="${v}"><em data-u="${u}">${(+v).toFixed(st<1?1:0)}${u}</em></label>`;
const ck=(k,l,v)=>`<label class="ck"><input type="checkbox" data-k="${k}" ${v?'checked':''}>${l}</label>`;
const chip=(a,v,l,on)=>`<button class="chip${on?' on':''}" data-a="${a}" data-v="${v}">${l}</button>`;
function timing(o){const T=Math.max(total(),.5);return sl('os','Появление',0,T,.1,o.s,'с')+sl('oe','Исчезновение',0,T,.1,o.e,'с')+'<p class="hint">Перетащите объект на экране, чтобы переместить</p><button data-a="del">Удалить</button>'}
function renderPanel(){const p=$('#panel'),c=cur(),o=curO();let h='';
 document.querySelectorAll('#tools button').forEach(b=>b.classList.toggle('on',b.dataset.t==tool));
 const needC=['trim','speed','vol','flt','adj','fx'].includes(tool);
 if(needC&&!c)h='<p class="hint">Сначала добавьте видео</p>';
 else if(tool=='trim')h=sl('in','Начало',0,srcs[c.src].d,.1,c.in,'с')+sl('out','Конец',0,srcs[c.src].d,.1,c.out,'с');
 else if(tool=='speed')h=sl('speed','Скорость',.25,4,.05,c.speed,'×')+'<div class="chips">'+[.5,1,1.5,2,3].map(v=>chip('sp',v,v+'×',c.speed==v)).join('')+'</div>';
 else if(tool=='vol')h=sl('vol','Громкость',0,100,5,c.vol*100,'%')+ck('fade','Плавное появление и затухание',c.fade);
 else if(tool=='flt')h='<div class="chips">'+Object.keys(F).map(k=>chip('f',k,F[k][0],c.filter==k)).join('')+'</div>';
 else if(tool=='adj')h=sl('b','Яркость',-100,100,5,c.b)+sl('c','Контраст',-100,100,5,c.c)+sl('s','Насыщенность',-100,100,5,c.s);
 else if(tool=='fmt'){h='<div class="chips">'+Object.keys(R).map(k=>chip('ratio',k,k,S.ratio==k)).join('')+'</div>';if(c)h+=sl('z','Масштаб',1,4,.05,c.z||1,'×')+'<p class="hint">Двигайте кадр пальцем, чтобы изменить обрезку</p>'+ck('fit','Вписать целиком (без обрезки)',c.fit)+ck('flip','Отразить по горизонтали',c.flip)+'<button data-a="rot">Повернуть на 90°</button>'}
 else if(tool=='text'||tool=='sub'){h=tool=='sub'?SUBH:'<button class="pri" data-a="addtext">Добавить текст</button>';if(o&&o.type=='t'){h+=`<textarea data-k="text" rows="2">${esc(o.text)}</textarea><select data-k="font">${FONTS.map(f=>`<option value="${f[0]}"${o.font==f[0]?' selected':''}>${f[1]}</option>`).join('')}</select><div class="chips">${COL.map(k=>`<button class="sw${o.col==k?' on':''}" data-a="col" data-v="${k}" style="background:${k}"></button>`).join('')}</div>${ck('bg','Подложка',o.bg)}${sl('size','Размер',20,160,2,o.size)}${timing(o)}`}}
 else if(tool=='stk'){h='<div class="chips">'+EMO.map(e=>`<button class="emo" data-a="stk" data-v="${e}">${e}</button>`).join('')+'</div>';if(o&&o.type=='s')h+=sl('size','Размер',40,320,5,o.size)+timing(o)}
 else if(tool=='fx'){const f=o&&o.type=='f'?o:null;h='<div class="chips">'+FXL2.map(x=>chip('fxl',x[0],x[1],f&&f.fx==x[0])).join('')+'</div>'+(f?sl('fxk','Сила',.2,2,.1,f.k||1)+timing(f):'<p class="hint">Нажмите на эффект, он появится на ленте. Тяните его за края, чтобы обрезать, и двигайте, чтобы перенести.</p>')}
 else if(tool=='anim'){h=o?'<p class="hint">Вход</p><div class="chips">'+chs('ai',AN_I,o.ai)+'</div><p class="hint">Выход</p><div class="chips">'+chs('ao',AN_O,o.ao)+'</div><p class="hint">Постоянная</p><div class="chips">'+chs('al',AN_L,o.al)+'</div><button data-a="kfclr">Убрать ключевые кадры</button><p class="hint">Своя анимация: кнопки ◆ и ⏺ рядом с магнитом</p>':c?'<p class="hint">Движение камеры на весь клип</p><div class="chips">'+chs('ca',AN_C,c.an)+'</div><p class="hint">Чтобы анимировать текст или стикер, выберите его</p>':'<p class="hint">Выберите клип, текст или стикер</p>'}
 else if(tool=='tr'){const L=lay(),i=L.findIndex(x=>x.c==c);h=!c?'<p class="hint">Сначала добавьте видео</p>':i<1||c.g?'<p class="hint">Переход ставится между двумя соседними клипами. Выберите второй клип.</p>':`<p class="hint">Переход перед клипом «${esc(c.name)}»</p><div class="chips">${chs('tr',TRL,c.tr)}</div>`+(c.tr?sl('td','Длительность',.2,2,.1,c.td||.6,'с'):'')+'<button class="pri" data-a="trp">Просмотр</button>'}
 else if(tool=='ovl'){h='<button class="pri" data-a="addm">Добавить видео или фото</button>';if(o&&o.type=='m')h+=sl('mw','Размер',5,150,1,Math.round(o.w*100),'%')+sl('mop','Прозрачность',5,100,1,Math.round((o.op==null?1:o.op)*100),'%')+'<div class="chips">'+BM.map(x=>chip('bm',x[0],x[1],(o.bm||'source-over')==x[0])).join('')+'</div>'+timing(o)}
 else if(tool=='draw')h=sl('bw','Толщина',2,40,1,bw)+'<div class="chips">'+COL.map(k=>`<button class="sw${bc==k?' on':''}" data-a="bc" data-v="${k}" style="background:${k}"></button>`).join('')+'</div><p class="hint">Рисуйте пальцем по фото</p><button data-a="clr">Очистить рисунок</button>';
 else if(tool=='music'){h=S.mus?`<p class="hint">🎵 ${esc(S.mus.name)}</p>${sl('mvol','Громкость',0,100,5,S.mus.vol*100,'%')}<button data-a="mdel">Убрать музыку</button>`:'<button class="pri" data-a="addmusic">Выбрать аудиофайл</button>'}
 p.innerHTML=h;p.hidden=!h;if(S.kind=='photo')p.querySelectorAll('[data-k=os],[data-k=oe]').forEach(x=>x.closest('label').remove())}
const PH=['add','flt','adj','fx','text','stk','ovl','draw','fmt','del'];
const buildTools=()=>{const ph=S.kind=='photo';$('#tools').innerHTML=TB.filter(b=>ph?PH.includes(b[1]):b[1]!='draw').map(b=>{const m=ph&&b[1]=='add';return `<button data-${b[0]=='a'?'a':'t'}="${b[1]}"><i>${m?'🖼':b[2]}</i>${m?'Фото':b[3]}</button>`}).join('')};
$('#panel').addEventListener('pointerdown',e=>{if(e.target.dataset.k)snap()});
$('#panel').addEventListener('input',e=>{const el=e.target,k=el.dataset.k;if(!k)return;const v=el.type=='checkbox'?+el.checked:el.type=='range'?+el.value:el.value,c=cur(),o=curO(),em=el.nextElementSibling;
 if(em&&em.tagName=='EM')em.textContent=(+v).toFixed(el.step<1?1:0)+em.dataset.u;
 if(c&&k=='in')c.in=Math.min(v,c.out-.2);else if(c&&k=='out')c.out=Math.max(v,c.in+.2);else if(c&&k=='speed')c.speed=v;else if(c&&k=='vol')c.vol=v/100;
 else if(c&&['b','c','s','z','fade','fit','flip'].includes(k))c[k]=v;
 else if(o&&k=='text')o.text=v;else if(o&&['font','bg','size'].includes(k))o[k]=v;
 else if(o&&k=='os')o.s=Math.min(v,o.e-.1);else if(o&&k=='oe')o.e=Math.max(v,o.s+.1);
 else if(k=='mvol'&&S.mus){S.mus.vol=v/100;sMus()}else if(k=='bw')bw=v;else if(o&&k=='fxk')o.k=v;else if(o&&k=='mw')o.w=v/100;else if(o&&k=='mop')o.op=v/100;else if(c&&k=='td')c.td=v;
 if(c&&(k=='in'||k=='out')){const x=lay().find(x=>x.c==c);t=k=='in'?x.s:Math.max(x.s,x.s+x.d-.05)}
 t=cl(t,0,total());renderTL()});
/* ---------- actions ---------- */
document.addEventListener('click',async e=>{const b=e.target.closest('[data-a],[data-t]');if(!b)return;const a=b.dataset.a,v=b.dataset.v,c=cur(),o=curO();
 if(b.dataset.t){tool=tool==b.dataset.t?null:b.dataset.t;return renderPanel()}
 if(a=='add')return $('#fv').click();
 if(a=='pnew')return openProj(null,v);
 if(a=='auto')return autoSub();
 if(a=='trp')return trPrev(c);
 if(a=='addm')return $('#fo').click();
 if(a=='kfclr'){if(o){snap();o.kf=[];renderTL()}return}
 if(a=='pdel'){if(b.dataset.c){const p=await dbq('p','get',v);for(const i of(p&&p.src)||[])await dbq('b','delete',i);await dbq('p','delete',v);return renderHome()}b.dataset.c=1;b.textContent='Удалить?';return}
 if(a=='addsub'||a=='mksub'){if(!S.clips.length)return toast('Сначала добавьте видео');const ls=a=='mksub'?$('#subtxt').value.split('\n').map(x=>x.trim()).filter(Boolean):['Субтитр'],T=total();if(!ls.length)return toast('Введите текст субтитров');snap();let s=Math.min(t,Math.max(0,T-.5)),i0=S.ov.length;
  ls.forEach(x=>{if(s>=T-.05)return;const e=Math.min(s+2.5,T);S.ov.push({id:uid(),type:'t',sub:1,text:x,font:'Manrope',size:40,col:'#ffffff',bg:1,x:.5,y:.82,s,e});s=e});
  if(S.ov[i0])sel={k:'o',id:S.ov[i0].id};renderTL();return renderPanel()}
 if(a=='addmusic')return $('#fa').click();
 if(a=='addtext'||a=='stk'){if(!S.clips.length)return toast('Сначала добавьте видео');snap();const T=total(),s=Math.min(t,Math.max(0,T-1)),ov=a=='stk'?{type:'s',text:v,size:120,col:'#fff'}:{type:'t',text:'Ваш текст',font:'Manrope',size:56,col:'#ffffff',bg:0};
  S.ov.push({id:uid(),x:.5,y:.5,s:s,e:Math.min(s+3,T),...ov});sel={k:'o',id:S.ov[S.ov.length-1].id};renderTL();return renderPanel()}
 if(a=='split'){const x=act();if(!x)return;const lt=x.c.in+(t-x.s)*x.c.speed;if(lt<x.c.in+.1||lt>x.c.out-.1)return toast('Поставьте указатель внутрь клипа');snap();const c2={...x.c,id:uid(),in:lt,g:0};x.c.out=lt;S.clips.splice(S.clips.indexOf(x.c)+1,0,c2);sel=null;return all()}
 if(a=='dup'){if(!c)return;snap();S.clips.splice(S.clips.indexOf(c)+1,0,{...c,id:uid(),g:0});return all()}
 if(a=='del'){snap();if(o)S.ov=S.ov.filter(x=>x!=o);else if(sel&&sel.k=='m')S.mus=null;else if(c)S.clips=S.clips.filter(x=>x!=c);else{hist.pop();return}sel=null;return all()}
 if(a=='mdel'){snap();S.mus=null;sel=null;return all()}
 snap();
 if(a=='sp'&&c)c.speed=+v;else if(a=='f'&&c)c.filter=v;else if(a=='rot'&&c)c.rot=(c.rot+1)%4;else if(a=='col'&&o)o.col=v;else if(a=='ratio')S.ratio=v;else if(a=='fx'&&c)c.fx=v;else if(a=='ai'&&o)o.ai=v;else if(a=='ao'&&o)o.ao=v;else if(a=='al'&&o)o.al=v;else if(a=='ca'&&c)c.an=v;else if(a=='bc')bc=v;else if(a=='clr')S.ink=[];else if(a=='tr'&&c)c.tr=v;else if(a=='bm'&&o)o.bm=v;
 else if(a=='fxl'){const f=o&&o.type=='f'?o:null,nm=FXL2.find(x=>x[0]==v)[1];if(f){f.fx=v;f.text='✨ '+nm}else{const T=total(),s=Math.min(t,Math.max(0,T-.5)),n2={id:uid(),type:'f',fx:v,k:1,text:'✨ '+nm,s,e:Math.min(s+3,T)};S.ov.push(n2);sel={k:'o',id:n2.id}}}
 t=cl(t,0,total());setRatio();renderTL();renderPanel()});
$('#fv').onchange=async e=>{for(const f of e.target.files){const url=URL.createObjectURL(f),v=document.createElement('video');v.preload='metadata';v.src=url;await new Promise(r=>{v.onloadedmetadata=r;v.onerror=r});
 if(!isFinite(v.duration)){toast('Не удалось открыть '+f.name);continue}
 const id=uid();srcs[id]={url,d:v.duration};P.src.push(id);dbq('b','put',{blob:f,d:v.duration},id);snap();if(!S.clips.length)S.ratio=v.videoWidth>=v.videoHeight?'16:9':'9:16';
 S.clips.push({id:uid(),src:id,name:f.name.replace(/\.[^.]+$/,''),in:0,out:v.duration,speed:1,vol:1,filter:'none',b:0,c:0,s:0,fit:0,rot:0,flip:0,fade:0})}
 e.target.value='';setRatio();renderTL();renderPanel()};
$('#fa').onchange=e=>{const f=e.target.files[0];if(!f)return;const id=uid();srcs[id]={url:URL.createObjectURL(f)};P.src.push(id);dbq('b','put',{blob:f},id);snap();S.mus={id,name:f.name.replace(/\.[^.]+$/,''),vol:.8};sel={k:'m',id:'m'};e.target.value='';sMus();renderTL();renderPanel()};
$('#play').onclick=()=>playing?pause():play();
$('#undo').onclick=undo;$('#redo').onclick=redo;
/* canvas: drag overlays, tap to play */
cv.addEventListener('pointerdown',e=>{if(tool=='draw')return;const r=cv.getBoundingClientRect(),px=(e.clientX-r.left)*cv.width/r.width,py=(e.clientY-r.top)*cv.height/r.height;
 const hit=[...S.ov].reverse().find(o=>{const b=bbox[o.id];return t>=o.s&&t<o.e&&b&&px>=b.x&&px<=b.x+b.w&&py>=b.y&&py<=b.y+b.h});
 const cr=cornerHit(px,py);if(cr=='del'){snap();S.ov=S.ov.filter(x=>x.id!=sel.id);sel=null;renderTL();renderPanel();return}drag={mode:cr,hit:cr?curO():hit,sx:e.clientX,sy:e.clientY,lx:e.clientX,ly:e.clientY,moved:0,sn:0};
 if(hit){sel={k:'o',id:hit.id};if(tool!='anim')tool=toolFor(hit);renderTL();renderPanel()}
 cv.setPointerCapture(e.pointerId)});
cv.addEventListener('pointermove',e=>{if(!drag)return;if(Math.hypot(e.clientX-drag.sx,e.clientY-drag.sy)>5)drag.moved=1;
 if(drag.hit&&drag.moved){if(!drag.sn){snap();drag.sn=1}const r=cv.getBoundingClientRect(),o=drag.hit;moveO(o,(e.clientX-drag.lx)/r.width,(e.clientY-drag.ly)/r.height,drag.mode)}
 drag.lx=e.clientX;drag.ly=e.clientY});
cv.addEventListener('pointerup',()=>{if(drag&&!drag.moved&&!drag.hit&&S.kind!='photo')playing?pause():play();drag=null});
/* ---------- export ---------- */
function wire(el){if(!el._g){const s=AC.createMediaElementSource(el),gn=AC.createGain();s.connect(gn);gn.connect(AC.destination);el._g=gn}}
function hideEx(){$('#ex').hidden=true;$('#exv').pause();$('#exv').removeAttribute('src')}
$('#exb').onclick=async()=>{if(S.kind=='photo')return exportPhoto();
 if(!S.clips.length)return toast('Сначала добавьте видео');
 if(!window.MediaRecorder)return toast('Экспорт не поддерживается в этом браузере');
 pause();sel=null;renderTL();renderPanel();
 try{AC=AC||new(window.AudioContext||window.webkitAudioContext)();await AC.resume();
  const dest=AC.createMediaStreamDestination(),els=S.clips.filter(c=>!c.img).map(getVid);if(S.mus)els.push(musEl);
  els.forEach(el=>{wire(el);el._g.connect(dest)});
  const cs=cv.captureStream(30);dest.stream.getAudioTracks().forEach(x=>cs.addTrack(x));
  const mt=['video/mp4;codecs=avc1.42E01E,mp4a.40.2','video/mp4','video/webm;codecs=vp9,opus','video/webm'].find(m=>MediaRecorder.isTypeSupported(m))||'',
   rec=new MediaRecorder(cs,mt?{mimeType:mt,videoBitsPerSecond:5e6}:{}),ch=[];
  rec.ondataavailable=e=>e.data.size&&ch.push(e.data);
  const me=exp={rec,cancel:false};
  rec.onstop=()=>{els.forEach(el=>{try{el._g.disconnect(dest)}catch(_){}});exp=null;if(me.cancel)return;
   const type=(rec.mimeType||mt||'video/webm').split(';')[0];outExt=type.includes('mp4')?'mp4':'webm';outBlob=new Blob(ch,{type});
   $('#exm').textContent='Готово!';$('#exp').hidden=true;const v=$('#exv');v.src=URL.createObjectURL(outBlob);v.hidden=false;$('#exs').hidden=false;$('#exc').textContent='Закрыть'};
  $('#exm').textContent='Идёт запись ролика…';$('#exp').hidden=false;$('#exp').value=0;$('#exv').hidden=true;$('#exs').hidden=true;$('#exc').textContent='Отмена';$('#ex').hidden=false;
  t=0;setScroll();await sleep(700);if(me.cancel){exp=null;return}
  rec.start(250);play()}catch(err){exp=null;hideEx();toast('Не удалось начать экспорт')}};
$('#exc').onclick=()=>{if(exp){exp.cancel=true;pause();if(exp.rec.state=='recording')exp.rec.stop();else exp=null}hideEx()};
$('#exs').onclick=async()=>{try{const d=await(window.claude&&window.claude.use('downloads'));if(!d)return shareBlob(outBlob,'montage.'+outExt);await d.save({filename:'montage.'+outExt,data:outBlob})}catch(e){if(!e||e.code!='declined')toast('Не удалось сохранить файл')}};
new ResizeObserver(()=>{fit();renderTL()}).observe($('#stage'));
new ResizeObserver(()=>renderTL()).observe(tl);
const HD='<u class="hl" data-h="l"></u><u class="hr" data-h="r"></u>',SUBH='<p class="hint">Добавьте строку на позицию указателя или вставьте весь текст: одна строка — один субтитр.</p><button class="pri" data-a="addsub">Добавить субтитр</button><textarea id="subtxt" rows="3" placeholder="Каждая строка — отдельный субтитр"></textarea><button data-a="mksub">Создать из строк</button><p class="hint">Автосубтитры: ролик проиграется со звуком, речь распознаётся в Chrome.</p><select id="asl"><option value="ru-RU">Русский</option><option value="en-US">English</option><option value="uk-UA">Українська</option><option value="de-DE">Deutsch</option><option value="es-ES">Español</option></select><button class="pri" data-a="auto">🎙 Авто-субтитры</button>';
/* магнит и перетаскивание на ленте */
function sn(p,ex){if(!S.mag)return p;const P2=[0,dg?dg.pt:t,total()];lay().forEach(x=>{if(x.c!=ex)P2.push(x.s,x.s+x.d)});S.ov.forEach(o=>{if(o!=ex)P2.push(o.s,o.e)});let b=p,m=12/PPS;P2.forEach(q=>{if(Math.abs(q-p)<m){m=Math.abs(q-p);b=q}});return b}
function begin(){snap();dg.pt=t;const it=dg.it,x=it&&dg.k=='c'?lay().find(x=>x.c==it):0;if(it)dg.o=dg.k=='c'?{s:x.s,d:x.d,i:it.in,u:it.out}:{s:it.s,e:it.e}}
function dgMove(dt){const d=dg,it=d.it,o=d.o,h=tl.clientWidth/2;if(!it||!o)return;
 if(d.k=='c'){const sd=srcs[it.src].d;
  if(d.h=='l'){const p=sn(o.s+dt,it);it.in=cl(o.i+(p-o.s)*it.speed,0,it.out-.2);const x=(it.in-o.i)/it.speed;d.b.style.transform=`translateX(${x*PPS}px)`;d.b.style.width=Math.max((o.d-x)*PPS-3,6)+'px';t=o.s}
  else if(d.h=='r'){const p=sn(o.s+o.d+dt,it);it.out=cl(o.u+(p-o.s-o.d)*it.speed,it.in+.2,sd);const nd=(it.out-it.in)/it.speed;d.b.style.width=Math.max(nd*PPS-3,6)+'px';t=o.s+nd-.05}
  else{d.dt=dt;d.b.style.transform=`translateX(${dt*PPS}px)`}}
 else{const len=o.e-o.s,T=total();
  if(d.h=='l')it.s=cl(sn(o.s+dt,it),0,it.e-.1);
  else if(d.h=='r')it.e=cl(sn(o.e+dt,it),it.s+.1,Math.max(T,it.s+.1));
  else{let ns=cl(o.s+dt,0,Math.max(T-len,0));const c=[sn(ns,it),sn(ns+len,it)-len].filter(v=>v!=ns).sort((a,b)=>Math.abs(a-ns)-Math.abs(b-ns));if(c.length)ns=cl(c[0],0,Math.max(T-len,0));it.s=ns;it.e=ns+len}
  d.b.style.left=h+it.s*PPS+'px';d.b.style.width=Math.max((it.e-it.s)*PPS-3,10)+'px'}}
function drop(d){const c=d.it;if(Math.abs(d.dt||0)<.05)return;const old=lay(),ts=d.o.s+d.dt,mid=ts+d.o.d/2,i=old.filter(x=>x.c!=c&&x.s+x.d/2<mid).length;
 S.clips=S.clips.filter(x=>x!=c);S.clips.splice(i,0,c);c.g=0;
 if(!S.mag){const x=lay().find(x=>x.c==c);c.g=Math.max(0,Math.round((ts-x.s)*10)/10)}}
tin.addEventListener('pointerdown',e=>{const b=e.target.closest('b[data-k]');if(!b)return;const k=b.dataset.k,id=b.dataset.id,hd=e.target.dataset.h;
 sel={k,id};if(k=='o'){const o=curO();if(tool!='anim')tool=toolFor(o)}else if(k=='m')tool='music';
 tin.querySelectorAll('b.on').forEach(x=>x.classList.remove('on'));b.classList.add('on');renderPanel();
 const it=k=='c'?S.clips.find(x=>x.id==id):k=='o'?S.ov.find(x=>x.id==id):null;if(!it)return;
 dg={b,k,it,h:hd,x0:e.clientX,y0:e.clientY,touch:e.pointerType!='mouse',on:!!hd,pid:e.pointerId};
 if(hd)begin();else if(dg.touch)dg.tm=setTimeout(()=>{if(!dg)return;dg.on=true;b.classList.add('lift');navigator.vibrate&&navigator.vibrate(15);begin()},350);
 try{b.setPointerCapture(e.pointerId)}catch(_){}});
tin.addEventListener('pointermove',e=>{if(!dg||e.pointerId!=dg.pid)return;const dx=e.clientX-dg.x0;
 if(!dg.on){if(Math.abs(dx)+Math.abs(e.clientY-dg.y0)<=(dg.touch?10:4))return;if(dg.touch){clearTimeout(dg.tm);return}dg.on=true;dg.b.classList.add('lift');begin()}
 dgMove(dx/PPS)});
const dend=(e,ok)=>{if(!dg||e.pointerId!=dg.pid)return;clearTimeout(dg.tm);const d=dg;dg=null;if(!d.on)return;if(ok&&d.k=='c'&&!d.h)drop(d);t=cl(t,0,total());renderTL();renderPanel()};
tin.addEventListener('pointerup',e=>dend(e,1));tin.addEventListener('pointercancel',e=>dend(e,0));
$('#mg').onclick=()=>{S.mag=S.mag?0:1;$('#mg').classList.toggle('on',!!S.mag);toast(S.mag?'Магнит включён':'Магнит выключен')};
/* проекты */
const idb=new Promise(r=>{try{const q=indexedDB.open('vedit',1);q.onupgradeneeded=()=>{q.result.createObjectStore('p',{keyPath:'id'});q.result.createObjectStore('b')};q.onsuccess=()=>r(q.result);q.onerror=()=>r(null)}catch(_){r(null)}});
async function dbq(st,m,...a){const d=await idb;if(!d)return;return new Promise(r=>{try{const q=d.transaction(st,m=='get'||m=='getAll'?'readonly':'readwrite').objectStore(st)[m](...a);q.onsuccess=()=>r(q.result);q.onerror=()=>r()}catch(_){r()}})}
async function renderHome(){const L=((await dbq('p','getAll'))||[]).sort((a,b)=>b.upd-a.upd);
 $('#pl').innerHTML=L.length?L.map(p=>`<div class="pc" data-p="${p.id}"><div><b>${p.kind=='photo'?'🖼 ':'🎞 '}${esc(p.name)}</b><small>${p.n} клип. · ${fmt(p.dur)} · ${new Date(p.upd).toLocaleDateString('ru')}</small></div><button data-a="pdel" data-v="${p.id}">🗑</button></div>`).join(''):'<p class="hint">Пока нет проектов. Создайте первый.</p>'}
$('#pl').addEventListener('click',e=>{if(e.target.closest('button'))return;const c=e.target.closest('.pc');if(c)openProj(c.dataset.p)});
async function openProj(id,kind){pause();const p=id?await dbq('p','get',id):null;srcs={};vids={};hist=[];fut=[];t=0;sel=null;tool=null;
 if(p){P={id:p.id,name:p.name,src:p.src||[]};S=p.S}else{const n0=((await dbq('p','getAll'))||[]).length;P={id:uid(),name:'Проект '+(n0+1),src:[]};S={clips:[],ov:[],mus:null,ratio:'9:16',mag:1,kind:kind||'video'}}
 for(const i of P.src){const r=await dbq('b','get',i);if(r)srcs[i]={url:URL.createObjectURL(r.blob),d:r.d}}
 S.clips=S.clips.filter(c=>srcs[c.src]);if(S.mus&&!srcs[S.mus.id])S.mus=null;
 $('#pn').value=P.name;$('#home').hidden=true;lastSaved=JSON.stringify(S);all()}
async function save(q){if(!P)return;if(!await idb)return toast('Сохранение недоступно в этом браузере');lastSaved=JSON.stringify(S);await dbq('p','put',{id:P.id,name:P.name,upd:Date.now(),S:JSON.parse(lastSaved),n:S.clips.length,dur:total(),src:P.src,kind:S.kind});if(!q)toast('Проект сохранён')}
$('#pn').oninput=e=>{if(P)P.name=e.target.value};
$('#sv').onclick=()=>save();
$('#bk').onclick=async()=>{if(exp)return;pause();if(S.clips.length)await save(true);P=null;$('#home').hidden=false;renderHome()};
document.addEventListener('visibilitychange',()=>{if(document.hidden&&P&&S.clips.length)save(true)});
setInterval(()=>{if(P&&S.clips.length&&JSON.stringify(S)!=lastSaved)save(true)},8000);
const FXL=[['','Нет'],['blur','Размытие'],['vig','Виньетка'],['grain','Зерно'],['glitch','Глитч'],['pixel','Пиксели'],['shake','Тряска'],['pulse','Пульс']],AN_I=[['','Нет'],['fade','Появление'],['slide','Сдвиг'],['pop','Пружина'],['spin','Вращение']],AN_O=[['','Нет'],['fade','Затухание'],['slide','Сдвиг'],['pop','Сжатие']],AN_L=[['','Нет'],['pulse','Пульс'],['wobble','Покачивание'],['float','Парение']],AN_C=[['','Нет'],['zin','Приближение'],['zout','Отдаление'],['pl','Панорама ←'],['pr','Панорама →']];
const chs=(a,L,cu)=>L.map(x=>chip(a,x[0],x[1],(cu||'')==x[0])).join('');
let bc='#ffffff',bw=8,ink=null,pl=null,asr=null;
const NZ=document.createElement('canvas'),FX=document.createElement('canvas');NZ.width=NZ.height=128;
(()=>{const x=NZ.getContext('2d'),d=x.createImageData(128,128);for(let i=0;i<d.data.length;i+=4){d.data[i]=d.data[i+1]=d.data[i+2]=Math.random()*255;d.data[i+3]=255}x.putImageData(d,0,0)})();
function oanim(o){const r={a:1,dx:0,dy:0,r:0,k:1};if(S.kind=='photo')return r;const pi=cl((t-o.s)/.5,0,1),po=cl((o.e-t)/.5,0,1),ez=x=>1-Math.pow(1-x,3),bk=x=>1+2.7*Math.pow(x-1,3)+1.7*Math.pow(x-1,2);
 if(o.ai=='fade')r.a*=pi;else if(o.ai=='slide'){r.dy+=(1-ez(pi))*.12;r.a*=pi}else if(o.ai=='pop')r.k*=bk(pi);else if(o.ai=='spin'){r.r+=(1-ez(pi))*Math.PI*2;r.k*=ez(pi)}
 if(o.ao=='fade')r.a*=po;else if(o.ao=='slide'){r.dy-=(1-ez(po))*.12;r.a*=po}else if(o.ao=='pop')r.k*=ez(po);
 if(o.al=='pulse')r.k*=1+.06*Math.sin(t*8);else if(o.al=='wobble')r.r+=Math.sin(t*6)*.12;else if(o.al=='float')r.dy+=Math.sin(t*3)*.015;return r}
function drawClip(a,v,W,H,s,vw,vh){const c=a.c,fx=c.fx,p=a.d?cl((t-a.s)/a.d,0,1):0;let z=c.z||1,ox=(c.ox||0)*W,oy=(c.oy||0)*H;
 if(S.kind!='photo'){const an=c.an;if(an=='zin')z*=1+.25*p;else if(an=='zout')z*=1.25-.25*p;else if(an=='pl'){z*=1.2;ox+=(.5-p)*.2*W}else if(an=='pr'){z*=1.2;ox-=(.5-p)*.2*W}}
 if(fx=='shake'){z*=1.05;ox+=Math.sin(t*45)*W*.008;oy+=Math.cos(t*53)*H*.008}
 if(fx=='pulse')z*=1+.06*Math.max(0,Math.sin(t*12.57));
 g.save();g.globalAlpha=fade(a);g.translate(W/2+ox,H/2+oy);g.scale(z,z);g.rotate(c.rot*Math.PI/2);if(c.flip)g.scale(-1,1);g.filter=fstr(c)+(fx=='blur'?' blur(6px)':'');g.drawImage(v,-vw*s/2,-vh*s/2,vw*s,vh*s);g.restore();
 if(fx=='vig'){const r=g.createRadialGradient(W/2,H/2,Math.min(W,H)*.3,W/2,H/2,Math.max(W,H)*.7);r.addColorStop(0,'rgba(0,0,0,0)');r.addColorStop(1,'rgba(0,0,0,.75)');g.fillStyle=r;g.fillRect(0,0,W,H)}
 if(fx=='grain'){g.save();g.globalAlpha=.22;g.fillStyle=g.createPattern(NZ,'repeat');g.translate(Math.random()*128,Math.random()*128);g.fillRect(-128,-128,W+256,H+256);g.restore()}
 if(fx=='glitch'&&(S.kind=='photo'||Math.sin(t*17)>.2)){for(let i=0;i<5;i++){const y=Math.random()*H,h=Math.random()*H*.07+4,dx=(Math.random()-.5)*W*.1;g.drawImage(cv,0,y,W,h,dx,y,W,h)}}
 if(fx=='pixel'){const w=Math.max(W/28|0,8),h=Math.max(H/28|0,8);FX.width=w;FX.height=h;FX.getContext('2d').drawImage(cv,0,0,w,h);g.imageSmoothingEnabled=false;g.drawImage(FX,0,0,w,h,0,0,W,H);g.imageSmoothingEnabled=true}}
$('#fv').onchange=async e=>{for(const f of e.target.files){const url=URL.createObjectURL(f),im=f.type.startsWith('image/'),v=document.createElement(im?'img':'video');
 if(S.kind=='photo'&&!im){toast('В фоторедакторе нужны фото');continue}
 await new Promise(r=>{if(im)v.onload=r;else{v.preload='metadata';v.onloadedmetadata=r}v.onerror=r;v.src=url});
 const w=v.videoWidth||v.naturalWidth,h=v.videoHeight||v.naturalHeight,d=im?30:v.duration;
 if(!w||!isFinite(d)){toast('Не удалось открыть '+f.name);continue}
 const id=uid();srcs[id]={url,d};P.src.push(id);dbq('b','put',{blob:f,d},id);snap();
 if(!S.clips.length||S.kind=='photo'){const a=w/h;S.ratio=Object.keys(R).sort((x,y)=>Math.abs(Math.log(R[x][0]/R[x][1]/a))-Math.abs(Math.log(R[y][0]/R[y][1]/a)))[0];if(S.kind=='photo')S.clips=[]}
 S.clips.push({id:uid(),src:id,img:im,name:f.name.replace(/\.[^.]+$/,''),in:0,out:im?5:d,speed:1,vol:1,filter:'none',b:0,c:0,s:0,fit:0,rot:0,flip:0,fade:0})}
 e.target.value='';setRatio();renderTL();renderPanel()};
function addPt(e){const r=cv.getBoundingClientRect();ink.p.push([(e.clientX-r.left)/r.width,(e.clientY-r.top)/r.height])}
cv.addEventListener('pointerdown',e=>{if(tool=='draw'&&S.kind=='photo'&&S.clips.length){snap();S.ink=S.ink||[];ink={c:bc,w:bw,p:[]};S.ink.push(ink);addPt(e);cv.setPointerCapture(e.pointerId);return}
 pl=null;if(tool=='fmt'&&cur())pl={x:e.clientX,y:e.clientY,lx:e.clientX,ly:e.clientY,s:0}});
cv.addEventListener('pointermove',e=>{if(ink)return addPt(e);if(!pl||!drag||drag.hit)return;const c=cur(),r=cv.getBoundingClientRect();
 if(!pl.s){if(Math.hypot(e.clientX-pl.x,e.clientY-pl.y)<5)return;pl.s=1;snap()}
 c.ox=cl((c.ox||0)+(e.clientX-pl.lx)/r.width,-1,1);c.oy=cl((c.oy||0)+(e.clientY-pl.ly)/r.height,-1,1);pl.lx=e.clientX;pl.ly=e.clientY});
cv.addEventListener('pointerup',()=>{ink=null;pl=null});
async function exportPhoto(){if(!S.clips.length)return toast('Сначала добавьте фото');const sv=sel;sel=null;draw();const b=await new Promise(r=>cv.toBlob(r,'image/png'));sel=sv;
 try{const d=await(window.claude&&window.claude.use('downloads'));if(!d)return shareBlob(b,'photo.png');await d.save({filename:'photo.png',data:b})}catch(e){if(!e||e.code!='declined')toast('Не удалось сохранить файл')}}
async function autoSub(){const SR=window.SpeechRecognition||window.webkitSpeechRecognition;if(!SR)return toast('Нужен браузер Chrome');if(asr)return stopAsr();if(!S.clips.length)return toast('Сначала добавьте видео');
 let tr=null;try{AC=AC||new(window.AudioContext||window.webkitAudioContext)();await AC.resume();const dest=AC.createMediaStreamDestination();S.clips.filter(c=>!c.img).forEach(c=>{const el=getVid(c);wire(el);el._g.connect(dest)});tr=dest.stream.getAudioTracks()[0]}catch(_){}
 snap();const r=asr=new SR();r.lang=$('#asl').value;r.continuous=true;r.interimResults=true;let cs=null;
 r.onresult=e=>{for(let i=e.resultIndex;i<e.results.length;i++){const x=e.results[i];const w=x[0].transcript.trim().split(/\s+/).filter(Boolean);while(wt.length<w.length)wt.push(Math.max(0,t-.35));if(x.isFinal){chunkSub(w,wt);wt=[];renderTL()}else toast('🎙 '+w.slice(-8).join(' '))}};
 r.onend=()=>{if(asr&&playing){try{tr?r.start(tr):r.start()}catch(_){}}};
 r.onerror=e=>{if(e.error=='not-allowed'||e.error=='service-not-allowed'){toast('Нет доступа к распознаванию речи');stopAsr()}};
 try{tr?r.start(tr):r.start()}catch(_){try{r.start()}catch(__){asr=null;return toast('Не удалось запустить распознавание')}}
 t=0;setScroll();play();toast('Идёт распознавание речи…')}
function stopAsr(){const r=asr;asr=null;if(r)try{r.stop()}catch(_){}pause();renderTL();renderPanel();toast('Распознавание завершено')}
const FONTS=[['Manrope','Основной'],['Montserrat','Montserrat'],['Oswald','Oswald'],['Rubik','Rubik'],['Comfortaa','Comfortaa'],['Russo One','Russo One'],['Playfair Display','Playfair'],['Lobster','Lobster'],['Pacifico','Pacifico'],['Caveat','Caveat'],['Marck Script','Marck Script'],['Georgia','Georgia'],['Impact','Impact'],['Courier New','Courier']];
FONTS.forEach(f=>document.fonts&&document.fonts.load(`800 40px "${f[0]}"`,'Аа Aa'));
const FXL2=[['blur','Размытие'],['vig','Виньетка'],['grain','Зерно'],['glitch','Глитч'],['pixel','Пиксели'],['shake','Тряска'],['pulse','Пульс'],['rgb','RGB-сдвиг'],['mirror','Зеркало'],['strobe','Строб'],['vhs','VHS'],['invert','Негатив'],['bw','Ч/Б']],BM=[['source-over','Обычный'],['screen','Экран'],['multiply','Умножение'],['overlay','Перекрытие'],['lighten','Светлее'],['difference','Разница']],TRL=[['','Нет'],['fade','Растворение'],['dip','Через чёрный'],['flash','Вспышка'],['sl','Сдвиг ←'],['sr','Сдвиг →'],['su','Сдвиг ↑'],['zoom','Зум'],['wipe','Шторка']];
const toolFor=o=>o.type=='m'?'ovl':o.type=='f'?'fx':o.sub?'sub':o.type=='t'?'text':'stk';
const SNC=document.createElement('canvas'),TMP=document.createElement('canvas'),T2=document.createElement('canvas');let snapId='',stopAt=0,recOn=0,wt=[];
function cap(a,W,H){if(t>a.s+a.d-.25&&a.d>.3){if(SNC.width!=W||SNC.height!=H){SNC.width=W;SNC.height=H}SNC.getContext('2d').drawImage(cv,0,0);snapId=a.c.id}}
function trans(a,W,H){const c=a.c;if(!c.tr||S.kind=='photo'||c.g)return;const L=lay(),i=L.findIndex(x=>x.c==c);if(i<1)return;const d=Math.min(c.td||.6,a.d*.5),p=(t-a.s)/d,y=c.tr;if(p<0||p>=1||snapId!=L[i-1].c.id)return;g.save();
 if(y=='fade'){g.globalAlpha=1-p;g.drawImage(SNC,0,0)}
 else if(y=='dip'||y=='flash'){g.fillStyle=y=='dip'?'#000':'#fff';if(p<.5){g.fillRect(0,0,W,H);g.globalAlpha=1-2*p;g.drawImage(SNC,0,0)}else{g.globalAlpha=2-2*p;g.fillRect(0,0,W,H)}}
 else if(y=='sl')g.drawImage(SNC,-p*W,0);else if(y=='sr')g.drawImage(SNC,p*W,0);else if(y=='su')g.drawImage(SNC,0,-p*H);
 else if(y=='zoom'){g.globalAlpha=1-p;g.translate(W/2,H/2);g.scale(1+p*.6,1+p*.6);g.drawImage(SNC,-W/2,-H/2)}
 else if(y=='wipe'){g.beginPath();g.rect(p*W,0,W,H);g.clip();g.drawImage(SNC,0,0)}
 g.restore()}
function trPrev(c){if(!c)return;const x=lay().find(x=>x.c==c);if(!x)return;t=Math.max(0,x.s-1.2);setScroll();stopAt=x.s+(c.td||.6)+.7;play()}
function fxApply(o){const W=cv.width,H=cv.height,k=o.k||1,x=TMP.getContext('2d'),y=o.fx;if(TMP.width!=W||TMP.height!=H){TMP.width=W;TMP.height=H;T2.width=W;T2.height=H}
 const grab=()=>{x.clearRect(0,0,W,H);x.drawImage(cv,0,0);g.fillStyle='#000';g.fillRect(0,0,W,H)};g.save();
 if(y=='blur'){grab();g.filter=`blur(${7*k}px)`;g.drawImage(TMP,0,0)}
 else if(y=='shake'){grab();g.translate(W/2+Math.sin(t*45)*W*.012*k,H/2+Math.cos(t*53)*H*.012*k);g.scale(1.07,1.07);g.drawImage(TMP,-W/2,-H/2)}
 else if(y=='pulse'){grab();const z=1+.08*k*Math.max(0,Math.sin(t*12.57));g.translate(W/2,H/2);g.scale(z,z);g.drawImage(TMP,-W/2,-H/2)}
 else if(y=='vig'){const r=g.createRadialGradient(W/2,H/2,Math.min(W,H)*.3,W/2,H/2,Math.max(W,H)*.7);r.addColorStop(0,'rgba(0,0,0,0)');r.addColorStop(1,`rgba(0,0,0,${Math.min(.95,.7*k)})`);g.fillStyle=r;g.fillRect(0,0,W,H)}
 else if(y=='grain'){g.globalAlpha=Math.min(.5,.22*k);g.fillStyle=g.createPattern(NZ,'repeat');g.translate(Math.random()*128,Math.random()*128);g.fillRect(-128,-128,W+256,H+256)}
 else if(y=='glitch'){if(S.kind=='photo'||Math.sin(t*17)>.2)for(let i=0;i<5*k;i++){const yy=Math.random()*H,h=Math.random()*H*.07+4,dx=(Math.random()-.5)*W*.1;g.drawImage(cv,0,yy,W,h,dx,yy,W,h)}}
 else if(y=='pixel'){const w=Math.max(W/(14+14*k)|0,8),h=Math.max(H/(14+14*k)|0,8);FX.width=w;FX.height=h;FX.getContext('2d').drawImage(cv,0,0,w,h);g.imageSmoothingEnabled=false;g.drawImage(FX,0,0,w,h,0,0,W,H)}
 else if(y=='rgb'){grab();const d=W*.012*k,y2=T2.getContext('2d');g.globalCompositeOperation='lighter';[['#f00',-d],['#0f0',0],['#00f',d]].forEach(q=>{y2.globalCompositeOperation='source-over';y2.drawImage(TMP,0,0);y2.globalCompositeOperation='multiply';y2.fillStyle=q[0];y2.fillRect(0,0,W,H);g.drawImage(T2,q[1],0)})}
 else if(y=='mirror'){grab();g.drawImage(TMP,0,0);g.translate(W,0);g.scale(-1,1);g.drawImage(TMP,0,0,W/2,H,0,0,W/2,H)}
 else if(y=='strobe'){if(Math.sin(t*20)>.5){g.globalAlpha=Math.min(.9,.55*k);g.fillStyle='#fff';g.fillRect(0,0,W,H)}}
 else if(y=='vhs'){grab();g.drawImage(TMP,Math.sin(t*9)>.9?W*.02:0,0);g.globalAlpha=Math.min(.6,.22*k);g.fillStyle='#000';for(let i=0;i<H;i+=4)g.fillRect(0,i,W,1.6)}
 else if(y=='invert'){g.globalCompositeOperation='difference';g.fillStyle='#fff';g.fillRect(0,0,W,H)}
 else if(y=='bw'){grab();g.filter='grayscale(1) contrast(1.2)';g.drawImage(TMP,0,0)}
 g.restore()}
function kfAt(o){const d={x:o.x,y:o.y,k:1,r:0,a:1},f=o.kf;if(!f||!f.length)return d;if(t<=f[0].t)return{...d,...f[0]};const E=f[f.length-1];if(t>=E.t)return{...d,...E};let i=0;while(f[i+1].t<t)i++;const A=f[i],B=f[i+1],u=(t-A.t)/(B.t-A.t),e=u*u*(3-2*u),m=(a,b)=>a+(b-a)*e;return{x:m(A.x,B.x),y:m(A.y,B.y),k:m(A.k,B.k),r:m(A.r,B.r),a:m(A.a,B.a)}}
function setKf(o,p){o.kf=o.kf||[];let k=o.kf.find(q=>Math.abs(q.t-t)<.08);if(!k){const K=kfAt(o);k={t,x:K.x,y:K.y,k:K.k,r:K.r,a:K.a};o.kf.push(k);o.kf.sort((a,b)=>a.t-b.t)}Object.assign(k,p)}
function moveO(o,dx,dy,mode){const K=kfAt(o),has=o.kf&&o.kf.length;
 if(mode=='sc'){const f=1+(dx+dy)*2.2;if(has)setKf(o,{k:cl(K.k*f,.1,6)});else if(o.type=='m')o.w=cl(o.w*f,.05,1.5);else o.size=cl(o.size*f,12,400);return}
 if(has)setKf(o,{x:cl(K.x+dx,0,1),y:cl(K.y+dy,0,1)});else{o.x=cl(o.x+dx,0,1);o.y=cl(o.y+dy,0,1)}}
function cornerHit(px,py){const o=curO(),b=o&&bbox[o.id];if(!b)return'';const r=34*cv.width/540;for(const q of[[b.x,b.y,'del'],[b.x+b.w,b.y,'mv'],[b.x+b.w,b.y+b.h,'sc']])if(Math.hypot(px-q[0],py-q[1])<r)return q[2];return''}
function drawSel(b){const r=22*cv.width/540;g.save();g.setLineDash([12,8]);g.lineWidth=3;g.strokeStyle='#ffc83d';g.strokeRect(b.x,b.y,b.w,b.h);g.setLineDash([]);
 [[b.x,b.y,'#ff5a4d','✕'],[b.x+b.w,b.y,'#ffc83d','✥'],[b.x+b.w,b.y+b.h,'#ffc83d','⤡']].forEach(q=>{g.fillStyle=q[2];g.beginPath();g.arc(q[0],q[1],r,0,7);g.fill();g.fillStyle='#17140a';g.font=`800 ${r*1.1}px sans-serif`;g.textAlign='center';g.textBaseline='middle';g.fillText(q[3],q[0],q[1]+1)});g.restore()}
function drawM(o){const v=getVid(o),W=cv.width,H=cv.height;if(!(v.readyState>=2&&v.videoWidth)){delete bbox[o.id];return}const K=kfAt(o),A=oanim(o),w=o.w*W,h=w*v.videoHeight/v.videoWidth,cx=K.x*W,cy=K.y*H,b=bbox[o.id]={x:cx-w/2,y:cy-h/2,w,h};
 g.save();g.globalAlpha=A.a*K.a*(o.op==null?1:o.op);g.globalCompositeOperation=o.bm||'source-over';g.translate(cx+A.dx*W,cy+A.dy*H);g.rotate(A.r+K.r);g.scale(A.k*K.k,A.k*K.k);g.drawImage(v,-w/2,-h/2,w,h);g.restore();if(!exp&&sel&&sel.id==o.id)drawSel(b)}
function syncM(){S.ov.forEach(o=>{if(o.type!='m'||o.img)return;const v=getVid(o),on=t>=o.s&&t<o.e;v.muted=true;if(!on){if(!v.paused)v.pause();return}const lt=Math.min(t-o.s,(v.duration||1e9)-.05);if(playing){if(v.paused){v.currentTime=lt;v.play().catch(()=>{})}else if(Math.abs(v.currentTime-lt)>.3)v.currentTime=lt}else{if(!v.paused)v.pause();if(Math.abs(v.currentTime-lt)>.05)v.currentTime=lt}})}
$('#fo').onchange=async e=>{if(!S.clips.length){e.target.value='';return toast('Сначала добавьте основное видео или фото')}
 for(const f of e.target.files){const url=URL.createObjectURL(f),im=f.type.startsWith('image/'),v=document.createElement(im?'img':'video');
  await new Promise(r=>{if(im)v.onload=r;else{v.preload='metadata';v.onloadedmetadata=r}v.onerror=r;v.src=url});
  const d=im?30:v.duration;if(!(v.videoWidth||v.naturalWidth)||!isFinite(d)){toast('Не удалось открыть '+f.name);continue}
  const id=uid(),T=total(),s=Math.min(t,Math.max(0,T-.5));srcs[id]={url,d};P.src.push(id);dbq('b','put',{blob:f,d},id);snap();
  const o={id:uid(),type:'m',src:id,img:im,text:'🗂 '+f.name.replace(/\.[^.]+$/,''),w:.45,x:.72,y:.28,op:1,bm:'source-over',s,e:Math.min(s+(im?4:d),T)};
  S.ov.push(o);sel={k:'o',id:o.id};tool='ovl'}
 e.target.value='';renderTL();renderPanel()};
$('#kf').onclick=()=>{const o=curO();if(!o||o.type=='f')return toast('Выберите текст, стикер или наложение');if(t<o.s||t>=o.e)return toast('Поставьте указатель внутрь объекта');snap();const i=(o.kf||[]).findIndex(q=>Math.abs(q.t-t)<.08);
 if(i>=0){o.kf.splice(i,1);toast('Ключ удалён')}else{setKf(o,{});toast('Ключ добавлен. Сдвиньте указатель и переместите объект')}renderTL()};
$('#rec').onclick=()=>{if(recOn){pause();return}const o=curO();if(!o||o.type=='f')return toast('Выберите текст, стикер или наложение');snap();recOn=1;$('#rec').classList.add('on');setKf(o,{});play();toast('Запись: двигайте объект пальцем')};
function chunkSub(w,wt){const T=total(),G=[];let n=[],st=0;w.forEach((x,i)=>{if(!n.length)st=i;n.push(x);if(i==w.length-1||n.length>=7||n.join(' ').length>=38){G.push([st,i]);n=[]}});
 G.forEach((q,j)=>{const s=wt[q[0]],nx=G[j+1],e=nx?wt[nx[0]]:Math.max(t,wt[q[1]]+1.4);let tx=w.slice(q[0],q[1]+1).join(' ');tx=tx[0].toUpperCase()+tx.slice(1);if(s>=T)return;S.ov.push({id:uid(),type:'t',sub:1,text:tx,font:'Manrope',size:40,col:'#ffffff',bg:1,x:.5,y:.82,s,e:Math.min(Math.max(e,s+.8),T)})})}
async function shareBlob(b,name){const f=new File([b],name,{type:b.type});try{if(navigator.canShare&&navigator.canShare({files:[f]})){await navigator.share({files:[f]});return}}catch(e){if(e&&e.name=='AbortError')return}const a=document.createElement('a');a.href=URL.createObjectURL(b);a.download=name;document.body.appendChild(a);a.click();a.remove()}
(()=>{const c=document.createElement('canvas');c.width=c.height=180;const x=c.getContext('2d');x.fillStyle='#121316';x.fillRect(0,0,180,180);x.fillStyle='#ffc83d';x.beginPath();x.moveTo(66,45);x.lineTo(66,135);x.lineTo(142,90);x.fill();const l=document.createElement('link');l.rel='apple-touch-icon';l.href=c.toDataURL('image/png');document.head.appendChild(l)})();
setRatio();renderTL();renderPanel();renderHome();requestAnimationFrame(tick);
</script></body></html>
