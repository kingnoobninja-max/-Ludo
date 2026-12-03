// 日本 LUDO server — Cloudflare Worker + Durable Object (one object per room). Server is authoritative.
const ST=[0,13,26,39],SAFE=new Set([0,8,13,21,26,34,39,47]);
const Q=`学校|がっこう|school|5
先生|せんせい|teacher|5
学生|がくせい|student|5
水|みず|water|5
火|ひ|fire|5
山|やま|mountain|5
川|かわ|river|5
犬|いぬ|dog|5
猫|ねこ|cat|5
友達|ともだち|friend|5
電車|でんしゃ|train|5
日本|にほん|Japan|5
食べる|たべる|to eat|5
飲む|のむ|to drink|5
大きい|おおきい|big|5
小さい|ちいさい|small|5
病院|びょういん|hospital|5
図書館|としょかん|library|5
意味|いみ|meaning|4
理由|りゆう|reason|4
試験|しけん|exam|4
自転車|じてんしゃ|bicycle|4
地図|ちず|map|4
説明|せつめい|explanation|4
親切|しんせつ|kind|4
準備|じゅんび|preparation|4
習慣|しゅうかん|habit|4
経験|けいけん|experience|4
約束|やくそく|promise|4`.split('\n').map(l=>{const a=l.split('|');return{k:a[0],r:a[1],m:a[2],l:+a[3]}});
const rnd=n=>crypto.getRandomValues(new Uint32Array(1))[0]%n;
const shuf=a=>{for(let i=a.length-1;i>0;i--){const j=rnd(i+1);[a[i],a[j]]=[a[j],a[i]]}return a};
export default{fetch(req,env){const m=new URL(req.url).pathname.match(/^\/ws\/([A-Za-z0-9]{4,8})$/);
 if(m)return env.ROOM.get(env.ROOM.idFromName(m[1].toUpperCase())).fetch(req);
 return env.ASSETS.fetch(req)}};
export class Room{
 constructor(){this.reset()}
 reset(){this.P=[];this.host=null;this.g={phase:'lobby',level:'N5',turn:0,dice:0,tok:[],moves:[],quiz:null,cap:null,ch:null,max:4,t0:0,t1:0,log:'',winner:null}}
 fetch(req){if(req.headers.get('Upgrade')!=='websocket')return new Response('WebSocket only',{status:400});
  const [c,s]=Object.values(new WebSocketPair());s.accept();
  s.addEventListener('message',e=>{try{this.msg(s,JSON.parse(e.data))}catch(x){}});
  s.addEventListener('close',()=>this.drop(s));s.addEventListener('error',()=>this.drop(s));
  return new Response(null,{status:101,webSocket:c})}
 state(){const g=this.g,q=g.quiz;return{t:'s',host:this.host,phase:g.phase,level:g.level,turn:g.turn,dice:g.dice,tok:g.tok,moves:g.moves,winner:g.winner,log:g.log,
  players:this.P.map(p=>({id:p.id,name:p.name,seat:p.seat,on:p.on,rd:p.rd,av:p.av,st:g.phase==='ended'?p.st:undefined})),
  max:g.max,dur:g.t1?g.t1-g.t0:0,
  chal:g.ch&&{kanji:g.ch.kanji,meaning:g.ch.meaning,opts:g.ch.opts,att:this.P[g.turn].id,def:this.P[g.cap.dj].id,done:Object.keys(g.ch.a),left:g.ch.end-Date.now()},

  quiz:q&&{kanji:q.kanji,meaning:q.meaning,opts:q.opts,who:q.who,kind:q.kind,left:q.end-Date.now()}}}
 send(){const s=JSON.stringify(this.state());for(const p of this.P)if(p.on)try{p.ws.send(s)}catch(e){}}
 join(ws,m){const g=this.g;let p=this.P.find(x=>x.id===m.id);clearTimeout(this.cl);
  if(p){const o=p.ws;p.ws=ws;p.on=true;try{o.close()}catch(e){}}
  else if(g.phase==='lobby'&&this.P.length<g.max&&m.id){p={id:String(m.id).slice(0,40),name:String(m.name||'Player').slice(0,12),av:String(m.av||'🌸').slice(0,4),rd:false,st:this.newSt(),ws,on:true};this.P.push(p)}
  else return ws.send(JSON.stringify({t:'e',m:'Room full or game already started'}));
  if(!this.host){this.host=p.id;p.rd=true}this.send()}
 msg(ws,m){if(m.t==='join')return this.join(ws,m);
  const p=this.P.find(x=>x.ws===ws);if(!p)return;const g=this.g,me=this.P.indexOf(p),isH=p.id===this.host;
  if(m.t==='level'&&isH&&g.phase==='lobby'&&['N5','N4','N5+N4'].includes(m.v)){g.level=m.v;this.send()}
  else if(m.t==='kick'&&isH&&g.phase==='lobby'){const k=this.P.find(x=>x.id===m.id&&x!==p);if(k){this.P.splice(this.P.indexOf(k),1);try{k.ws.send(JSON.stringify({t:'e',m:'Removed by host'}));k.ws.close()}catch(e){}this.send()}}
  else if(m.t==='start'&&isH&&g.phase==='lobby'&&this.P.length>1&&this.P.every(x=>x.rd)){const n=this.P.length,seats=n==2?[0,2]:[0,1,2,3];
   this.P.forEach((q,i)=>{q.seat=seats[i];q.st=this.newSt();q.skip=0});g.t0=Date.now();g.tok=this.P.map(()=>[-1,-1,-1,-1]);g.turn=0;g.phase='roll';g.log='Game start!';this.send()}
  else if(m.t==='roll'&&g.phase==='roll'&&me===g.turn){g.dice=1+rnd(6);g.moves=[];
   g.tok[me].forEach((pos,k)=>{if(pos<0?g.dice===6:pos+g.dice<=56)g.moves.push(k)});g.log=`${p.name} rolled ${g.dice}`;
   if(!g.moves.length)return this.next();g.phase='move';if(g.moves.length===1)return this.pick(g.moves[0]);this.send()}
  else if(m.t==='move'&&g.phase==='move'&&me===g.turn&&g.moves.includes(m.k))this.pick(m.k);
  else if(m.t==='ans'&&g.quiz&&g.quiz.who===p.id)this.answer(m.i)
  else if(m.t==='ready'&&g.phase==='lobby'&&!isH){p.rd=!p.rd;this.send()}
  else if(m.t==='max'&&isH&&g.phase==='lobby'&&[2,3,4].includes(m.v)&&m.v>=this.P.length){g.max=m.v;this.send()}
  else if(m.t==='cap'&&g.phase==='capchoice'&&me===g.turn)this.capPick(m.c==='k')
  else if(m.t==='cans'&&g.phase==='chal'&&Number.isInteger(m.i)&&(me===g.turn||me===g.cap.dj)&&!(p.id in g.ch.a)){g.ch.a[p.id]=m.i;if(Object.keys(g.ch.a).length>=2)this.resolve();else this.send()}}
 pick(k){const g=this.g,pos=g.tok[g.turn][k],np=pos<0?0:pos+g.dice;
  if(pos<0||np===56)this.ask(k,pos<0?'release':'finish',np);else this.apply(k,np)}
 ask(k,kind,np){const g=this.g,pool=Q.filter(q=>g.level==='N5'?q.l===5:g.level==='N4'?q.l===4:1),c=pool[rnd(pool.length)];
  const d=shuf(pool.filter(q=>q.r!==c.r)).slice(0,3).map(q=>q.r);
  g.quiz={k,kind,np,l:c.l,kanji:c.k,meaning:c.m,r:c.r,opts:shuf([c.r,...d]),who:this.P[g.turn].id,end:Date.now()+15000};
  g.quiz.ans=g.quiz.opts.indexOf(c.r);g.phase='quiz';clearTimeout(this.tm);this.tm=setTimeout(()=>this.answer(-1),15000);this.send()}
 answer(i){const g=this.g,q=g.quiz;if(!q)return;clearTimeout(this.tm);const ok=i===q.ans;g.quiz=null;this.rec(this.P[g.turn],q,q.opts[i],ok);
  g.log=`${ok?'✓':'✗'} ${q.kanji} = ${q.r} (${q.meaning})`;
  if(ok)this.apply(q.k,q.np);else{if(q.kind==='finish')g.tok[g.turn][q.k]=55;this.next()}}
 newSt(){return{q:0,ok:0,n5:[0,0],n4:[0,0],cw:0,cl:0,h:[]}}
 rec(p,q,pick,ok){const s=p.st;s.q++;if(ok)s.ok++;s[q.l===5?'n5':'n4'][ok?0:1]++;s.h.push([q.kanji,q.r,q.meaning,pick||'⏱',ok])}
 apply(k,np){const g=this.g;g.tok[g.turn][k]=np;const v=[];
  if(np<=50){const a=(ST[this.P[g.turn].seat]+np)%52;
   if(!SAFE.has(a))this.P.forEach((o,j)=>{if(j!==g.turn)g.tok[j].forEach((q,z)=>{if(q>=0&&q<=50&&(ST[o.seat]+q)%52===a)v.push([j,z])})})}
  if(!v.length)return this.after(np,0);
  g.cap={k,np,dj:v[0][0],v};g.phase='capchoice';g.log='Capture! Choose how.';clearTimeout(this.tm);this.tm=setTimeout(()=>this.capPick(false),15000);this.send()}
 take(){const g=this.g;g.cap.v.forEach(([j,z])=>g.tok[j][z]=-1)}
 capPick(chal){const g=this.g;if(g.phase!=='capchoice')return;clearTimeout(this.tm);
  if(!chal){this.take();g.log+=' 💥 normal capture';const c=g.cap;g.cap=null;return this.after(c.np,0)}
  g.log='⚔ Kanji challenge!';this.ask2()}
 ask2(){const g=this.g,pool=Q.filter(q=>g.level==='N5'?q.l===5:g.level==='N4'?q.l===4:1),c=pool[rnd(pool.length)];
  const o=shuf([c.r,...shuf(pool.filter(q=>q.r!==c.r)).slice(0,3).map(q=>q.r)]);
  g.ch={kanji:c.k,meaning:c.m,r:c.r,l:c.l,opts:o,ans:o.indexOf(c.r),a:{},end:Date.now()+20000};g.phase='chal';
  clearTimeout(this.tm);this.tm=setTimeout(()=>this.resolve(),20000);this.send()}
 resolve(){const g=this.g,h=g.ch;if(!h)return;clearTimeout(this.tm);const A=this.P[g.turn],D=this.P[g.cap.dj],pa=h.a[A.id],pd=h.a[D.id],oa=pa===h.ans,od=pd===h.ans;
  this.rec(A,h,h.opts[pa],oa);this.rec(D,h,h.opts[pd],od);
  const t=x=>x===undefined?'⏱':h.opts[x];g.log=`${A.name}: ${t(pa)} · ${D.name}: ${t(pd)} · answer ${h.r}`;
  if(oa===od){g.log+=' — tie, new question!';return this.ask2()}
  const c=g.cap;g.ch=null;g.cap=null;
  if(oa){g.cap=c;this.take();g.cap=null;A.st.cw++;D.st.cl++;D.skip=(D.skip||0)+1;g.log+=` — ${A.name} captures!`;return this.after(c.np,0)}
  g.tok[g.turn][c.k]=-1;D.st.cw++;A.st.cl++;A.skip=(A.skip||0)+1;g.log+=` — ${D.name} wins, ${A.name}'s token goes home!`;this.after(c.np,1)}
 after(np,lost){const g=this.g,T=g.tok[g.turn];
  if(T.every(x=>x===56)){g.phase='ended';g.t1=Date.now();g.winner=this.P[g.turn].id;return this.send()}
  if(!lost&&(g.dice===6||np===56)){g.phase='roll';g.moves=[];this.send()}else this.next()}
 next(){const g=this.g,n=this.P.length;for(let i=0;i<n*2;i++){g.turn=(g.turn+1)%n;const p=this.P[g.turn];if(!p.on)continue;if(p.skip>0){p.skip--;continue}break}
  g.phase='roll';g.moves=[];this.send()}
 drop(ws){const g=this.g,p=this.P.find(x=>x.ws===ws);if(!p)return;p.on=false;
  if(g.phase==='lobby')this.P.splice(this.P.indexOf(p),1);
  if(this.host===p.id){const h=this.P.find(x=>x.on);if(h){this.host=h.id;h.rd=true}else if(g.phase==='lobby')this.host=null}
  if(g.phase!=='lobby'&&g.phase!=='ended'&&this.P[g.turn]===p&&['roll','move'].includes(g.phase))this.next();else this.send();
  if(!this.P.some(x=>x.on)){clearTimeout(this.cl);this.cl=setTimeout(()=>{if(!this.P.some(x=>x.on))this.reset()},600000)}}
}
