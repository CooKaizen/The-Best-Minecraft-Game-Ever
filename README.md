# The-Best-Minecraft-Game-Ever
Minecraft Game
<!doctype html>
<html lang="tr"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<title>Küp Arenası</title>
<meta name="claude:search" content="Akıllı tahta için iki kişilik yandan görünümlü blok tarzı PvP dövüş oyunu. Joystick gibi yön verilen vuruş ve atış tuşları, mace, totem, ender pearl, wind charge, TNT, yay ve arbalet, elytra ve ayarlanabilir ekran tuşları vardır.">
<style>
:root{--bg:#dfe8d8;--pn:#f7faf2;--tx:#17231b;--p1:#2374d9;--p2:#d9482b;color-scheme:light}
@media(prefers-color-scheme:dark){:root{--bg:#14201b;--pn:#22332b;--tx:#eef5e8;color-scheme:dark}}
*{box-sizing:border-box;margin:0;user-select:none;-webkit-user-select:none;touch-action:none}
html,body{height:100%;overflow:hidden;background:var(--bg);color:var(--tx);font:16px system-ui,sans-serif}
canvas#cv{position:fixed;inset:0;width:100%;height:100%}
button{font:inherit;color:var(--tx);background:var(--pn);border:3px solid #0006;border-radius:8px;padding:8px 12px;cursor:pointer}
button.on{outline:3px solid #f4b400}
#menu,#pn{position:fixed;inset:0;overflow:auto;background:var(--bg);padding:12px;text-align:center;touch-action:pan-y}
#menu *,#pn *{touch-action:pan-y}#pn{z-index:5;display:none}
.cols{display:flex;gap:12px;margin:10px 0}.cols>div{flex:1;border-top:6px solid var(--p1);padding-top:8px}.cols>div+div{border-color:var(--p2)}
.r{display:flex;flex-wrap:wrap;gap:6px;justify-content:center;margin:8px 0}
.c{position:fixed;z-index:2;transform:translate(-50%,-50%);width:56px;height:56px;padding:0;font-size:20px;line-height:1.1;opacity:.88}
.c small{display:block;font-size:10px}.c img{display:block;margin:auto}
.c.big{width:84px;height:84px;border-radius:50%;font-size:15px}
.joy{width:120px;height:120px;border-radius:50%}.joy i{position:absolute;left:35px;top:35px;width:44px;height:44px;border-radius:50%;background:var(--tx);opacity:.6}
#top{position:fixed;z-index:3;top:56px;left:50%;transform:translateX(-50%);display:flex;gap:4px}#top button{font-size:12px;padding:4px 6px}
.edit .c{outline:2px dashed #f4b400}
</style></head><body>
<canvas id="cv"></canvas><div id="ui"></div><div id="menu"></div><div id="pn"></div>
<script>
const $=s=>document.querySelector(s),load=(k,d)=>{try{return JSON.parse(localStorage.getItem(k))||d}catch(e){return d}},save=(k,v)=>{try{localStorage.setItem(k,JSON.stringify(v))}catch(e){}};
const N={sw:'Sword',ax:'Axe',mw:'Mace',mb:'Mace Breach',ap:'Golden Apple',pe:'Ender Pearl',wc:'Wind Charge',web:'Cobweb',pl:'Planks',to:'Totem',ra:'Rail',ct:'TNT Minecart',fl:'Flint & Steel',xb:'Crossbow',bw:'Bow',tn:'TNT',el:'Elytra',fw:'Firework'};
const IC={sw:[['#5b4d63',7,1,2,9],['#8d7f96',7,1,1,9],['#6b4a2b',4,10,8,2],['#4a3220',7,12,2,3]],
ax:[['#6b4a2b',7,3,2,12],['#5b4d63',3,2,6,5],['#8d7f96',3,2,6,1]],
mw:[['#7e8a93',4,1,8,6],['#c4ced6',3,3,1,2],['#c4ced6',12,3,1,2],['#c4ced6',7,0,2,1],['#6b4a2b',7,7,2,8]],
mb:[['#6f8f7a',4,1,8,6],['#b9d8c4',3,3,1,2],['#b9d8c4',12,3,1,2],['#b9d8c4',7,0,2,1],['#6b4a2b',7,7,2,8]],
ap:[['#d8a010',3,3,10,10],['#f2c230',3,3,10,7],['#fbe27a',4,4,3,3],['#3a8a2a',7,1,3,3]],
pe:[['#1d6b5a',3,3,10,10],['#2fae93',4,4,8,8],['#0a2a30',6,6,4,4],['#9ff',5,5,1,1]],
wc:[['#a8d8e0',3,7,2,2],['#a8d8e0',11,7,2,2],['#a8d8e0',7,3,2,2],['#a8d8e0',7,11,2,2],['#d8f2f6',5,5,6,6],['#fff',6,6,2,2]],
web:[['#eee',7,1,2,14],['#eee',1,7,14,2],['#eee',3,3,2,2],['#eee',11,3,2,2],['#eee',3,11,2,2],['#eee',11,11,2,2],['#eee',5,5,6,1],['#eee',5,10,6,1]],
pl:[['#9a7038',1,2,14,12],['#b88a4a',1,2,14,5],['#b88a4a',1,9,14,4],['#7a5a2a',4,2,1,5]],
to:[['#d8b83a',4,1,8,14],['#2f8a3a',5,3,6,3],['#111',6,4,1,1],['#111',9,4,1,1],['#f2e08a',5,8,6,2]],
ra:[['#8a6a4a',2,3,2,10],['#8a6a4a',12,3,2,10],['#c8c8c8',2,5,12,1],['#c8c8c8',2,10,12,1]],
ct:[['#8a8f96',1,9,14,4],['#d83a2a',3,3,10,6],['#fff',4,5,8,2],['#111',5,13,2,2],['#111',10,13,2,2]],
tn:[['#d83a2a',2,3,12,11],['#eee',2,7,12,3],['#111',4,8,1,1],['#111',7,8,1,1],['#111',10,8,1,1],['#8a6a4a',7,0,2,3]],
fl:[['#9aa',3,7,10,7],['#444',3,5,4,2],['#f2a020',6,1,3,4]],
xb:[['#6b4a2b',2,7,12,3],['#444',3,3,2,10],['#444',11,3,2,10],['#ccc',4,5,8,1]],
bw:[['#6b4a2b',3,2,2,12],['#6b4a2b',4,1,3,2],['#6b4a2b',4,13,3,2],['#ccc',7,3,1,10]],
el:[['#6b6880',7,3,2,10],['#9a96a8',1,3,6,10],['#9a96a8',9,3,6,10]],
fw:[['#d83a2a',6,2,4,10],['#2a6ad8',6,5,4,2],['#f2c230',7,12,2,3]]};
const ICV={};const ico=id=>{if(!ICV[id]){const c=document.createElement('canvas');c.width=c.height=16;const x=c.getContext('2d');(IC[id]||[]).forEach(([f,a,b,w,h])=>{x.fillStyle=f;x.fillRect(a,b,w,h)});c.u=c.toDataURL();ICV[id]=c}return ICV[id]};
const img=(id,z=34)=>`<img src="${ico(id).u}" style="width:${z}px;height:${z}px;image-rendering:pixelated">`;
const FR=t=>t=='mw'?'border-color:#3b8bff;box-shadow:inset 0 0 0 3px #e33':t=='mb'?'border-color:#3fc060':'';
const K=[
{n:'Mace Attacker',d:'Mace (Wind Burst II + Density V), Mace (Breach IV), elytra, firework. 2 güç, 2 hız',h:'mw mb sw ax ap pe wc el fw',q:{ap:64,pe:16,wc:64,fw:64},pot:[2,2],c:'#0fa3a3'},
{n:'ExplorerBird',d:'Tuzakçı: cobweb, wind charge, 9 TNT. 3 güç, 3 hız',h:'sw ax ap pe web wc tn pl to',q:{ap:32,pe:16,web:32,wc:32,tn:9,pl:32,to:1},pot:[3,3],c:'#7b5232'},
{n:'FlameBoy',d:'Cobweb, planks, kalkan, yedek totem. 5 güç, 5 hız',h:'sw ax web pl ap pe to wc xb',q:{web:64,pl:64,ap:64,pe:16,to:1,wc:16},pot:[5,5],c:'#8d9aa8',sh:1},
{n:'Cheater',d:'Mace, kalkan, yay/arbalet, wind charge. 2 güç, 4 hız',h:'sw ax mw xb ap pe wc web tn',q:{ap:32,pe:16,wc:32,web:16,tn:2},pot:[2,4],c:'#1f3470',sh:1},
{n:'BaldBird',d:'Ray, TNT minecart, çakmak, yay/arbalet, patlama koruması. 3 güç, 3 hız',h:'sw ax ra ct fl xb ap pe wc',q:{ra:64,ct:16,ap:32,pe:16,wc:16},pot:[3,3],c:'#c2367a',blast:1},{n:'Bot',d:'',h:'sw ax web ap xb',q:{web:5,ap:32},pot:[0,0],c:'#6a7a5a'}];
const MAPS=[{n:'Çayır (su yavaşlatır)',bg:'#8ecdf0'},{n:'Lav ocağı (lav yakar)',bg:'#3a1f24'},{n:'Buzul (buz kaydırır)',bg:'#b9cdea'},{n:'Kale Harabesi (kırılan bölgeler)',bg:'#9fb4c8'},{n:'Ağaç Evleri (yüksek platformlar)',bg:'#9ad3a0'}];
let pick=[0,4,0,0],map=0,mode=1,df=1,nb=10,bt=2,sel=[null,null],G=null,edit=false;const B=Array.from({length:40},()=>[2,1,1]),MODES=[[[0,0,0],[1,1,0]],[[0,0,0],[2,1,1]],[[0,0,0],[1,1,0],[2,0,1],[3,1,1]],[[0,0,0],...B],[[0,0,0],[1,0,0],...B]];
const order=i=>{const d=K[pick[i]].h.split(' '),o=load('hb'+i+pick[i],null);return o&&o.length==d.length&&[...o].sort().join()==[...d].sort().join()?o:d};
function skin(g,k,x,y,s){const c=K[k].c,u=s/8,R=(f,a,b,w,h)=>{g.fillStyle=f;g.fillRect(x+a*u,y+b*u,w*u,h*u)};R(c,0,0,8,8);R('#e8b88a',1,3,6,4);R('#111',2,4,1,1);R('#111',5,4,1,1);
if(k==0){R('#333',0,2,8,1);R('#ffb000',1,1,2,2);R('#ffb000',5,1,2,2)}if(k==1){R('#3d5a2a',1,5,6,2);R('#d9c48f',0,0,8,1)}
if(k==2){R('#c8d2dc',0,0,8,3);R('#556',3,0,2,5)}if(k==3){R('#c8d2dc',0,0,2,2);R('#c8d2dc',6,0,2,2);R('#ffe14d',2,4,1,1);R('#ffe14d',5,4,1,1)}if(k==4){R('#ffd23f',3,-2,2,4);R('#fff',1,6,6,1)}}
function menu(){const m=$('#menu');m.style.display='';$('#ui').innerHTML='';G=null;
m.innerHTML='<h1>Küp Arenası</h1><div class="cols">'+[0,1].map(i=>`<div><h2>${i+1}. oyuncu</h2><div class="r">${K.slice(0,5).map((k,j)=>`<button data-k="${i},${j}" class="${pick[i]==j?'on':''}"><canvas data-s="${j}" width="40" height="40" style="width:40px;height:40px;display:block;margin:auto"></canvas><small>${k.n}</small></button>`).join('')}</div><p>${K[pick[i]].d}</p><p>Hotbar sırası: iki eşyaya dokun, yer değiştirsin (kaydedilir)</p><div class="r">${order(i).map((t,j)=>`<button data-h="${i},${j}" class="${sel[i]===j?'on':''}" style="${FR(t)}">${img(t,30)}<br><small>${N[t]}</small></button>`).join('')}</div></div>`).join('')+'</div><div class="r">'+['1v1 (2 oyuncu)','Oyuncu vs Bot','2v2 (2 oyuncu + 2 bot)','1 oyuncu vs 40 bot','2 oyuncu vs 40 bot'].map((a,j)=>`<button data-md="${j}" class="${mode==j?'on':''}">${a}</button>`).join('')+'</div><div class="r">Bot zorluğu: '+['Kolay','Orta','Zor'].map((a,j)=>`<button data-df="${j}" class="${df==j?'on':''}">${a}</button>`).join('')+'</div>'+(mode>2?`<div class="r">Bot sayısı: ${[-5,-1].map(v=>`<button data-nb="${v}">${v}</button>`).join('')}<b>${nb}</b>${[1,5].map(v=>`<button data-nb="${v}">+${v}</button>`).join('')} Bot koruması: ${['Totem','Kalkan','İkisi'].map((a,j)=>`<button data-bt="${j}" class="${bt==j?'on':''}">${a}</button>`).join('')}</div>`:'')+'<div class="r">'+MAPS.map((a,j)=>`<button data-m="${j}" class="${map==j?'on':''}">${a.n}</button>`).join('')+'</div><div class="r"><button id="go" style="font-size:24px">Savaşı başlat</button><button id="st">⚙️ Ayarlar</button></div>';
m.querySelectorAll('[data-s]').forEach(c=>skin(c.getContext('2d'),+c.dataset.s,4,6,32))}
$('#menu').onclick=e=>{const b=e.target.closest('button');if(!b)return;const d=b.dataset;
if(d.k){const[i,j]=d.k.split(',').map(Number);pick[i]=j;sel[i]=null}if(d.m)map=+d.m;if(d.md)mode=+d.md;if(d.df)df=+d.df;if(d.nb)nb=Math.max(2,Math.min(40,nb+(+d.nb)));if(d.bt)bt=+d.bt;
if(d.h){const[i,j]=d.h.split(',').map(Number);if(sel[i]===null)sel[i]=j;else{const o=order(i);[o[j],o[sel[i]]]=[o[sel[i]],o[j]];save('hb'+i+pick[i],o);sel[i]=null}}
if(b.id=='go')return start();if(b.id=='st')return openSet();const s=$('#menu').scrollTop;menu();$('#menu').scrollTop=s};
/* dünya */
let W=24;const H=14,T=40,cv=$('#cv'),g=cv.getContext('2d');
const at=(x,y)=>x<0||y<0||x>=W*T||y>=H*T?'#':G.t[y/T|0][x/T|0];
const put=(x,y,v)=>{if(x>0&&y>0&&x<W*T&&y<H*T)G.t[y/T|0][x/T|0]=v};
const SOL='#PI',fits=(x,y)=>[-10,10].every(a=>[-19,0,19].every(b=>!SOL.includes(at(x+a,y+b))));
const dist=(a,b)=>Math.hypot(a.x-b.x,a.y-b.y),foe=p=>G.p.filter(o=>o.team!=p.team&&!o.dead).sort((a,b)=>dist(a,p)-dist(b,p))[0];
function start(){$('#menu').style.display='none';W=mode>2?44:24;const t=[...Array(H)].map((_,y)=>Array(W).fill(y>11?(map==2?'I':'#'):'.'));
const row=(y,a,b,v='#')=>{for(let x=a;x<=b;x++)t[y][x]=v};
const c=W/2,mr=(y,a,b,v)=>{row(y,a,b,v);row(y,W-1-b,W-1-a,v)};
if(map==0){row(12,c-3,c+2,'~');mr(10,2,4);mr(8,5,7);mr(6,8,c-1);if(W>30)mr(10,c-9,c-7)}
if(map==1){row(12,c-4,c+3,'L');mr(10,c-3,c-2);mr(8,c-1,c);mr(11,c-8,c-8);if(W>30)mr(10,c-12,c-11)}
if(map==2){mr(10,2,4,'I');mr(8,5,7,'I');row(11,c-3,c+2,'I');row(10,c-2,c+1,'I');row(9,c-1,c,'I')}
if(map==3){mr(10,2,5);mr(8,2,3);mr(8,c-7,c-4,'P');mr(6,6,c-1,'P');for(let y=7;y<=10;y++)row(y,c-1,c,'P')}
if(map==4){for(let i=0,r=10;r>=4;r-=2,i++)mr(r,2+i*3,5+i*3,'P');row(4,14,W-15,'P')}
if(W>30)for(let x=3;x+8<W-3;x+=9){row(10,x,x+4,map==2?'I':map==4?'P':'#');row(8,x+3,x+7,map==2?'I':map==4?'P':'#')}
G={t,sh:[],tn:[],ct:[],fi:[],pt:[],over:null,shake:0,horde:mode>2,p:(mode>2?[[0,0,0],...(mode==4?[[1,0,0]]:[]),...Array.from({length:nb},()=>[2,1,1])]:MODES[mode]).map(([i,tm,bot],n)=>{const kk=bot?(mode>2?5:Math.floor(Math.random()*5)):pick[i],k=K[kk];return{i,k:kk,team:tm,bot,x:tm?W*T-90-(n>1?(n%14)*45:0):90+(n>1?(n%14)*45:0),y:460,f:tm?-1:1,jx:0,jy:0,vx:0,vy:0,hp:bot&&mode>2?10:20,mx:bot&&mode>2?10:20,sel:0,q:{...k.q},h:bot?k.h.split(' '):order(i),pot:[...k.pot],str:0,spd:0,ucd:0,ch:1,mace:33,off:bot&&mode>2?(bt==0?'to':'sh'):k.sh?'sh':'to',tot:bot&&mode>2&&bt==2?1:0,rng:'xb',chg:0,apex:460,reg:0}})};controls()}
/* ses */
const O={fx:true,mu:true,kb:true,...load('opt',{})};let AC;
const audio=()=>{AC=AC||new(window.AudioContext||window.webkitAudioContext)();if(AC.state=='suspended')AC.resume()};addEventListener('pointerdown',audio,true);
function tone(f,d,ty='square',v=.12,end=f,at=0){if(!AC)return;const t=AC.currentTime+at,o=AC.createOscillator(),a=AC.createGain();o.type=ty;o.frequency.setValueAtTime(f,t);o.frequency.exponentialRampToValueAtTime(end,t+d);a.gain.setValueAtTime(v,t);a.gain.exponentialRampToValueAtTime(.001,t+d);o.connect(a);a.connect(AC.destination);o.start(t);o.stop(t+d)}
const S={sw:[[900,.12,'sawtooth',.08,200]],ax:[[260,.2,'sawtooth',.15,70]],mw:[[140,.3,'square',.2,40],[500,.25,'sine',.1,1400]],mb:[[200,.2,'square',.2,50],[2200,.08,'triangle',.1,900]],smash:[[90,.6,'sawtooth',.3,30],[60,.5,'square',.2,30],[1800,.1,'triangle',.1,300]],crit:[[1200,.1,'triangle',.15,2400]],hit:[[320,.1,'square',.1,110]],block:[[1500,.15,'triangle',.15,1100]],boom:[[110,.8,'sawtooth',.35,25],[60,.6,'square',.25,25]],eat:[[300,.07],[380,.07,'square',.1,380,.1],[460,.09,'square',.1,460,.2]],pe:[[1200,.3,'sine',.15,150]],wc:[[200,.3,'sine',.2,1100]],xb:[[700,.1,'triangle',.2,150]],bow:[[400,.25,'triangle',.18,900]],load:[[300,.06],[500,.06,'square',.1,500,.08]],fl:[[2500,.06,'square',.08,1800]],put:[[180,.08,'square',.1,120]],pot:[[500,.3,'sine',.15,1000]],jump:[[250,.1,'sine',.07,500]],fuse:[[900,.6,'sawtooth',.06,2200]],fw:[[300,.5,'sawtooth',.15,1800]],totem:[[523,.2,'triangle',.25],[784,.2,'triangle',.25,784,.15],[1046,.6,'triangle',.25,1046,.3],[2000,.5,'sine',.1,500]],win:[[523,.2],[659,.2,'square',.12,659,.2],[784,.6,'square',.12,784,.4]]};
const snd=n=>{if(O.fx&&S[n])S[n].forEach(a=>tone(...a))};
let beat=0;const BASS=[110,110,131,110,98,98,147,131],LEAD=[440,0,523,587,0,659,587,523,392,0,440,523,0,587,523,494];
setInterval(()=>{if(!O.mu||!G||G.over||edit)return;const i=beat++;tone(BASS[(i>>1)%8],.16,'sawtooth',.05);if(i%4==0)tone(150,.12,'sine',.18,40);if(i%4==2)tone(3000,.04,'square',.02,1000);if(LEAD[i%16]&&(i>>5)%2)tone(LEAD[i%16],.18,'square',.025)},190);
/* efekt */
const fx=(x,y,c,n=14,v=260)=>{for(let i=0;i<n;i++){const a=Math.random()*6.28,s=Math.random()*v;G.pt.push({x,y,vx:Math.cos(a)*s,vy:Math.sin(a)*s-60,t:.6,c})}};
/* savaş */
function hurt(p,d,src,pierce,blast,raw){if(G.over||p.hp<=0)return;
if(p.block&&src&&!pierce&&!blast&&(src.x-p.x)*p.f>0){snd('block');fx(p.x+p.f*14,p.y,'#ccc',5,120);return}
p.hp-=d*(p.ely?1.25:1)*(raw?1:blast?(K[p.k].blast?.25:.5):pierce?.82:.55);if(d>=1)snd('hit');
if(p.hp<=0){const held=p.h[p.sel]=='to'&&p.q.to>0;if(p.off=='to'||held||p.tot){if(held)p.q.to--;else if(p.off=='to')p.off=null;else p.tot=0;p.hp=5;p.reg=0;p.pop=1.2;snd('totem');fx(p.x,p.y,'#f2e08a',34,380);fx(p.x,p.y,'#4ad04a',20,300)}else{p.hp=0;p.dead=true;fx(p.x,p.y,'#c33',24,300);snd('boom');if(!G.p.some(q=>q.team==p.team&&!q.dead)){G.over=`${2-p.team}. takım kazandı!`;snd('win')}}}}
function melee(p,d){if(G.over)return;const it=p.h[p.sel],e=foe(p),m=it=='mw'||it=='mb';if(!'swaxmwmb'.includes(it))return;
if(Math.abs(d.x)>.3)p.f=Math.sign(d.x);p.sw=.18;snd(it);
const ch=p.ch;p.ch=0;const tx=p.x+d.x*46,ty=p.y+d.y*46;if(it=='ax'&&at(tx,ty)=='P')put(tx,ty,'.');
const dx=e.x-p.x,dy=e.y-p.y,l=Math.hypot(dx,dy)||1;if(l>78||(dx*d.x+dy*d.y)/l<.3)return;
let dm=it=='sw'?1:it=='ax'?2.5:0,kb=it=='ax'?200:260,pr=it=='mb';
if(m){if(p.mace<=0||p.ground||p.vy<60||p.y-p.apex<100)return;p.mace--;const b=Math.max(0,(p.y-p.apex)/T);
dm=3+2.5*Math.min(b,3)+1.2*Math.max(0,Math.min(b-3,5))+.4*Math.max(0,b-8);if(it=='mw')dm=dm*.9+.6*b;dm=Math.min(dm,26);kb=380;snd('smash');
if(it=='mw'){p.vy=-720;p.apex=p.y;p.vx=0;p.ground=false}fx(e.x,e.y+10,'#fff',16,300)}
else if(!p.ground&&p.vy>0&&ch>.85){dm=it=='ax'?dm+1:dm*1.5;snd('crit');fx(e.x,e.y-10,'#ffe14d',12,260)}
dm*=.2+.8*ch;if(p.str)dm*=1.5;dm*=bm(p,0);
if(it=='ax'&&e.block){e.dis=5;snd('block');return}
hurt(e,dm,p,pr,0,it=='sw'||it=='ax');e.vx+=Math.sign(dx)*kb*(.4+.6*ch)*(e.block?.5:1);e.vy=-170}
function wind(x,y){G.shake=.15;fx(x,y,'#cfeff5',16,260);snd('wc');const R=105;
G.p.forEach(p=>{const dx=p.x-x,dy=p.y-y,d=Math.hypot(dx,dy);if(d<R){const f=1-d/R*.6;p.vx+=(dx/(d||1))*620*f;p.vy=((dy||-1)/(d||1))*700*f-140;p.apex=p.y;p.ground=false}});
G.sh.forEach(s=>{const dx=s.x-x,dy=s.y-y,d=Math.hypot(dx,dy);if(d<R&&s.type!='wc'){s.vx+=dx/(d||1)*500;s.vy+=dy/(d||1)*500-100}});G.tn.forEach(s=>{const dx=s.x-x,dy=s.y-y,d=Math.hypot(dx,dy);if(d<R){s.vx+=dx/(d||1)*420;s.vy+=dy/(d||1)*420-100}})}
function boom(x,y,R=115,dm=10){snd('boom');G.shake=.35;fx(x,y,'#ffb02e',40,420);fx(x,y,'#555',20,200);
G.p.forEach(p=>{const dx=p.x-x,dy=p.y-y,d=Math.hypot(dx,dy);if(d<R){hurt(p,dm*(1-d/R*.7),null,0,1);p.vx+=dx/(d||1)*480;p.vy=dy/(d||1)*480-160;p.apex=p.y;p.ground=false}});
for(let a=-R;a<=R;a+=T/2)for(let b=-R;b<=R;b+=T/2)if(Math.hypot(a,b)<R*.85&&'P*='.includes(at(x+a,y+b)))put(x+a,y+b,'.');
G.ct=G.ct.filter(c=>{if(dist(c,{x,y})<R&&(c.x!=x||c.y!=y)){setTimeout(()=>G&&boom(c.x,c.y),150);return false}return true})}
const SP={pe:[560,800],wc:[620,0],bow:[0,600],xb:[820,350]};
function useUp(p,d){const it=p.h[p.sel],q=p.q,e=foe(p);if(G.over)return;if(Math.abs(d.x)>.3)p.f=Math.sign(d.x);
if(it=='xb'){if(p.rng=='bow'){const pw=Math.min(1,p.chg);if(p.chg>.25){G.sh.push({x:p.x,y:p.y-8,px:p.x,py:p.y-8,vx:d.x*(500+500*pw),vy:d.y*(500+500*pw),o:p,type:'bow',pw,life:3});snd('bow')}}
else if(p.loaded){p.loaded=false;G.sh.push({x:p.x,y:p.y-8,px:p.x,py:p.y-8,vx:d.x*820,vy:d.y*820,o:p,type:'xb',pw:1,life:3});snd('xb')}else if(p.chg>=.55){p.loaded=true;snd('load')}p.chg=0;return}
if(p.ucd>0||q[it]===0)return;const tx=p.x+d.x*60,ty=p.y+d.y*60,c=[(tx/T|0)*T+20,(ty/T|0)*T+20],t0=at(tx,ty),free=!G.p.some(o=>Math.abs(o.x-c[0])<30&&Math.abs(o.y-c[1])<34);
const shot=ty=>G.sh.push({x:p.x,y:p.y-8,px:p.x,py:p.y-8,vx:d.x*SP[ty][0],vy:d.y*SP[ty][0],o:p,type:ty,pw:1,life:ty=='pe'?2.5:3});
if(it=='ap'){if(p.hp<(p.mx||20)){q.ap--;p.reg+=8;p.ucd=1;snd('eat');fx(p.x,p.y-20,'#f2c230',8,120)}}
else if(it=='pe'){q.pe--;p.ucd=.8;shot('pe');snd('pe')}
else if(it=='wc'){q.wc--;p.ucd=.35;shot('wc');snd('wc')}
else if(it=='web'){const n=dist(p,e)<110&&(e.x-p.x)*d.x>0,x=n?e.x:c[0],y=n?e.y:c[1];if(at(x,y)=='.'){put(x,y,'*');q.web--;p.ucd=.3;snd('put')}}
else if(it=='pl'){if(t0=='.'&&free){put(tx,ty,'P');q.pl--;p.ucd=.15;snd('put')}}
else if(it=='ra'){if(t0=='.'&&SOL.includes(at(tx,ty+T))){put(tx,ty,'=');q.ra--;p.ucd=.15;snd('put')}}
else if(it=='ct'){if(t0=='='&&!G.ct.some(k=>k.x==c[0]&&k.y==c[1])){G.ct.push({x:c[0],y:c[1]});q.ct--;p.ucd=.3;snd('put')}}
else if(it=='fl'){const k=G.ct.find(k=>Math.hypot(k.x-tx,k.y-ty)<44),los=k&&(()=>{for(let i=1;i<=10;i++)if(SOL.includes(at(p.x+(k.x-p.x)*i/10,p.y+(k.y-p.y)*i/10)))return 0;return 1})();p.ucd=.4;snd('fl');if(los){G.ct=G.ct.filter(z=>z!=k);put(k.x,k.y,'.');boom(k.x,k.y,115,22)}else if(t0=='.')G.fi.push({x:c[0],y:c[1],t:6})}
else if(it=='tn'){q.tn--;p.ucd=.5;G.tn.push({x:p.x+d.x*22,y:p.y-10,vx:d.x*200+p.vx*.3,vy:-120+d.y*150,t:3});snd('fuse')}
else if(it=='el'){}
else if(it=='fw'){if(p.ely&&!p.ground){q.fw--;p.gv={x:d.x,y:d.y,t:2.2};p.ucd=.6;snd('fw');fx(p.x,p.y,'#ff6a3a',10,200)}}}
/* hareket */
function move(p,dt){if(Math.abs(p.jx)>.2)p.f=Math.sign(p.jx);for(let n=0;n<30&&!fits(p.x,p.y);n++)p.y-=4;
const web=at(p.x,p.y)=='*',feet=at(p.x,p.y+18),ice=at(p.x,p.y+23)=='I';let s=170*(p.spd?1.5:1)*(p.block?.4:1)*(web?.25:feet=='~'?.55:1);
const want=Math.abs(p.jx)>.2?p.jx*s:0;p.sx=ice?(p.sx||0)*.97+want*.03:want;
if(p.ground&&p.jy<-.55&&!web){p.vy=-490;snd('jump')}
p.glide=!!p.ely&&!p.ground&&p.vy>-30;p.vy=Math.min(p.glide?100:web?60:950,p.vy+1400*dt);
if(p.gv&&p.gv.t>0){p.gv.t-=dt;p.vx=p.gv.x*380;p.vy=p.gv.y*380}else if(p.glide)p.sx=p.f*230+want*.4;
p.ph=(p.ph||0)+Math.abs(p.sx)*dt*.09;
const nx=p.x+(p.sx+p.vx)*dt;if(fits(nx,p.y))p.x=nx;else p.vx=0;p.vx*=Math.max(0,1-5*dt);
p.ground=false;const dy=p.vy*dt,n=Math.ceil(Math.abs(dy)/4)||1;for(let i=0;i<n;i++){if(fits(p.x,p.y+dy/n))p.y+=dy/n;else{if(p.vy>0)p.ground=true;p.vy=0;break}}
if(p.ground){p.apex=p.y;p.glide=false}else p.apex=Math.min(p.apex,p.y);if(feet=='L')hurt(p,4*dt,0,1)}
const bm=(o,a)=>o.bot&&G.horde?(a?.5/(1+G.p.filter(q=>q.bot&&!q.dead).length/8):.6):1;
function ai(p,dt){const e=foe(p);if(!e||G.over)return;p.bt=(p.bt||0)-dt;const dx=e.x-p.x,dy=e.y-p.y,l=Math.hypot(dx,dy)||1,ad=Math.abs(dx),has=t=>p.h.includes(t),pk=t=>{const j=p.h.indexOf(t);if(j>=0)p.sel=j;return j>=0},d={x:dx/l,y:dy/l};
p.jx=ad>(p.cl||60)?Math.sign(dx)*[.6,.85,1][df]:0;p.jy=0;if(p.ground&&((dy<-60&&ad<120)||(p.jx&&!fits(p.x+p.jx*20,p.y))))p.jy=-1;
if(p.bt<=0){p.bt=[.7,.25,.1][df]+Math.random()*[.6,.35,.2][df];p.cl=40+Math.random()*50;if(l<220){drink(p,0);drink(p,1)}
if(Math.random()<[.4,.12,0][df]){}
else if(p.hp<(p.mx||20)*.45&&p.q.ap>0&&p.ucd<=0){pk('ap');useUp(p,d)}
else if(has('mw')&&p.mace>0&&p.ground&&p.q.wc>0&&ad<220&&p.ucd<=0&&Math.random()<.5){pk('wc');useUp(p,{x:0,y:1})}
else if(!p.ground&&p.vy>60&&ad<90&&(has('mw')||has('mb'))&&p.mace>0&&p.y-p.apex>100){pk(has('mw')?'mw':'mb');melee(p,d)}
else if(l<75&&p.ch>.9){pk(Math.random()<.4&&has('ax')?'ax':'sw');melee(p,d)}
else if(has('web')&&p.q.web>0&&l<100&&p.ucd<=0&&Math.random()<.15){pk('web');useUp(p,d)}
else if(has('tn')&&p.q.tn>0&&l<220&&p.ucd<=0&&Math.random()<.3){pk('tn');useUp(p,{x:Math.sign(dx),y:-.2})}
else if(has('xb')&&l>170&&p.ucd<=0){pk('xb');p.rng=Math.random()<.5?'bow':'xb';p.loaded=p.rng=='xb';p.chg=1;useUp(p,{x:d.x,y:d.y-.12});p.ucd=1.4}
else if(has('pe')&&p.q.pe>0&&l>260&&p.ucd<=0&&Math.random()<.2){pk('pe');useUp(p,{x:d.x,y:d.y-.3})}}
p.hold=df>0&&p.off=='sh'&&l<110&&e.ch>.6?1:0;if(p.hold&&!'swax'.includes(p.h[p.sel]))pk('sw')}
function step(dt){G.p.forEach(p=>{if(p.dead)return;if(p.bot)ai(p,dt);['ucd','str','spd','dis','sw','pop'].forEach(k=>p[k]=Math.max(0,(p[k]||0)-dt));const it=p.h[p.sel];
p.ch=Math.min(1,p.ch+dt/({sw:.625,ax:1.25,mw:1.67,mb:1.67}[it]||.6));p.block=!!(p.hold&&p.off=='sh'&&!p.dis&&(it=='sw'||it=='ax'));
if(p.uh&&it=='xb')p.chg=Math.min(3,p.chg+dt);if(p.reg>0){const r=Math.min(p.reg,dt*3);p.reg-=r;p.hp=Math.min(p.mx||20,p.hp+r)}move(p,dt)});
const GS={pe:800,wc:0,bow:600,xb:350};
G.sh=G.sh.filter(s=>{s.px=s.x;s.py=s.y;s.vy+=GS[s.type]*dt;s.x+=s.vx*dt;s.y+=s.vy*dt;s.life-=dt;const o=s.o,e=G.p.find(q=>q.team!=o.team&&!q.dead&&Math.abs(q.x-s.x)<15&&Math.abs(q.y-s.y)<24),wall=SOL.includes(at(s.x,s.y)),hit=!!e;
if(s.type=='pe'){if(wall||hit||s.life<=0){o.x=s.px;o.y=s.py;o.vx=o.vy=0;hurt(o,2,0,1);fx(o.x,o.y,'#a04bd8',20,260);snd('pe');return false}return true}
if(s.type=='wc'){if(wall||hit||s.life<=0){wind(s.px,s.py);return false}return true}
if(G.fi.some(f=>Math.hypot(f.x-s.x,f.y-s.y)<24))s.lit=1;
const c=G.ct.find(c=>Math.hypot(c.x-s.x,c.y-s.y)<24);if(c&&(s.type=='bow'||s.lit)){G.ct=G.ct.filter(z=>z!=c);put(c.x,c.y,'.');boom(c.x,c.y,115,22);return false}
if(hit){hurt(e,(s.type=='bow'?6*s.pw:7)*(o.str?1.5:1)*bm(o,1),s);e.vx+=s.vx*.12;return false}return !wall&&s.life>0});
G.tn=G.tn.filter(s=>{s.t-=dt;s.vy=Math.min(900,s.vy+1400*dt);const ny=s.y+s.vy*dt;if(SOL.includes(at(s.x,ny+12))){s.vy=0;s.vx*=Math.max(0,1-8*dt)}else s.y=ny;const nx=s.x+s.vx*dt;if(SOL.includes(at(nx+s.vx/Math.abs(s.vx||1)*10,s.y)))s.vx*=-.3;else s.x=nx;if(s.t<=0){boom(s.x,s.y,115,10);return false}return true});
G.fi=G.fi.filter(f=>(f.t-=dt)>0);G.pt=G.pt.filter(q=>{q.x+=q.vx*dt;q.y+=q.vy*dt;q.vy+=500*dt;return(q.t-=dt)>0});G.shake=Math.max(0,G.shake-dt)}
/* çizim */
const COL={'#':'#6d6f73',P:'#a9793f','~':'#3b82c4',L:'#f06a1a',I:'#a8d8f0'};
function txt(s,x,y,z=14,a='center'){g.font=`bold ${z}px system-ui`;g.textAlign=a;g.lineWidth=3;g.strokeStyle='#000';g.strokeText(s,x,y);g.fillStyle='#fff';g.fillText(s,x,y)}
const iid=(p,t)=>t=='xb'&&p.rng=='bow'?'bw':t;
function body(p){const c=K[p.k].c,walk=p.ground?Math.sin(p.ph||0)*(Math.abs(p.sx)>5?.7:0):.5,R=(col,x,y,w,h)=>{g.fillStyle=col;g.fillRect(x,y,w,h)},it=p.h[p.sel];
const limb=(x,y,a,col,end)=>{g.save();g.translate(x,y);g.rotate(a);R(col,-3,0,6,13);R(end,-3,9,6,4);g.restore()};
g.save();g.translate(p.x,p.y+19);g.scale(1.35*p.f,1.35);if(p.ely){const w=p.glide?22:12;R('#9a96a8',-14,-28,9,w);R('#6b6880',-14,-28,3,w)}
limb(-1,-26,walk,K[p.k].c,'#c99a70');limb(-3,-13,-walk,'#2b262b','#151215');limb(3,-13,walk,'#3d353b','#1d191d');
R('#3d353b',-7,-28,14,16);R(c,-7,-23,14,4);R('#ffffff33',-5,-27,3,13);skin(g,p.k,-8,-44,16);
g.save();g.translate(2,-25);g.rotate(p.sw>0?-2.5+(.18-p.sw)/.18*2.6:-walk-.25);R(c,-3,0,6,13);R('#e8b88a',-3,9,6,4);g.imageSmoothingEnabled=false;g.drawImage(ico(iid(p,it)),-7,6,18,18);g.restore();
if(p.off=='sh')R('#8a6a3a',p.block?9:5,-27,p.block?5:3,18);if(p.off=='to')R('#d8b83a',-10,-16,4,6);g.restore();
if(p.pop>0)txt('TOTEM!',p.x,p.y-60,18);txt(p.bot?'BOT':p.i+1+'P',p.x,p.y-48,12);g.fillStyle=p.team?'#d9482b':'#2374d9';g.fillRect(p.x-12,p.y+21,24,3);if(it=='xb'&&(p.uh||p.loaded)){const f=p.rng=='bow'?Math.min(1,p.chg):p.loaded?1:Math.min(1,p.chg/.55);g.fillStyle='#000a';g.fillRect(p.x-19,p.y-64,38,8);g.fillStyle=f>=1?'#4ad04a':'#ffd23f';g.fillRect(p.x-17,p.y-62,34*f,4);if(p.rng=='bow'&&p.uh){g.fillStyle='#ddd';g.fillRect(p.x+p.f*(8+10*(1-f)),p.y-10,16,2)}}}
function draw(){const w=cv.width=innerWidth,h=cv.height=innerHeight,s=Math.min(w/(W*T),(h-90)/(H*T));g.imageSmoothingEnabled=false;g.fillStyle=MAPS[map].bg;g.fillRect(0,0,w,h);
g.save();g.translate((w-W*T*s)/2+(G.shake?Math.random()*6-3:0),90);g.scale(s,s);
G.t.forEach((r,y)=>r.forEach((v,x)=>{if(v=='.')return;const X=x*T,Y=y*T;if(v=='*'||v=='=')return g.drawImage(ico(v=='*'?'web':'ra'),X,Y,T,T);g.fillStyle=COL[v];g.fillRect(X,Y,T,T);g.strokeStyle='#0003';g.lineWidth=1;g.strokeRect(X,Y,T,T);if(v=='P'){g.fillStyle='#7a5a2a';g.fillRect(X,Y+19,T,2)}}));
G.fi.forEach(f=>{g.fillStyle='#ff8a1a';g.fillRect(f.x-14,f.y-4,28,20);g.fillStyle='#ffd23f';g.fillRect(f.x-7,f.y+4,14,12)});
G.ct.forEach(c=>g.drawImage(ico('ct'),c.x-18,c.y-14,36,36));G.tn.forEach(t=>{g.drawImage(ico('tn'),t.x-13,t.y-13,26,26);if(t.t<.9&&Math.floor(t.t*10)%2){g.fillStyle='#fffa';g.fillRect(t.x-13,t.y-13,26,26)}});
G.sh.forEach(s=>{if(s.type=='pe'||s.type=='wc')return g.drawImage(ico(s.type),s.x-9,s.y-9,18,18);g.save();g.translate(s.x,s.y);g.rotate(Math.atan2(s.vy,s.vx));g.fillStyle=s.lit?'#ff8a1a':'#ddd';g.fillRect(-12,-1.5,24,3);g.fillStyle='#8a6a4a';g.fillRect(-12,-3,5,6);g.restore()});
G.p.forEach(p=>p.dead||body(p));G.pt.forEach(q=>{g.fillStyle=q.c;g.fillRect(q.x,q.y,5,5)});
G.p.forEach(p=>{if(!p.aim||!p.aim.on)return;const it=p.h[p.sel],sp=it=='pe'?SP.pe:it=='wc'?SP.wc:it=='xb'?(p.rng=='bow'?[500+500*Math.min(1,p.chg),600]:SP.xb):[0,0];let x=p.x,y=p.y-8,vx=p.aim.x*sp[0],vy=p.aim.y*sp[0];g.fillStyle=p.team?'#d9482b':'#2374d9';
if(!sp[0]){for(let i=1;i<5;i++)g.fillRect(p.x+p.aim.x*i*14,p.y-8+p.aim.y*i*14,5,5)}else for(let i=0;i<22;i++){vy+=sp[1]*.04;x+=vx*.04;y+=vy*.04;if(i%2)g.fillRect(x-2,y-2,5,5);if(SOL.includes(at(x,y)))break}});
g.restore();
G.p.forEach(p=>{if(p.bot&&G.horde)return;const x=p.team?w/2+10:10,bw=w/2-20,y0=6+G.p.filter(q=>q.team==p.team).indexOf(p)*38;g.fillStyle='#000a';g.fillRect(x,y0,bw,16);g.fillStyle=p.team?'#d9482b':'#2374d9';g.fillRect(x,y0,bw*Math.max(0,p.hp)/20,16);
txt(`${p.bot?'BOT':p.i+1+'P'} ${K[p.k].n}  ❤ ${Math.ceil(p.hp)}/20${p.dead?' ☠':''}`,x+bw/2,y0+13,12);
txt((p.h.some(t=>t[0]=='m')?(p.mace>0?`Mace: ${p.mace} hit kaldı  `:'Mace KIRILDI  '):'')+(p.str?`💪${Math.ceil(p.str)}s `:'')+(p.spd?`⚡${Math.ceil(p.spd)}s `:'')+(p.loaded?'Arbalet dolu':''),x+bw/2,y0+28,12);
if(p.bot)return;p.h.forEach((t,j)=>{const b=p.btn['s'+j],id=iid(p,t),q=t[0]=='m'?(p.mace>0?p.mace:'X'):p.q[t]??'',v=id+q;if(b.v!==v){b.innerHTML=img(id,32)+`<small>${q}</small>`;b.v=v}b.classList.toggle('on',p.sel==j)});
[['pow',0],['spd',1]].forEach(([id,n])=>{const b=p.btn[id],v=p.pot[n];if(b.v!==v){b.innerHTML=(n?'⚡':'💪')+`<small>${v} iksir</small>`;b.v=v}})});
if(G.horde)txt('Kalan bot: '+G.p.filter(q=>q.bot&&!q.dead).length,w*.75,26,18);if(G.over)txt(G.over+' (Menüden tekrar oyna)',w/2,h/2,30)}
/* kontroller */
const DEF=i=>{const d={joy:[9,70],atk:[28,64],use:[40,78],pow:[47,40],spd:[47,52],sw:[47,28]};for(let s=0;s<9;s++)d['s'+s]=[4+s*5,86];if(i)for(const k in d)d[k]=[100-d[k][0],d[k][1]];return d};
const choose=(p,j)=>{p.sel=j;if(p.h[j]=='el'){p.ely=!p.ely;snd('put')}};const dirOf=p=>p.aim&&p.aim.on?{x:p.aim.x,y:p.aim.y}:{x:p.f,y:0};
const pDown=(p,id)=>{if(id=='use'){p.uh=1;p.chg=0;const it=p.h[p.sel];if(it=='sw'||it=='ax')p.hold=1}};
const pUp=(p,id)=>{if(!G||G.over)return;const d=dirOf(p);if(id=='atk'||id=='slot'&&'swaxmwmb'.includes(p.h[p.sel]))melee(p,d);else useUp(p,d);p.hold=0;p.uh=0;p.aim=null};
const drink=(p,n)=>{if(p.pot[n]&&!p[n?'spd':'str']){p.pot[n]--;G.p.filter(q=>q.team==p.team&&!q.dead&&(q==p||dist(q,p)<=48)).forEach(q=>q[n?'spd':'str']=30);snd('pot')}};
function controls(){const u=$('#ui');u.innerHTML='<div id="top"><button id="ed">Tuşları düzenle</button><button id="rs">Sıfırla</button><button id="mn">Menü</button><button id="st">⚙️ Ayarlar</button></div>';
$('#ed').onclick=()=>{edit=!edit;u.classList.toggle('edit',edit);$('#ed').textContent=edit?'Kaydet ve oyna':'Tuşları düzenle'};
$('#rs').onclick=()=>{save('pos0',0);save('pos1',0);controls()};$('#mn').onclick=()=>{edit=false;u.className='';menu()};$('#st').onclick=openSet;
G.p.forEach(p=>{if(p.bot)return;const pos={...DEF(p.i),...load('pos'+p.i,{})};p.btn={};
for(const id in pos){const sl=/^s\d$/.test(id);if(sl&&+id[1]>=p.h.length||id=='sw'&&!p.h.includes('xb')||id=='atk'||id=='use')continue;const b=document.createElement('button'),pad=sl;p.btn[id]=b;
b.className='c'+(id=='joy'?' joy':pad?' big':'');b.style.cssText=`left:${pos[id][0]}%;top:${pos[id][1]}%;border-color:var(--p${p.i+1});`+(sl?FR(p.h[+id[1]]):'');
b.innerHTML={joy:'<i></i>',atk:'<b>VUR</b><small>sürükle=yön</small>',use:'<b>KULLAN</b><small>sürükle=yön</small>',sw:'🔁<small>Yay/Arb.</small>'}[id]||'';
b.onpointerdown=e=>{b.setPointerCapture(e.pointerId);b.d=1;if(edit)return;const r=b.getBoundingClientRect();b.c=pad?[e.clientX,e.clientY]:[r.x+r.width/2,r.y+r.height/2];
if(id=='joy')return stick(e);if(pad){choose(p,+id[1]);p.aim={x:p.f,y:0,on:0};pDown(p,'use')}else if(id=='pow')drink(p,0);else if(id=='spd')drink(p,1);else if(id=='sw')p.rng=p.rng=='xb'?'bow':'xb',p.loaded=false;else if(sl)choose(p,+id[1])};
const stick=e=>{let x=(e.clientX-b.c[0])/45,y=(e.clientY-b.c[1])/45,l=Math.hypot(x,y);if(l>1)x/=l,y/=l;p.jx=x;p.jy=y;b.firstChild.style.transform=`translate(${x*35}px,${y*35}px)`};
b.onpointermove=e=>{if(!b.d)return;if(edit){const x=Math.max(3,Math.min(97,e.clientX/innerWidth*100)),y=Math.max(8,Math.min(97,e.clientY/innerHeight*100));b.style.left=x+'%';b.style.top=y+'%';pos[id]=[x,y];save('pos'+p.i,pos)}
else if(id=='joy')stick(e);else if(pad){let dx=e.clientX-b.c[0],dy=e.clientY-b.c[1];if(Math.abs(dx)<Math.abs(dy)*.45)dx=0;if(Math.abs(dy)<Math.abs(dx)*.3)dy=0;const l=Math.hypot(dx,dy);if(l>10)p.aim={x:dx/l,y:dy/l,on:1}}};
b.onpointerup=b.onpointercancel=()=>{if(!b.d)return;b.d=0;if(edit)return;if(id=='joy'){p.jx=p.jy=0;b.firstChild.style.transform=''}if(pad)pUp(p,'slot')};u.append(b)}})}
/* klavye ve ayarlar */
const NM=['Sol','Sağ','Zıpla','Aşağı nişan','Vur','Kullan','Güç','Hız','Yay/Arbalet','Önceki','Sonraki'];
const KD=['KeyA KeyD KeyW KeyS KeyF KeyG KeyR KeyT KeyV KeyQ KeyE','ArrowLeft ArrowRight ArrowUp ArrowDown KeyK KeyL KeyO KeyP KeyM KeyN Comma'].map(s=>s.split(' '));
let keys=load('keys2',KD.map(a=>[...a])),wait=null,was=false;const held=new Set();
function kmove(i){const p=G.p[i],k=keys[i];if(!p||p.bot)return;const h=n=>held.has(k[n])?1:0;p.jx=h(1)-h(0);p.jy=-h(2);if(p.jx)p.f=p.jx;
const dn=h(3);p.aim=dn?{x:p.jx?p.jx*.7:0,y:p.jx?.7:1,on:1}:null}
addEventListener('keydown',e=>{audio();if(wait){e.preventDefault();keys[wait[0]][wait[1]]=e.code;save('keys2',keys);wait=null;return panel()}if(!O.kb||!G||edit)return;
const dm=/^(Digit|Numpad)(\d)$/.exec(e.code);if(dm){const p=G.p[dm[1]=='Digit'?0:1];if(p&&!p.bot&&+dm[2]>=1&&+dm[2]<=p.h.length)choose(p,+dm[2]-1);return}
keys.forEach((k,i)=>{const n=k.indexOf(e.code),p=G.p[i];if(n<0||!p||p.bot)return;e.preventDefault();held.add(e.code);if(n<4)return kmove(i);if(e.repeat)return;
if(n==4)melee(p,dirOf(p));if(n==5)pDown(p,'use');if(n==6)drink(p,0);if(n==7)drink(p,1);if(n==8)p.rng=p.rng=='xb'?'bow':'xb',p.loaded=false;if(n==9)choose(p,(p.sel+p.h.length-1)%p.h.length);if(n==10)choose(p,(p.sel+1)%p.h.length)})});
addEventListener('keyup',e=>{held.delete(e.code);if(!G)return;keys.forEach((k,i)=>{const n=k.indexOf(e.code);if(n>=0&&n<4)kmove(i);if(n==5&&G.p[i]&&!G.p[i].bot)pUp(G.p[i],'use')})});
const pn=$('#pn');
function panel(){pn.innerHTML='<h2>Ayarlar</h2><div class="r">'+[['fx','Efekt sesleri'],['mu','Dövüş müziği'],['kb','Klavye']].map(([k,n])=>`<button data-o="${k}" class="${O[k]?'on':''}">${n}: ${O[k]?'açık':'kapalı'}</button>`).join('')+'</div>'+keys.map((k,i)=>`<h3>${i+1}. oyuncu tuşları</h3><div class="r">${k.map((c,n)=>`<button data-k="${i},${n}">${NM[n]}: <b>${wait&&wait[0]==i&&wait[1]==n?'tuşa bas…':c.replace(/Key|Arrow/,'')}</b></button>`).join('')}</div>`).join('')+'<div class="r"><button data-a="def">Varsayılan tuşlar</button>'+(G?'<button data-a="ed">Ekran butonlarının yerini değiştir</button>':'')+'<button data-a="x">Kapat</button></div>'}
const shut=()=>{pn.style.display='none';wait=null;edit=was};
function openSet(){was=edit;edit=true;held.clear();if(G)G.p.forEach(p=>{p.jx=p.jy=p.hold=p.uh=0;p.aim=null});pn.style.display='block';panel()}
pn.onclick=e=>{const b=e.target.closest('button');if(!b)return;const{o,k,a}=b.dataset;if(o){O[o]=!O[o];save('opt',O)}if(k)wait=k.split(',').map(Number);if(a=='def'){keys=KD.map(x=>[...x]);save('keys2',keys)}if(a=='x')return shut();if(a=='ed'){shut();return $('#ed').click()}panel()};
let last=0;(function loop(t){const dt=Math.min(.033,(t-last)/1000||0);last=t;if(G){if(!edit&&!G.over)step(dt);draw()}requestAnimationFrame(loop)})(0);
menu();
</script></body></html>
