'use strict';
const APP_VERSION='5.0.1';
/* ═════ helpers ═════ */
const $=(s,r=document)=>r.querySelector(s),$$=(s,r=document)=>[...r.querySelectorAll(s)];
const pad=n=>String(n).padStart(2,'0');
const uid=()=>(window.crypto&&crypto.randomUUID)?crypto.randomUUID():'id-'+Date.now()+'-'+Math.random().toString(16).slice(2);
const esc=s=>String(s).replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
const clamp=(v,a,b)=>Math.min(b,Math.max(a,v));
const r1=v=>Math.round(v*10)/10,r2=v=>Math.round(v*100)/100;
const cap=s=>s.charAt(0).toUpperCase()+s.slice(1);
const TODAY=new Date();TODAY.setHours(0,0,0,0);
function mkey(d){return d.getFullYear()+'-'+pad(d.getMonth()+1)}
const CUR_KEY=mkey(TODAY);
function parseKey(k){const p=k.split('-');return{y:+p[0],m:+p[1]}}
function daysIn(k){const{y,m}=parseKey(k);return new Date(y,m,0).getDate()}
function dimY(y,m0){return new Date(y,m0+1,0).getDate()}
function addMonths(k,n){const{y,m}=parseKey(k);return mkey(new Date(y,m-1+n,1))}
function dateOf(k,day){const{y,m}=parseKey(k);return new Date(y,m-1,clamp(day,1,daysIn(k)))}
function iso(k,day){const d=dateOf(k,day);return d.getFullYear()+'-'+pad(d.getMonth()+1)+'-'+pad(d.getDate())}
const isoD=d=>d.getFullYear()+'-'+pad(d.getMonth()+1)+'-'+pad(d.getDate());
const NF=new Intl.NumberFormat('ru-RU',{maximumFractionDigits:2}),NF0=new Intl.NumberFormat('ru-RU',{maximumFractionDigits:0});
const fmtM=n=>NF.format(r2(n))+' ₽',fmtM0=n=>NF0.format(Math.round(n))+' ₽';
const fmtSign=n=>(n>0?'+':n<0?'−':'')+fmtM(Math.abs(n));
const fmtC=n=>n>=1e6?(n/1e6).toFixed(1).replace('.',',')+' млн':n>=1000?Math.round(n/1000)+'к':String(Math.round(n));
const MONTH_F=new Intl.DateTimeFormat('ru-RU',{month:'long'}),MONTH_S=new Intl.DateTimeFormat('ru-RU',{month:'short'});
const DAY_F=new Intl.DateTimeFormat('ru-RU',{day:'numeric',month:'long'}),WD_S=new Intl.DateTimeFormat('ru-RU',{weekday:'short'});
const FULL_F=new Intl.DateTimeFormat('ru-RU',{weekday:'long',day:'numeric',month:'long',year:'numeric'});
const SHORT_F=new Intl.DateTimeFormat('ru-RU',{day:'2-digit',month:'2-digit',year:'numeric'});
const monthLabel=k=>{const{y,m}=parseKey(k);return cap(MONTH_F.format(new Date(y,m-1,1)))+' '+y};
const monthShort=k=>{const{y,m}=parseKey(k);return MONTH_S.format(new Date(y,m-1,1)).replace('.','')};
function plural(n,f){const a=Math.abs(n)%100,b=a%10;return f[a>10&&a<20?2:(b>1&&b<5?1:(b===1?0:2))]}
const fmtMonths=n=>n+' '+plural(n,['месяц','месяца','месяцев']);
const reduceMotion=matchMedia('(prefers-reduced-motion: reduce)').matches;
function mulberry32(a){return function(){a|=0;a=a+0x6D2B79F5|0;let t=Math.imul(a^a>>>15,1|a);t=t+Math.imul(t^t>>>7,61|t)^t;return((t^t>>>14)>>>0)/4294967296}}
const icon=(n,c='ic')=>'<svg class="'+c+'" aria-hidden="true"><use href="#i-'+n+'"></use></svg>';
const parseMoney=v=>{const n=Number(String(v).trim().replace(/\s+/g,'').replace(',','.'));return isFinite(n)?r2(n):NaN};
/* облегчённый режим: узкий экран / тач / слабый CPU */
let LITE=false;
function evalLite(){
  const narrow=matchMedia('(max-width: 900px)').matches;
  const coarse=matchMedia('(pointer: coarse)').matches;
  const weak=(navigator.hardwareConcurrency||8)<=4;
  LITE=narrow||coarse||weak;
  document.body.classList.toggle('lite',LITE);
}

/* ═════ выплаты: ст. 136 ТК РФ + производственный календарь ═════ */
const DEFAULT_PAY={salary:95000,advance:40000,payDay:5,advanceDay:20};
let PAYCFG={...DEFAULT_PAY};
const NOM=['январь','февраль','март','апрель','май','июнь','июль','август','сентябрь','октябрь','ноябрь','декабрь'];
const PREP=['январе','феврале','марте','апреле','мае','июне','июле','августе','сентябре','октябре','ноябре','декабре'];
const RU_CAL={
  2026:{off:['01-01','01-02','01-05','01-06','01-07','01-08','01-09','02-23','03-09','05-01','05-11','06-12','11-04','12-31'],work:[]},
  2027:{off:['01-01','01-04','01-05','01-06','01-07','01-08','02-22','02-23','03-08','05-03','05-10','06-14','11-04','11-05','12-31'],work:['02-20']}
};
const STATUTORY=['01-01','01-02','01-03','01-04','01-05','01-06','01-07','01-08','02-23','03-08','05-01','05-09','06-12','11-04'];
function isWorkday(d){
  const md=pad(d.getMonth()+1)+'-'+pad(d.getDate()),dow=d.getDay(),cal=RU_CAL[d.getFullYear()];
  if(cal){if(cal.work.includes(md))return true;if(dow===0||dow===6)return false;return !cal.off.includes(md)}
  if(dow===0||dow===6)return false;return !STATUTORY.includes(md);
}
function payDate(y,m,day){const d=new Date(y,m-1,day);let g=0;while(!isWorkday(d)&&g++<40)d.setDate(d.getDate()-1);return d}
function nextWorkday(d){const x=new Date(d);let g=0;while(!isWorkday(x)&&g++<40)x.setDate(x.getDate()+1);return x}
function salaryFor(k){const p=parseKey(k),nk=parseKey(addMonths(k,1));return{date:payDate(nk.y,nk.m,PAYCFG.payDay),orig:new Date(nk.y,nk.m-1,PAYCFG.payDay),title:'Зарплата за '+NOM[p.m-1],period:'за '+NOM[p.m-1]}}
function advanceFor(k){const p=parseKey(k);return{date:payDate(p.y,p.m,PAYCFG.advanceDay),orig:new Date(p.y,p.m-1,PAYCFG.advanceDay),note:'за '+NOM[p.m-1],period:'за '+NOM[p.m-1]}}
function nextPaydays(){
  const out=[];
  for(let off=0;off<=3;off++){
    const k=addMonths(CUR_KEY,off),s=salaryFor(addMonths(k,-1)),a=advanceFor(k);
    out.push({date:s.date,kind:'Зарплата',amount:PAYCFG.salary,period:s.period,orig:s.orig,shifted:s.date.getTime()!==s.orig.getTime()});
    out.push({date:a.date,kind:'Аванс',amount:PAYCFG.advance,period:a.period,orig:a.orig,shifted:a.date.getTime()!==a.orig.getTime()});
  }
  return out.filter(p=>p.date>=TODAY).sort((a,b)=>a.date-b.date);
}

/* ═════ кредиты: математика ═════ */
function annuity(b,rate,n){if(n<=0)return b;const i=rate/1200;if(i<=0)return b/n;return b*i/(1-Math.pow(1+i,-n))}
function simulate(b,rate,pay,cap=600){
  const i=rate/1200;let bal=b,ti=0,rows=[];
  if(bal<=0.005)return{months:0,totalInterest:0,schedule:[],paidOff:true};
  for(let m=1;m<=cap&&bal>0.005;m++){
    const interest=bal*i;
    if(i>0&&pay<=interest)return{months:Infinity,totalInterest:Infinity,schedule:rows,paidOff:false,stuck:true};
    const p=Math.min(pay,bal+interest),pr=p-interest;
    bal=Math.max(0,bal-pr);ti+=interest;rows.push({m,payment:p,interest,principal:pr,balance:bal});
  }
  return{months:rows.length,totalInterest:ti,schedule:rows,paidOff:bal<=0.005};
}
const loanById=id=>state.loans.find(l=>l.id===id);
const loanMonthly=l=>l.monthlyPayment>0?l.monthlyPayment:annuity(l.principal,l.rate,l.termMonths);
const activeLoans=()=>state.loans.filter(l=>l.balance>0.005);
const loanRemaining=l=>l.balance<=0.005?0:simulate(l.balance,l.rate,loanMonthly(l)).months;
function contractRemaining(l){
  const s=new Date(l.startDate+'T00:00:00'),end=new Date(s.getFullYear(),s.getMonth()+l.termMonths,s.getDate());
  let m=(end.getFullYear()-TODAY.getFullYear())*12+(end.getMonth()-TODAY.getMonth());
  if(end.getDate()<TODAY.getDate())m--;return Math.max(1,m);
}
function loanNextDate(l){
  if(l.balance<=0.005)return null;
  let d=new Date(TODAY.getFullYear(),TODAY.getMonth(),clamp(l.paymentDay,1,dimY(TODAY.getFullYear(),TODAY.getMonth())));
  if(d<TODAY)d=new Date(TODAY.getFullYear(),TODAY.getMonth()+1,clamp(l.paymentDay,1,dimY(TODAY.getFullYear(),TODAY.getMonth()+1)));
  return nextWorkday(d);
}
function loanTotals(){
  const act=activeLoans(),debt=act.reduce((s,l)=>s+l.balance,0),burden=act.reduce((s,l)=>s+loanMonthly(l),0);
  const fut=act.reduce((s,l)=>{const sm=simulate(l.balance,l.rate,loanMonthly(l));return s+(isFinite(sm.totalInterest)?sm.totalInterest:0)},0);
  let inc=0,c=0;for(let o=0;o<3;o++){const s=sums(monthTx(addMonths(CUR_KEY,-o))).inc;if(s>0){inc+=s;c++}}
  const avg=c?inc/c:0;return{debt,burden,fut,avg,pdn:avg>0?burden/avg*100:null,count:act.length};
}
function earlyPreview(l,amount,strategy){
  const A=loanMonthly(l),before=simulate(l.balance,l.rate,A),nb=Math.max(0,l.balance-amount);
  let after,newPay=A;
  if(strategy==='payment'){newPay=annuity(nb,l.rate,contractRemaining(l));after=simulate(nb,l.rate,newPay)}else after=simulate(nb,l.rate,A);
  return{newBalance:nb,monthsBefore:before.months,monthsAfter:after.months,saved:Math.max(0,(isFinite(before.totalInterest)?before.totalInterest:0)-(isFinite(after.totalInterest)?after.totalInterest:0)),newPay,payBefore:A};
}
function applyPayment(l,p,dir){
  l.balance=Math.max(0,r2(l.balance-dir*p.principal));
  if(dir>0&&p.newPayment!=null)l.monthlyPayment=p.newPayment;
  if(dir<0&&p.prevPayment!=null)l.monthlyPayment=p.prevPayment;
}
function loanTx(l,p){
  return{id:uid(),type:'expense',title:(p.kind==='early'?'Досрочный платёж · ':'Платёж · ')+l.name,amount:r2(p.amount),categoryId:'loans',date:p.date,note:p.kind==='early'?(p.strategy==='term'?'Сокращение срока':'Уменьшение платежа'):'Плановый платёж',createdAt:new Date(p.date+'T12:00:00').getTime(),linkedLoanId:l.id,linkedPaymentId:p.id};
}

/* ═════ seed ═════ */
const PALETTE=['#C8F542','#2EE6A8','#4CC9F0','#60A5FA','#A78BFA','#F471B5','#FF5C7A','#FB923C','#FFB020','#9DB8AC'];
const ICON_CHOICES=['cart','cup','car','home','ticket','heart','bag','bolt','banknote','coins','spark','dots','bank','percent'];
const SEED_CATS=[
  {id:'home',name:'Жильё',icon:'home',color:'#A78BFA',limit:45000,kind:'expense'},
  {id:'groceries',name:'Продукты',icon:'cart',color:'#C8F542',limit:18000,kind:'expense'},
  {id:'cafe',name:'Кафе и рестораны',icon:'cup',color:'#FFB020',limit:8000,kind:'expense'},
  {id:'transport',name:'Транспорт',icon:'car',color:'#4CC9F0',limit:6000,kind:'expense'},
  {id:'fun',name:'Развлечения',icon:'ticket',color:'#F471B5',limit:7000,kind:'expense'},
  {id:'health',name:'Здоровье',icon:'heart',color:'#2EE6A8',limit:5000,kind:'expense'},
  {id:'shopping',name:'Покупки',icon:'bag',color:'#FB923C',limit:10000,kind:'expense'},
  {id:'subs',name:'Подписки',icon:'bolt',color:'#60A5FA',limit:1500,kind:'expense'},
  {id:'loans',name:'Кредиты',icon:'bank',color:'#FF5C7A',limit:35000,kind:'expense'},
  {id:'salary',name:'Зарплата',icon:'banknote',color:'#2EE6A8',limit:0,kind:'income'},
  {id:'freelance',name:'Фриланс',icon:'spark',color:'#4CC9F0',limit:0,kind:'income'},
  {id:'other-in',name:'Другое',icon:'coins',color:'#9DB8AC',limit:0,kind:'income'}
];
function seedLoans(){
  const loans=[],txs=[],windowStart=addMonths(CUR_KEY,-5);
  const addTx=(l,p)=>{if(p.date.slice(0,7)>=windowStart)txs.push(loanTx(l,p))};
  const mk=(id,name,bank,principal,rate,term,startOffset,payDay,color,strategy)=>{
    const sk=addMonths(CUR_KEY,-startOffset);
    const l={id,name,bank,principal,rate,termMonths:term,startDate:iso(sk,payDay),balance:principal,paymentDay:payDay,monthlyPayment:r2(annuity(principal,rate,term)),earlyStrategy:strategy,color,payments:[],createdAt:dateOf(sk,payDay).getTime()};
    loans.push(l);return l;
  };
  const reg=(l,k,day)=>{
    const d=dateOf(k,day);if(d>TODAY||l.balance<=0)return;
    const interest=r2(l.balance*l.rate/1200),pay=r2(Math.min(loanMonthly(l),l.balance+interest)),principal=r2(pay-interest);
    const p={id:uid(),date:isoD(d),amount:pay,kind:'regular',interest,principal,prevPayment:null,newPayment:null,saved:0,note:''};
    l.payments.push(p);applyPayment(l,p,1);addTx(l,p);
  };
  const early=(l,k,day,amount)=>{
    const d=dateOf(k,day);if(d>TODAY||l.balance<=0)return;
    const amt=Math.min(amount,l.balance),pv=earlyPreview(l,amt,l.earlyStrategy);
    const p={id:uid(),date:isoD(d),amount:r2(amt),kind:'early',interest:0,principal:r2(amt),strategy:l.earlyStrategy,prevPayment:l.earlyStrategy==='payment'?loanMonthly(l):null,newPayment:l.earlyStrategy==='payment'?r2(pv.newPay):null,saved:r2(pv.saved),note:l.earlyStrategy==='term'?'Сокращение срока':'Уменьшение платежа'};
    l.payments.push(p);applyPayment(l,p,1);addTx(l,p);
  };
  const cash=mk('loan-cash','Кредит наличными','СберБанк',600000,24.9,36,13,10,'#FF5C7A','term');
  for(let o=12;o>=0;o--){const k=addMonths(CUR_KEY,-o);reg(cash,k,10);if(o===3)early(cash,k,20,50000)}
  const laptop=mk('loan-laptop','Рассрочка на ноутбук','М.Видео',120000,0,12,4,25,'#60A5FA','payment');
  for(let o=3;o>=0;o--)reg(laptop,addMonths(CUR_KEY,-o),25);
  return{loans,txs};
}
function seedTransactions(){
  const tx=[],rng=mulberry32(20261227);
  const push=(k,day,type,title,amount,cat,note)=>{tx.push({id:uid(),type,title,amount:r2(amount),categoryId:cat,date:iso(k,day),note:note||'',createdAt:dateOf(k,day).getTime()+43200000})};
  const pushD=(d,type,title,amount,cat,note)=>{tx.push({id:uid(),type,title,amount:r2(amount),categoryId:cat,date:isoD(d),note:note||'',createdAt:d.getTime()+43200000})};
  const td=TODAY.getDate(),sd=d=>Math.max(1,Math.round(d*td/27)),K=CUR_KEY;
  const paySeed=k=>{const a=advanceFor(k),s=salaryFor(k);
    if(a.date<=TODAY)pushD(a.date,'income','Аванс',PAYCFG.advance,'salary',a.note);
    if(s.date<=TODAY)pushD(s.date,'income',s.title,PAYCFG.salary,'salary')};
  for(let o=0;o<=5;o++)paySeed(addMonths(K,-o));
  const s6=salaryFor(addMonths(K,-6));if(s6.date<=TODAY)pushD(s6.date,'income',s6.title,PAYCFG.salary,'salary');
  push(K,sd(12),'income','Проект на фрилансе',28000,'freelance','Лендинг для кофейни');
  push(K,sd(8),'income','Кэшбэк за ноябрь',1240,'other-in','По карте банка');
  push(K,sd(1),'expense','Яндекс Плюс',399,'subs');push(K,sd(1),'expense','iCloud 200 ГБ',149,'subs');push(K,sd(1),'expense','Telegram Premium',299,'subs');
  push(K,sd(3),'expense','Аренда квартиры',38000,'home','Перевод арендодателю');
  push(K,sd(6),'expense','ЖКХ и интернет',5120,'home','Квитанция + Ростелеком');
  push(K,sd(2),'expense','Пятёрочка',1642,'groceries');push(K,sd(7),'expense','ВкусВилл',2310,'groceries');
  push(K,sd(11),'expense','Лента',3960,'groceries','Закупка на неделю');push(K,sd(16),'expense','Пятёрочка',1287,'groceries');
  push(K,sd(21),'expense','ВкусВилл',1930,'groceries');push(K,sd(25),'expense','Ашан',3415,'groceries');
  push(K,sd(4),'expense','Даблби',390,'cafe');push(K,sd(9),'expense','Шаверма на районе',320,'cafe');
  push(K,sd(13),'expense','Обед с командой',1450,'cafe');push(K,sd(18),'expense','Кофе с собой',260,'cafe');
  push(K,sd(22),'expense','Ужин с Аней',3200,'cafe','Ткемали, её день рождения');
  push(K,sd(26),'expense','Пекарня «Волконский»',540,'cafe');push(K,sd(27),'expense','Завтрак в кофейне',480,'cafe');
  push(K,sd(5),'expense','Яндекс Go',486,'transport');push(K,sd(10),'expense','Метро «Тройка»',500,'transport','Пополнение');
  push(K,sd(17),'expense','Яндекс Go',412,'transport');push(K,sd(24),'expense','Каршеринг',760,'transport');
  push(K,sd(8),'expense','Кинотеатр «Каро»',900,'fun','Вечерний сеанс');push(K,sd(14),'expense','Steam',1299,'fun','Зимняя распродажа');
  push(K,sd(20),'expense','Боулинг с друзьями',1800,'fun');push(K,sd(26),'expense','Каток',950,'fun');
  push(K,sd(6),'expense','Аптека «Ригла»',860,'health');push(K,sd(15),'expense','Спортзал',2400,'health','Абонемент на месяц');
  push(K,sd(23),'expense','Витамины',1190,'health');
  push(K,sd(7),'expense','Ozon',3450,'shopping','Наушники');push(K,sd(12),'expense','Wildberries',2190,'shopping','Подарки к Новому году');
  push(K,sd(19),'expense','Lamoda',3300,'shopping','Зимние ботинки, скидка 40%');push(K,sd(26),'expense','Подарок маме',1890,'shopping','Сертификат в спа');
  const pools={groceries:['Пятёрочка','ВкусВилл','Лента','Ашан','Перекрёсток'],cafe:['Даблби','Кофе с собой','Бизнес-ланч','Шаверма','Пекарня «Волконский»','Ужин с друзьями'],transport:['Яндекс Go','Метро «Тройка»','Каршеринг'],fun:['Кинотеатр «Каро»','Steam','Боулинг','Концерт','Каток'],health:['Аптека «Ригла»','Витамины','Массаж'],shopping:['Ozon','Wildberries','Lamoda','DNS','Читай-город']};
  const pick=a=>a[Math.floor(rng()*a.length)],spread=()=>2+Math.floor(rng()*26);
  for(let o=1;o<=5;o++){
    const k=addMonths(CUR_KEY,-o);
    if(rng()>.45)push(k,12,'income','Проект на фрилансе',15000+Math.round(rng()*22000),'freelance');
    push(k,8,'income','Кэшбэк',900+Math.round(rng()*800),'other-in');
    push(k,3,'expense','Аренда квартиры',38000,'home');
    push(k,6,'expense','ЖКХ и интернет',4800+Math.round(rng()*900),'home');
    push(k,1,'expense','Яндекс Плюс',399,'subs');push(k,1,'expense','iCloud 200 ГБ',149,'subs');push(k,1,'expense','Telegram Premium',299,'subs');
    for(let i=0,n=4+Math.floor(rng()*3);i<n;i++)push(k,spread(),'expense',pick(pools.groceries),1200+Math.round(rng()*2800),'groceries');
    for(let i=0,n=3+Math.floor(rng()*3);i<n;i++)push(k,spread(),'expense',pick(pools.cafe),250+Math.round(rng()*1600),'cafe');
    if(rng()>.5)push(k,spread(),'expense','Ужин в ресторане',2500+Math.round(rng()*1500),'cafe');
    for(let i=0,n=2+Math.floor(rng()*2);i<n;i++)push(k,spread(),'expense',pick(pools.transport),300+Math.round(rng()*600),'transport');
    for(let i=0,n=1+Math.floor(rng()*3);i<n;i++)push(k,spread(),'expense',pick(pools.fun),700+Math.round(rng()*1600),'fun');
    push(k,15,'expense','Спортзал',2400,'health');
    if(rng()>.4)push(k,spread(),'expense',pick(pools.health),800+Math.round(rng()*1400),'health');
    for(let i=0,n=1+Math.floor(rng()*3);i<n;i++)push(k,spread(),'expense',pick(pools.shopping),1500+Math.round(rng()*3500),'shopping');
    if(o===1)push(k,spread(),'expense','Подарки',3200,'shopping');
  }
  return tx;
}

/* ═════ state ═════ */
const LS='kopeyka.v5',OLD_KEYS=['kopeyka.v4','kopeyka.v3','kopeyka.v2','kopeyka.v1'];
function fresh(){const sl=seedLoans();return{v:5,sound:true,profile:{name:'Андрей',color:'#C8F542'},pay:{...DEFAULT_PAY},categories:SEED_CATS.map(c=>({...c})),transactions:[...seedTransactions(),...sl.txs],loans:sl.loans,views:[]}}
function normalize(s){
  s.v=5;
  if(!s.profile||typeof s.profile.name!=='string')s.profile={name:'Андрей',color:'#C8F542'};
  if(!s.profile.color)s.profile.color='#C8F542';
  if(!s.pay)s.pay={...DEFAULT_PAY};
  ['salary','advance','payDay','advanceDay'].forEach(k=>{if(!(s.pay[k]>0))s.pay[k]=DEFAULT_PAY[k]});
  if(!Array.isArray(s.loans))s.loans=[];
  if(!Array.isArray(s.views))s.views=[];
  if(!Array.isArray(s.categories)||!s.categories.length)s.categories=SEED_CATS.map(c=>({...c}));
  if(!s.categories.some(c=>c.id==='loans'))s.categories.splice(s.categories.findIndex(c=>c.kind==='income'),0,{id:'loans',name:'Кредиты',icon:'bank',color:'#FF5C7A',limit:35000,kind:'expense'});
  if(!Array.isArray(s.transactions))s.transactions=[];
  if(typeof s.sound!=='boolean')s.sound=true;
  return s;
}
function loadState(){
  try{const s=JSON.parse(localStorage.getItem(LS));if(s&&Array.isArray(s.transactions))return normalize(s)}catch(e){}
  for(const k of OLD_KEYS){try{const s=JSON.parse(localStorage.getItem(k));if(s&&Array.isArray(s.transactions)){const n=normalize(s);localStorage.setItem(LS,JSON.stringify(n));return n}}catch(e){}}
  return fresh();
}
function save(){try{localStorage.setItem(LS,JSON.stringify(state))}catch(e){}}
let state=loadState();PAYCFG=state.pay;
let viewMonth=CUR_KEY,ui={query:'',type:'all',cat:'all',sort:'date-desc'};
let sel=new Set(),lastAdded=null,catMap=new Map(),drawerLoanId=null;
const BUILTIN=[
  {id:'all',name:'Все',query:'',type:'all',cat:'all',sort:'date-desc'},
  {id:'exp',name:'Расходы',query:'',type:'expense',cat:'all',sort:'date-desc'},
  {id:'inc',name:'Доходы',query:'',type:'income',cat:'all',sort:'date-desc'},
  {id:'loans-view',name:'Кредиты',query:'',type:'expense',cat:'loans',sort:'date-desc'},
  {id:'big',name:'Крупные траты',query:'',type:'expense',cat:'all',sort:'amount-desc'}
];
const allViews=()=>[...BUILTIN,...state.views];
const matchView=()=>{const v=allViews().find(v=>(v.query||'')===ui.query&&(v.type||'all')===ui.type&&(v.cat||'all')===ui.cat&&(v.sort||'date-desc')===ui.sort);return v?v.id:null};

/* ═════ derived ═════ */
const monthTx=k=>state.transactions.filter(t=>t.date.startsWith(k));
function sums(list){let i=0,e=0;for(const t of list){if(t.type==='income')i+=t.amount;else e+=t.amount}return{inc:i,exp:e,bal:i-e}}
const expenseCats=()=>state.categories.filter(c=>c.kind==='expense');
function byCat(k){const m=new Map();for(const t of monthTx(k))if(t.type==='expense')m.set(t.categoryId,(m.get(t.categoryId)||0)+t.amount);return m}
const totalLimit=()=>expenseCats().reduce((s,c)=>s+c.limit,0);
function filteredTx(){
  let list=monthTx(viewMonth);
  if(ui.type!=='all')list=list.filter(t=>t.type===ui.type);
  if(ui.cat!=='all')list=list.filter(t=>t.categoryId===ui.cat);
  if(ui.query){const q=ui.query.toLowerCase();list=list.filter(t=>(t.title+' '+(t.note||'')+' '+((catMap.get(t.categoryId)||{}).name||'')).toLowerCase().includes(q))}
  const cmp={'date-desc':(a,b)=>b.date.localeCompare(a.date)||b.createdAt-a.createdAt,'date-asc':(a,b)=>a.date.localeCompare(b.date)||a.createdAt-b.createdAt,'amount-desc':(a,b)=>b.amount-a.amount,'amount-asc':(a,b)=>a.amount-b.amount}[ui.sort];
  return [...list].sort(cmp);
}
function dayLabel(ds){
  const d=new Date(ds+'T00:00:00'),diff=Math.round((TODAY-d)/86400000);
  const base=DAY_F.format(d)+(d.getFullYear()!==TODAY.getFullYear()?' '+d.getFullYear():'');
  if(diff===0)return 'Сегодня · '+base;if(diff===1)return 'Вчера · '+base;return base+' · '+WD_S.format(d);
}
function highlight(title,q){
  if(!q)return esc(title);
  const i=title.toLowerCase().indexOf(q.toLowerCase());if(i<0)return esc(title);
  return esc(title.slice(0,i))+'<mark>'+esc(title.slice(i,i+q.length))+'</mark>'+esc(title.slice(i+q.length));
}

/* ═════ sound ═════ */
let AC=null,master=null;
function ac(){if(!AC){const C=window.AudioContext||window.webkitAudioContext;if(!C)return null;AC=new C();master=AC.createGain();master.gain.value=state.sound?0.5:0;master.connect(AC.destination)}if(AC.state==='suspended')AC.resume();return AC}
function tone(f,t0,dur,type,vol,slide){
  if(!state.sound)return;const a=ac();if(!a)return;
  const o=a.createOscillator(),g=a.createGain(),t=a.currentTime+t0;
  o.type=type||'sine';o.frequency.setValueAtTime(f,t);
  if(slide)o.frequency.exponentialRampToValueAtTime(slide,t+dur);
  g.gain.setValueAtTime(.0001,t);g.gain.exponentialRampToValueAtTime(vol||.12,t+.012);g.gain.exponentialRampToValueAtTime(.0001,t+dur);
  o.connect(g);g.connect(master);o.start(t);o.stop(t+dur+.05);
}
const SFX={
  add(){tone(660,0,.12,'triangle',.14);tone(990,.09,.16,'triangle',.12)},
  pay(){tone(520,0,.1,'triangle',.13);tone(780,.08,.14,'triangle',.11)},
  early(){tone(523,0,.12,'triangle',.12);tone(659,.08,.12,'triangle',.12);tone(784,.16,.2,'triangle',.12);tone(1046,.26,.22,'triangle',.09)},
  del(){tone(300,0,.16,'sine',.12,140)},undo(){tone(440,0,.1,'sine',.1,660)},
  click(){tone(520,0,.05,'square',.045)},
  ok(){tone(523,0,.12,'triangle',.1);tone(659,.07,.12,'triangle',.1);tone(784,.14,.18,'triangle',.1)},
  err(){tone(180,0,.18,'sawtooth',.07,120)}
};

/* ═════ toasts ═════ */
function toast(msg,opt){
  opt=opt||{};const type=opt.type||'info',undo=opt.undo||null,action=opt.action||null,dur=opt.dur||(undo||action?9000:6500);
  const box=$('#toasts');if(box.children.length>=4)box.firstChild.remove();
  const el=document.createElement('div');el.className='toast t-'+type;el.setAttribute('role','status');
  const icn={success:'check',danger:'trash',info:'info',warn:'alert'}[type];
  el.innerHTML='<span class="t-ic">'+icon(icn,'ic ic-sm')+'</span><div class="t-msg">'+msg+'</div>'+
    (action?'<button class="t-undo t-act" type="button">'+esc(action.label)+'</button>':'')+
    (undo?'<button class="t-undo" type="button">Отменить</button>':'')+
    '<button class="t-x" type="button" aria-label="Закрыть">'+icon('x','ic ic-sm')+'</button><i class="t-bar" style="animation-duration:'+dur+'ms"></i>';
  box.appendChild(el);
  const kill=()=>{el.classList.add('out');setTimeout(()=>el.remove(),330)};
  const tm=setTimeout(kill,dur);
  el.querySelector('.t-x').addEventListener('click',()=>{clearTimeout(tm);kill()});
  if(undo)el.querySelector('.t-undo:not(.t-act)').addEventListener('click',e=>{clearTimeout(tm);e.currentTarget.disabled=true;undo();kill()});
  if(action)el.querySelector('.t-act').addEventListener('click',e=>{clearTimeout(tm);e.currentTarget.disabled=true;action.fn();kill()});
  return el;
}

/* ═════ count-up ═════ */
const prevCounts={},rafMap={};
function countTo(el,key,to,fmt){
  if(!el)return;
  const from=(key in prevCounts)?prevCounts[key]:0;prevCounts[key]=to;
  if(rafMap[key])cancelAnimationFrame(rafMap[key]);
  if(reduceMotion||LITE||Math.abs(to-from)<1){el.textContent=fmt(to);return}
  const t0=performance.now(),dur=680;
  const step=t=>{const p=Math.min(1,(t-t0)/dur),e=1-Math.pow(1-p,3);el.textContent=fmt(from+(to-from)*e);if(p<1)rafMap[key]=requestAnimationFrame(step)};
  rafMap[key]=requestAnimationFrame(step);
}

/* ═════ profile ═════ */
function renderProfile(){
  const n=state.profile.name||'Друг',initial=(n.trim()[0]||'К').toUpperCase();
  const av=$('#navAvatar');av.textContent=initial;av.style.background='linear-gradient(135deg,'+state.profile.color+',#2EE6A8)';
  $('#navName').textContent=n;
  $('#hello').textContent='Привет, '+n+' 👋';
  $('#footName').textContent=n;
  $('#appVer').textContent='v'+APP_VERSION;
  document.title='Копейка · '+n;
}

/* ═════ renders ═════ */
function renderAll(anim){
  catMap=new Map(state.categories.map(c=>[c.id,c]));
  renderProfile();renderNavMonth();renderOverview(anim);renderDonut(anim);renderArea(anim);
  renderBudgets(anim);renderLoans(anim);renderToolbar();renderChips();renderTx();renderAnalytics(anim);updateBulk();
  requestAnimationFrame(measure);
}
function renderNavMonth(){
  const el=$('#navMonth');
  el.textContent=monthLabel(viewMonth);
  el.setAttribute('data-action','nav-today');el.setAttribute('role','button');el.setAttribute('tabindex','0');
  el.title='Нажмите, чтобы вернуться к текущему месяцу';
  $('#navToday').classList.toggle('hidden',viewMonth===CUR_KEY);
}
function renderOverview(anim){
  const list=monthTx(viewMonth),{inc,exp,bal}=sums(list);
  const isCur=viewMonth===CUR_KEY,isPast=viewMonth<CUR_KEY,dim=daysIn(viewMonth),dayNow=isCur?TODAY.getDate():(isPast?dim:0);
  $('#ovMonthChip').textContent=monthLabel(viewMonth).toUpperCase();
  const dc=$('#daysChip');
  if(isCur){const n=dim-dayNow;dc.textContent='осталось '+n+' '+plural(n,['день','дня','дней']);dc.className='chip chip-amber'}
  else if(isPast){dc.textContent='месяц закрыт';dc.className='chip chip-sage'}
  else{dc.textContent='планирование';dc.className='chip chip-cyan'}
  const bv=$('#balVal');bv.classList.toggle('neg',bal<0);
  countTo(bv,'bal',bal,fmtM);countTo($('#incVal'),'inc',inc,v=>NF0.format(Math.round(v)));countTo($('#expVal'),'exp',exp,v=>NF0.format(Math.round(v)));
  const rate=inc>0?bal/inc*100:0;renderGauge(rate,anim);
  $('#gaugeNote').textContent=bal>=0?'Отложено '+fmtM0(bal)+' из '+fmtM0(inc):'Перерасход '+fmtM0(-bal);
  const np=nextPaydays().slice(0,2),shifted=np.filter(p=>p.shifted);
  $('#nextPay').innerHTML='<span class="np-label">Ближайшие выплаты</span>'+
    np.map(p=>'<span class="np-item" title="'+p.kind+' '+p.period+(p.shifted?' · перенос с '+DAY_F.format(p.orig)+' — выплата накануне (ст. 136 ТК РФ)':'')+'">'+icon('calendar')+'<b>'+p.kind+'</b><span class="np-for">'+p.period+'</span> '+DAY_F.format(p.date)+(p.shifted?'<span class="np-shift">*</span>':'')+'<span class="np-amt">+'+NF0.format(p.amount)+' ₽</span></span>').join('<span class="np-sep">·</span>')+
    (shifted.length?'<span class="np-note">* перенос с '+shifted.map(p=>DAY_F.format(p.orig)).join(' и ')+' — выплата накануне, в последний рабочий день перед датой (ст. 136 ТК РФ)</span>':'');
  const avg=dayNow>0?exp/dayNow:0,maxE=list.filter(t=>t.type==='expense').sort((a,b)=>b.amount-a.amount)[0];
  const forecast=isCur?Math.round(avg*dim):(isPast?exp:0),lim=totalLimit(),remain=lim-exp,fBad=isCur&&forecast>lim,lt=loanTotals();
  let tiles=
    tile('calendar','var(--cyan)','Расход в день',fmtM0(avg),isCur?'за '+dayNow+' '+plural(dayNow,['день','дня','дней']):(isPast?'за весь месяц':'—'),'')+
    tile('up-right','var(--magenta)','Крупнейшая трата',maxE?fmtM(maxE.amount):'—',maxE?esc(maxE.title):'пока нет расходов','')+
    tile('trend','var(--amber)','Прогноз на конец месяца',fmtM0(forecast),isCur?(fBad?'выше лимита на '+fmtM0(forecast-lim):'в рамках лимита'):(isPast?'факт за месяц':'месяц не начался'),isCur?(fBad?'bad':'good'):'')+
    tile('target',remain<0?'var(--coral)':'var(--lime)','Свободный лимит',fmtM0(remain),remain<0?'лимит превышен':'из '+fmtM0(lim),remain<0?'bad':'good');
  if(lt.count>0){
    const col=lt.pdn==null?'var(--sage)':lt.pdn>50?'var(--coral)':lt.pdn>30?'var(--amber)':'var(--mint)';
    tiles+=tile('bank','var(--coral)','Остаток по кредитам',fmtM0(lt.debt),lt.count+' '+plural(lt.count,['активный кредит','активных кредита','активных кредитов']),'')+
      tile('percent',col,'Долговая нагрузка',lt.pdn==null?'—':Math.round(lt.pdn)+'%',fmtM0(lt.burden)+'/мес · '+(lt.pdn==null?'нет данных о доходе':lt.pdn>50?'высокая':lt.pdn>30?'умеренная':'комфортная'),lt.pdn!=null&&lt.pdn>50?'bad':'good');
  }
  $('#sumTiles').innerHTML=tiles;
  const bc=byCat(viewMonth),overs=expenseCats().filter(c=>(bc.get(c.id)||0)>c.limit);
  let s;
  if(isCur){
    const n=dim-dayNow;
    s='До конца месяца <b>'+n+' '+plural(n,['день','дня','дней'])+'</b>. '+(overs.length?'Превышены лимиты: <b>'+overs.map(c=>esc(c.name)).join(', ')+'</b>. ':'Все лимиты под контролем. ')+'При текущем темпе траты составят ≈ <b>'+fmtM0(forecast)+'</b>.';
    const sc=salaryFor(viewMonth),vp=parseKey(viewMonth);
    if(sc.date.getFullYear()===vp.y&&sc.date.getMonth()+1===vp.m)s+=' Зарплата '+sc.period+' '+(sc.date>=TODAY?'придёт':'выплачена')+' <b>'+DAY_F.format(sc.date)+'</b> — в '+PREP[vp.m%12]+' только аванс.';
    if(lt.pdn!=null&&lt.pdn>50)s+=' <b>Долговая нагрузка '+Math.round(lt.pdn)+'%</b> — выше комфортного уровня.';
  }else if(isPast)s='Месяц закрыт с результатом <b>'+fmtSign(bal)+'</b> — норма сбережений <b>'+Math.round(rate)+'%</b>.';
  else s='Месяц ещё не начался. Запланированные лимиты — <b>'+fmtM0(lim)+'</b>. Добавьте операции, чтобы вести план.';
  $('#insightStrip').innerHTML=icon('spark')+'<span>'+s+'</span>';
}
function tile(ic,color,label,val,sub,cls){return '<div class="tile" style="--tc:'+color+'"><div class="tile-l">'+icon(ic)+'<span>'+label+'</span></div><div class="tile-v">'+val+'</div><div class="tile-s '+cls+'">'+sub+'</div></div>'}
function renderGauge(rate,anim){
  const v=clamp(rate,0,100),col=rate>=20?'var(--mint)':rate>=0?'var(--amber)':'var(--coral)',shown=Math.round(clamp(rate,-99,999));
  const a=anim&&!reduceMotion&&!LITE;
  $('#gaugeWrap').innerHTML='<svg width="68" height="68" viewBox="0 0 72 72"><circle cx="36" cy="36" r="29" fill="none" stroke="rgba(234,246,238,.07)" stroke-width="7"/><circle class="gauge-arc" cx="36" cy="36" r="29" fill="none" stroke="'+col+'" stroke-width="7" stroke-linecap="round" pathLength="100" transform="rotate(-90 36 36)" stroke-dasharray="'+(a?0:v)+' 100" data-final="'+v+'"/><text x="36" y="40" text-anchor="middle" style="font:600 14px Unbounded" fill="'+col+'">'+shown+'%</text></svg>';
  if(a){const c=$('#gaugeWrap .gauge-arc');requestAnimationFrame(()=>requestAnimationFrame(()=>c.setAttribute('stroke-dasharray',c.dataset.final+' 100')))}
}
function renderDonut(anim){
  const wrap=$('#donutWrap'),legend=$('#donutLegend');
  const data=[...byCat(viewMonth).entries()].map(([id,v])=>({cat:catMap.get(id),v})).filter(d=>d.cat&&d.v>0).sort((a,b)=>b.v-a.v);
  const total=data.reduce((s,d)=>s+d.v,0),a=anim&&!reduceMotion&&!LITE;
  let segs='',start=0;
  data.forEach((d,i)=>{
    const pct=d.v/total*100,seg=Math.max(pct-1.4,.5);
    segs+='<circle class="seg" data-id="'+d.cat.id+'" cx="120" cy="120" r="88" fill="none" stroke="'+d.cat.color+'" stroke-width="26" pathLength="100" transform="rotate(-90 120 120)" stroke-dasharray="'+(a?'0 100':seg+' '+(100-seg))+'" data-final="'+seg+' '+(100-seg)+'" stroke-dashoffset="'+(-(start+.7))+'" style="transition:stroke-dasharray .85s var(--ease) '+(a?i*60:0)+'ms,stroke-width .2s,opacity .25s"><title>'+esc(d.cat.name)+' · '+fmtM(d.v)+'</title></circle>';
    start+=pct;
  });
  wrap.innerHTML='<svg viewBox="0 0 240 240"><circle cx="120" cy="120" r="88" fill="none" stroke="rgba(234,246,238,.05)" stroke-width="26"/>'+segs+'<text class="dc-v" x="120" y="114" text-anchor="middle">'+fmtM0(total)+'</text><text class="dc-l" x="120" y="136" text-anchor="middle">'+(total>0?'расходы · '+monthShort(viewMonth):'нет расходов')+'</text><text class="dc-s" x="120" y="154" text-anchor="middle">'+(total>0?'нажмите на сегмент':'добавьте операцию')+'</text></svg>';
  legend.innerHTML=data.length?data.map(d=>'<div class="lg-row" data-action="cat-filter" data-id="'+d.cat.id+'" style="--c:'+d.cat.color+'" role="button" tabindex="0"><span class="lg-dot" style="background:'+d.cat.color+'"></span><span class="lg-name">'+esc(d.cat.name)+'</span><span class="lg-val">'+fmtM0(d.v)+'</span><span class="lg-pct">'+(d.v/total*100).toFixed(1).replace('.',',')+'%</span></div>').join(''):'<div style="color:var(--faint);font-size:13px;padding:8px">В этом месяце расходов ещё не было.</div>';
  const vEl=wrap.querySelector('.dc-v'),lEl=wrap.querySelector('.dc-l'),sEl=wrap.querySelector('.dc-s');
  const setCenter=d=>{
    if(!d){vEl.textContent=fmtM0(total);lEl.textContent=total>0?'расходы · '+monthShort(viewMonth):'нет расходов';lEl.style.fill='';sEl.textContent=total>0?'нажмите на сегмент':'добавьте операцию';wrap.classList.remove('hovering');$$('.seg',wrap).forEach(s=>s.classList.remove('hot'));$$('.lg-row',legend).forEach(r=>r.classList.remove('hot'));return}
    wrap.classList.add('hovering');
    $$('.seg',wrap).forEach(s=>s.classList.toggle('hot',s.dataset.id===d.cat.id));
    $$('.lg-row',legend).forEach(r=>r.classList.toggle('hot',r.dataset.id===d.cat.id));
    vEl.textContent=fmtM(d.v);lEl.textContent=d.cat.name;lEl.style.fill=d.cat.color;sEl.textContent=(d.v/total*100).toFixed(1).replace('.',',')+'% расходов';
  };
  data.forEach(d=>{
    const seg=wrap.querySelector('.seg[data-id="'+d.cat.id+'"]'),row=legend.querySelector('.lg-row[data-id="'+d.cat.id+'"]');
    [seg,row].forEach(el=>{if(!el)return;el.addEventListener('pointerenter',()=>setCenter(d));el.addEventListener('pointerleave',()=>setCenter(null))});
    if(seg)seg.addEventListener('click',()=>applyCatFilter(d.cat.id));
  });
  if(a)requestAnimationFrame(()=>requestAnimationFrame(()=>$$('.seg',wrap).forEach(s=>s.setAttribute('stroke-dasharray',s.dataset.final))));
}
function applyCatFilter(id){
  ui.cat=id;if(ui.type==='income')ui.type='all';sel.clear();
  renderToolbar();renderChips();renderTx();updateBulk();SFX.click();
  document.getElementById('transactions').scrollIntoView({behavior:reduceMotion?'auto':'smooth'});
}
function niceStep(x){const p=Math.pow(10,Math.floor(Math.log10(Math.max(x,1))));const f=x/p;return (f<=1?1:f<=2?2:f<=2.5?2.5:f<=5?5:10)*p}
function smoothPath(pts){
  if(pts.length<3)return 'M'+pts.map(p=>r1(p[0])+','+r1(p[1])).join(' L');
  let d='M'+r1(pts[0][0])+','+r1(pts[0][1]);
  for(let i=0;i<pts.length-1;i++){const p0=pts[Math.max(0,i-1)],p1=pts[i],p2=pts[i+1],p3=pts[Math.min(pts.length-1,i+2)];
    d+='C'+r1(p1[0]+(p2[0]-p0[0])/6)+','+r1(p1[1]+(p2[1]-p0[1])/6)+','+r1(p2[0]-(p3[0]-p1[0])/6)+','+r1(p2[1]-(p3[1]-p1[1])/6)+','+r1(p2[0])+','+r1(p2[1])}
  return d;
}
function renderArea(anim){
  const box=$('#areaChart'),tip=$('#areaTip');
  const w=Math.max(box.clientWidth||620,260),narrow=w<430,h=narrow?178:(w<560?200:236);
  const M={l:narrow?36:52,r:narrow?10:14,t:14,b:24},pw=w-M.l-M.r,ph=h-M.t-M.b;
  const dim=daysIn(viewMonth),isCur=viewMonth===CUR_KEY,isPast=viewMonth<CUR_KEY,maxDay=isCur?TODAY.getDate():(isPast?dim:0),lim=totalLimit();
  const perDay=new Array(dim+1).fill(0);
  for(const t of monthTx(viewMonth))if(t.type==='expense')perDay[+t.date.slice(8,10)]+=t.amount;
  const cum=[0];for(let d=1;d<=dim;d++)cum[d]=cum[d-1]+perDay[d];
  const yMax=Math.max(cum[maxDay]||0,lim,1)*1.08,step=niceStep(yMax/(narrow?3:4)),X=d=>M.l+pw*(d-1)/(dim-1),Y=v=>M.t+ph*(1-v/yMax);
  const fs=narrow?9:10;
  let grid='';
  for(let v=step;v<=yMax;v+=step)grid+='<line x1="'+M.l+'" y1="'+r1(Y(v))+'" x2="'+(w-M.r)+'" y2="'+r1(Y(v))+'" stroke="rgba(234,246,238,.06)" stroke-dasharray="3 5"/><text x="'+(M.l-6)+'" y="'+r1(Y(v)+3.5)+'" text-anchor="end" font-size="'+fs+'" fill="var(--faint)">'+fmtC(v)+'</text>';
  let xl='';(narrow?[1,15,dim]:[1,8,15,22,dim]).forEach(d=>{xl+='<text x="'+r1(X(d))+'" y="'+(h-7)+'" text-anchor="middle" font-size="'+fs+'" fill="var(--faint)">'+d+'</text>'});
  let fact='',fill='',dot='',cross='';
  const a=anim&&!reduceMotion&&!LITE;
  if(maxDay>0){
    const pts=[];for(let d=1;d<=maxDay;d++)pts.push([X(d),Y(cum[d])]);
    const line=smoothPath(pts);
    fact='<path class="a-line" d="'+line+'" fill="none" stroke="var(--lime)" stroke-width="2.5" stroke-linecap="round"/>';
    fill='<path class="a-fill" d="'+line+' L'+r1(X(maxDay))+','+r1(Y(0))+' L'+r1(X(1))+','+r1(Y(0))+' Z" fill="url(#grad-area)" opacity="'+(a?0:1)+'" style="transition:opacity 1s .3s"/>';
    if(isCur){const cx=r1(X(maxDay)),cy=r1(Y(cum[maxDay])),over=cum[maxDay]>lim*maxDay/dim;
      dot='<circle class="pulse-dot" cx="'+cx+'" cy="'+cy+'" r="10" fill="'+(over?'var(--coral)':'var(--lime)')+'" opacity=".5"/><circle cx="'+cx+'" cy="'+cy+'" r="4.5" fill="'+(over?'var(--coral)':'var(--lime)')+'" stroke="#0A1210" stroke-width="2"/>'}
    cross='<g class="a-cross" opacity="0"><line x1="0" y1="'+M.t+'" x2="0" y2="'+(h-M.b)+'" stroke="rgba(200,245,66,.4)" stroke-dasharray="3 4"/><circle r="4" fill="var(--lime)" stroke="#0A1210" stroke-width="2"/></g>';
  }
  box.innerHTML='<svg width="'+w+'" height="'+h+'" viewBox="0 0 '+w+' '+h+'" style="display:block;width:100%;height:'+h+'px"><defs><linearGradient id="grad-area" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#C8F542" stop-opacity=".3"/><stop offset="1" stop-color="#C8F542" stop-opacity="0"/></linearGradient></defs>'+grid+xl+'<line x1="'+r1(X(1))+'" y1="'+r1(Y(lim/dim))+'" x2="'+r1(X(dim))+'" y2="'+r1(Y(lim))+'" stroke="var(--amber)" stroke-width="1.6" stroke-dasharray="6 6" opacity=".7"/>'+fill+fact+dot+cross+(maxDay>0?'<rect class="a-overlay" x="'+M.l+'" y="'+M.t+'" width="'+pw+'" height="'+ph+'" fill="transparent"/>':'')+'</svg>'+(maxDay===0?'<div class="chart-empty">Месяц ещё не начался — показан только план</div>':'');
  const svg=box.querySelector('svg');
  if(a&&maxDay>0){const p=svg.querySelector('.a-line'),L=p.getTotalLength();p.style.strokeDasharray=L;p.style.strokeDashoffset=L;p.getBoundingClientRect();p.style.transition='stroke-dashoffset 1.1s var(--ease)';requestAnimationFrame(()=>{p.style.strokeDashoffset='0';svg.querySelector('.a-fill').setAttribute('opacity','1')})}
  if(maxDay>0){
    const ov=svg.querySelector('.a-overlay'),cr=svg.querySelector('.a-cross'),ln=cr.querySelector('line'),cd=cr.querySelector('circle');
    const move=e=>{
      const rect=svg.getBoundingClientRect(),px=(e.clientX-rect.left)*(w/rect.width);
      const d=clamp(Math.round((px-M.l)/pw*(dim-1))+1,1,maxDay),x=X(d),y=Y(cum[d]);
      cr.setAttribute('opacity','1');ln.setAttribute('x1',r1(x));ln.setAttribute('x2',r1(x));cd.setAttribute('cx',r1(x));cd.setAttribute('cy',r1(y));
      const plan=lim*d/dim,delta=cum[d]-plan;
      tip.innerHTML='<b>'+d+' '+MONTH_F.format(dateOf(viewMonth,d))+'</b><div class="row"><span>Факт</span><b>'+fmtM0(cum[d])+'</b></div><div class="row"><span>План</span><b>'+fmtM0(plan)+'</b></div><div class="row"><span class="'+(delta>0?'bad':'good')+'">'+(delta>0?'выше плана':'ниже плана')+'</span><b class="'+(delta>0?'bad':'good')+'">'+fmtM0(Math.abs(delta))+'</b></div>';
      tip.classList.add('show');tip.style.left=clamp(x*(rect.width/w)+12,4,Math.max(4,rect.width-tip.offsetWidth-4))+'px';
    };
    ov.addEventListener('pointermove',move);
    ov.addEventListener('pointerdown',move);
    ov.addEventListener('pointerleave',()=>{cr.setAttribute('opacity','0');tip.classList.remove('show')});
  }
}
function renderBudgets(anim){
  const grid=$('#budgetGrid'),bc=byCat(viewMonth),cats=expenseCats(),spentAll=cats.reduce((s,c)=>s+(bc.get(c.id)||0),0);
  $('#budgetMeta').innerHTML='Лимит <b>'+fmtM0(totalLimit())+'</b> · потрачено <b>'+fmtM0(spentAll)+'</b>';
  const a=anim&&!reduceMotion&&!LITE;
  grid.innerHTML=cats.map((c,i)=>{
    const spent=bc.get(c.id)||0,pct=c.limit>0?spent/c.limit*100:0,over=spent>c.limit,warn=!over&&pct>=85,left=c.limit-spent;
    return '<div class="b-card'+(over?' over':'')+'" draggable="true" data-id="'+c.id+'" style="--c:'+c.color+'"><div class="b-top"><span class="b-ic">'+icon(c.icon)+'</span><span class="b-name">'+esc(c.name)+'</span><span class="b-grip">'+icon('grip','ic ic-sm')+'</span><button class="icon-btn b-edit" type="button" data-action="edit-cat" data-id="'+c.id+'" aria-label="Настроить категорию">'+icon('pencil','ic ic-sm')+'</button></div><div class="b-nums"><span class="b-spent">'+fmtM0(spent)+'</span><span class="b-sep">/</span><button class="b-limit-val" type="button" data-action="inline-limit" data-id="'+c.id+'" title="Изменить лимит">'+fmtM0(c.limit)+'</button><span class="b-pct '+(over?'bad':warn?'warn':'')+'">'+Math.round(pct)+'%</span></div><div class="b-bar"><i data-w="'+clamp(pct,0,100)+'" style="width:'+(a?0:clamp(pct,0,100))+'%"></i></div><div class="b-foot"><span class="b-left '+(over?'bad':warn?'warn':'')+'">'+(over?'Превышение '+fmtM0(-left):'Осталось '+fmtM0(left))+'</span><span class="b-move"><button class="icon-btn" type="button" data-action="move-cat" data-id="'+c.id+'" data-dir="-1" '+(i===0?'disabled':'')+' aria-label="Раньше">'+icon('chev-l','ic ic-sm')+'</button><button class="icon-btn" type="button" data-action="move-cat" data-id="'+c.id+'" data-dir="1" '+(i===cats.length-1?'disabled':'')+' aria-label="Позже">'+icon('chev-r','ic ic-sm')+'</button></span></div></div>';
  }).join('')+'<button class="b-add" type="button" data-action="add-cat">'+icon('plus','ic ic-lg')+'Новая категория<small>лимит · цвет · иконка</small></button>';
  if(a)requestAnimationFrame(()=>requestAnimationFrame(()=>$$('.b-bar i',grid).forEach(b=>b.style.width=b.dataset.w+'%')));
}
function flipGrid(gridSel,cardSel,mut,renderFn){
  const grid=$(gridSel),before=new Map($$(cardSel,grid).map(c=>[c.dataset.id,c.getBoundingClientRect()]));
  mut();renderFn(false);
  if(LITE||reduceMotion)return;
  $$(cardSel,grid).forEach(c=>{const b=before.get(c.dataset.id);if(!b)return;const a=c.getBoundingClientRect(),dx=b.left-a.left,dy=b.top-a.top;
    if(dx||dy){c.style.transition='none';c.style.transform='translate('+dx+'px,'+dy+'px)';requestAnimationFrame(()=>{c.style.transition='transform .35s var(--ease)';c.style.transform='';setTimeout(()=>{c.style.transition='';c.style.transform=''},400)})}});
}
function renderLoans(anim){
  const lt=loanTotals();
  $('#loanMeta').innerHTML=lt.count?'<b>'+lt.count+'</b> '+plural(lt.count,['активный кредит','активных кредита','активных кредитов'])+' · <b>'+fmtM0(lt.burden)+'/мес</b>':'кредитов нет — это отлично';
  const col=lt.pdn==null?'var(--sage)':lt.pdn>50?'var(--coral)':lt.pdn>30?'var(--amber)':'var(--mint)';
  $('#loanStats').innerHTML=
    tile('bank','var(--coral)','Остаток долга',fmtM0(lt.debt),'по '+lt.count+' '+plural(lt.count,['кредиту','кредитам','кредитам']),'')+
    tile('calendar','var(--amber)','Платежи в месяц',fmtM0(lt.burden),'сумма плановых платежей','')+
    tile('percent','var(--magenta)','Проценты впереди',fmtM0(lt.fut),'если платить по графику','')+
    tile('target',col,'Нагрузка (ПДН)',lt.pdn==null?'—':Math.round(lt.pdn)+'%',lt.pdn==null?'нужны данные о доходах':lt.pdn>50?'выше 50% — рискованно':lt.pdn>30?'умеренная':'комфортно · до 30%',lt.pdn!=null&&lt.pdn>50?'bad':'good');
  const grid=$('#loanGrid'),a=anim&&!reduceMotion&&!LITE;
  if(!state.loans.length){grid.innerHTML='<div class="empty" style="grid-column:1/-1">'+icon('bank','ic ic-lg')+'<h3 style="margin-top:12px">Кредитов пока нет</h3><p>Добавьте кредит — посчитаем платёж, переплату и выгоду досрочных платежей.</p><button class="btn btn-primary" type="button" data-action="new-loan">'+icon('plus','ic ic-sm')+'Добавить кредит</button></div>';return}
  grid.innerHTML=state.loans.map(l=>{
    const closed=l.balance<=0.005,paidPct=clamp((l.principal-l.balance)/l.principal*100,0,100),A=loanMonthly(l),rem=loanRemaining(l),next=loanNextDate(l);
    const days=next?Math.round((next-TODAY)/86400000):null,soon=days!=null&&days<=7;
    const remTxt=!isFinite(rem)?'платёж не покрывает проценты':fmtMonths(rem);
    return '<div class="loan-card'+(closed?' closed':'')+'" draggable="true" data-action="open-loan" data-id="'+l.id+'" style="--c:'+(l.color||'#FF5C7A')+'" tabindex="0" role="button" aria-label="'+esc(l.name)+', остаток '+fmtM0(l.balance)+'"><div class="lc-top"><span class="lc-ic">'+icon('bank')+'</span><div class="lc-name"><b>'+esc(l.name)+'</b><span>'+esc(l.bank||'без банка')+' · '+l.rate.toFixed(1).replace('.',',')+'%</span></div><span class="lc-badge'+(closed?' done':'')+'">'+(closed?'Закрыт':'Активен')+'</span><span class="lc-grip">'+icon('grip','ic ic-sm')+'</span><button class="icon-btn b-edit" type="button" data-action="edit-loan" data-id="'+l.id+'" aria-label="Редактировать">'+icon('pencil','ic ic-sm')+'</button></div><div class="lc-bal">'+fmtM0(l.balance)+'</div><div class="lc-of">остаток из '+fmtM0(l.principal)+' · '+remTxt+'</div><div class="lc-bar"><i data-w="'+paidPct+'" style="width:'+(a?0:paidPct)+'%"></i></div><div class="lc-paid">выплачено '+Math.round(paidPct)+'% тела долга</div><div class="lc-chips"><span class="lc-chip">'+icon('percent')+' '+l.rate.toFixed(1).replace('.',',')+'%</span><span class="lc-chip">'+icon('banknote')+' '+fmtM0(A)+'/мес</span>'+(next?'<span class="lc-chip'+(soon?' soon':'')+'">'+icon('calendar')+' '+DAY_F.format(next)+(soon?' · через '+days+' '+plural(days,['день','дня','дней']):'')+'</span>':'')+'</div><div class="lc-actions"><button class="btn" type="button" data-action="pay-loan" data-id="'+l.id+'" '+(closed?'disabled':'')+'>'+icon('check','ic ic-sm')+'Платёж</button><button class="btn btn-primary" type="button" data-action="early-loan" data-id="'+l.id+'" '+(closed?'disabled':'')+'>'+icon('bolt','ic ic-sm')+'Досрочно</button></div></div>';
  }).join('')+'<button class="loan-add" type="button" data-action="new-loan">'+icon('plus','ic ic-lg')+'Новый кредит<small>сумма · ставка · срок · остаток</small></button>';
  if(a)requestAnimationFrame(()=>requestAnimationFrame(()=>$$('.lc-bar i',grid).forEach(b=>b.style.width=b.dataset.w+'%')));
}
function renderToolbar(){
  const cs=$('#fCat');
  if(ui.cat!=='all'&&!catMap.has(ui.cat))ui.cat='all';
  const opt=c=>'<option value="'+c.id+'">'+esc(c.name)+'</option>';
  cs.innerHTML='<option value="all">Все категории</option><optgroup label="Расходы">'+expenseCats().map(opt).join('')+'</optgroup><optgroup label="Доходы">'+state.categories.filter(c=>c.kind==='income').map(opt).join('')+'</optgroup>';
  cs.value=ui.cat;$('#fSort').value=ui.sort;$('#fSearch').value=ui.query;
  $$('#segType button').forEach(b=>b.classList.toggle('active',b.dataset.type===ui.type));
  const n=monthTx(viewMonth).length;
  $('#txMeta').innerHTML='<b>'+n+'</b> '+plural(n,['операция','операции','операций'])+' · '+monthLabel(viewMonth);
}
function renderChips(){
  const active=matchView();
  $('#chipsRow').innerHTML=allViews().map(v=>{const custom=!BUILTIN.some(b=>b.id===v.id);
    return '<button class="v-chip'+(active===v.id?' active':'')+'" type="button" data-action="apply-view" data-id="'+v.id+'">'+esc(v.name)+(custom?'<span class="vx" data-action="del-view" data-id="'+v.id+'" title="Удалить вид">'+icon('x','ic ic-sm')+'</span>':'')+'</button>'}).join('');
}
function txRow(t){
  const c=catMap.get(t.categoryId)||{name:'—',color:'#9DB8AC',icon:'dots'},sign=t.type==='expense'?'−':'+';
  return '<div class="tx'+(sel.has(t.id)?' selected':'')+(lastAdded===t.id?' flash':'')+'" data-action="open-tx" data-id="'+t.id+'" tabindex="0" role="button"><label class="check"><input type="checkbox" class="tx-check" data-id="'+t.id+'" '+(sel.has(t.id)?'checked':'')+' aria-label="Выбрать"><span class="box">'+icon('check')+'</span></label><span class="tx-ic" style="--c:'+c.color+'">'+icon(c.icon)+'</span><div class="tx-main"><div class="tx-title">'+highlight(t.title,ui.query)+'</div><div class="tx-sub"><span class="cat-chip" style="--c:'+c.color+'">'+esc(c.name)+'</span>'+(t.note?'<span class="tx-note">'+esc(t.note)+'</span>':'')+'</div></div><div class="tx-amt '+t.type+'">'+sign+fmtM(t.amount)+'</div><div class="tx-acts"><button class="icon-btn" type="button" data-action="edit-tx" data-id="'+t.id+'" aria-label="Редактировать">'+icon('pencil','ic ic-sm')+'</button><button class="icon-btn" type="button" data-action="del-tx" data-id="'+t.id+'" aria-label="Удалить">'+icon('trash','ic ic-sm')+'</button></div></div>';
}
const EMPTY_SVG='<svg width="104" height="86" viewBox="0 0 110 90" fill="none" stroke="var(--lime)" stroke-width="2" stroke-linecap="round"><ellipse cx="42" cy="30" rx="26" ry="11" opacity=".9"/><path d="M16 30v22c0 6 11.6 11 26 11s26-5 26-11V30" opacity=".7"/><path d="M16 41v22c0 6 11.6 11 26 11s26-5 26-11V41" opacity=".45"/><circle cx="86" cy="58" r="17" stroke="var(--amber)"/><text x="86" y="65" text-anchor="middle" font-size="19" font-family="Unbounded" fill="var(--amber)" stroke="none">₽</text></svg>';
function renderTx(){
  const el=$('#txList'),list=filteredTx(),all=monthTx(viewMonth).length;
  $('#txShown').textContent='Показано '+list.length+' из '+all;
  if(all===0){el.innerHTML='<div class="empty">'+EMPTY_SVG+'<h3>В этом месяце пока пусто</h3><p>Добавьте первую операцию — доход или расход.</p><button class="btn btn-primary" type="button" data-action="new-tx">'+icon('plus','ic ic-sm')+'Добавить операцию</button></div>';lastAdded=null;updateBulk();return}
  if(!list.length){el.innerHTML='<div class="empty">'+icon('search','ic ic-lg')+'<h3 style="margin-top:12px">Ничего не нашлось</h3><p>Попробуйте изменить запрос или сбросить фильтры.</p><button class="btn" type="button" data-action="reset-filters">'+icon('undo','ic ic-sm')+'Сбросить фильтры</button></div>';lastAdded=null;updateBulk();return}
  let html='';
  if(ui.sort.startsWith('date')){
    const g=new Map();for(const t of list){if(!g.has(t.date))g.set(t.date,[]);g.get(t.date).push(t)}
    for(const[d,rows]of g){const net=sums(rows).bal;html+='<div class="tx-day"><span>'+dayLabel(d)+'</span><span class="tx-day-sum '+(net>0?'pos':net<0?'neg':'')+'">'+fmtSign(net)+'</span></div>'+rows.map(txRow).join('')}
  }else html=list.map(txRow).join('');
  el.innerHTML=html;lastAdded=null;updateBulk();
}
function updateBulk(){
  const n=sel.size;$('#bulkBar').classList.toggle('show',n>0);$('#bulkCount').textContent='Выбрано: '+n;
  const ids=filteredTx().map(t=>t.id),ca=$('#checkAll'),sv=ids.filter(id=>sel.has(id)).length;
  ca.checked=ids.length>0&&sv===ids.length;ca.indeterminate=sv>0&&sv<ids.length;
}
function renderAnalytics(anim){
  renderBars(anim);
  const list=monthTx(viewMonth),{inc,exp,bal}=sums(list);
  const top=list.filter(t=>t.type==='expense').sort((a,b)=>b.amount-a.amount).slice(0,5);
  $('#topList').innerHTML=top.length?top.map((t,i)=>{const c=catMap.get(t.categoryId)||{name:'—',color:'#9DB8AC'};
    return '<div class="top-row" data-action="open-tx" data-id="'+t.id+'" role="button" tabindex="0"><span class="top-rank">0'+(i+1)+'</span><div class="top-main"><div class="top-title">'+esc(t.title)+'</div><div class="top-cat" style="--c:'+c.color+'"><i></i>'+esc(c.name)+' · '+DAY_F.format(new Date(t.date+'T00:00:00'))+'</div></div><span class="top-amt">−'+fmtM(t.amount)+'</span></div>'}).join(''):'<div style="color:var(--faint);font-size:13px;padding:6px 4px">Пока нет расходов в этом месяце.</div>';
  const rate=inc>0?Math.round(bal/inc*100):0,prevKey=addMonths(viewMonth,-1),prevExp=sums(monthTx(prevKey)).exp;
  const delta=prevExp>0?(exp-prevExp)/prevExp*100:null,bc=byCat(viewMonth),overs=expenseCats().filter(c=>(bc.get(c.id)||0)>c.limit),lt=loanTotals();
  const row=(ic,color,t,v,s)=>'<div class="ins-row" style="--c:'+color+'"><span class="ins-ic">'+icon(ic)+'</span><div class="ins-b"><div class="ins-t">'+t+'</div><div class="ins-v">'+v+'</div><div class="ins-s">'+s+'</div></div></div>';
  let rows=row('spark',bal>=0?'var(--mint)':'var(--coral)','Норма сбережений',rate+'%',bal>=0?'Отложено '+fmtM0(bal)+' из '+fmtM0(inc):'Перерасход '+fmtM0(-bal)+' при доходе '+fmtM0(inc))+
    row('trend',delta===null?'var(--sage)':delta>0?'var(--coral)':'var(--mint)','Динамика трат',delta===null?'—':(delta>0?'+':'−')+Math.abs(delta).toFixed(1).replace('.',',')+'%',delta===null?'нет данных за прошлый месяц':fmtM0(exp)+' против '+fmtM0(prevExp)+' в '+monthShort(prevKey))+
    row(overs.length?'alert':'check',overs.length?'var(--amber)':'var(--lime)','Контроль лимитов',overs.length?overs.length+' '+plural(overs.length,['превышение','превышения','превышений']):'Всё в порядке',overs.length?overs.map(c=>esc(c.name)).join(', '):'ни одна категория не превышена');
  if(lt.count>0){const c=lt.pdn==null?'var(--sage)':lt.pdn>50?'var(--coral)':lt.pdn>30?'var(--amber)':'var(--mint)';
    rows+=row('bank',c,'Долговая нагрузка',lt.pdn==null?'—':Math.round(lt.pdn)+'%',fmtM0(lt.burden)+'/мес · остаток долга '+fmtM0(lt.debt))}
  $('#insightRows').innerHTML=rows;
  $('#anaMeta').textContent=monthShort(addMonths(viewMonth,-5))+' — '+monthShort(viewMonth);
}
function renderBars(anim){
  const box=$('#barsChart'),tip=$('#barsTip');
  const w=Math.max(box.clientWidth||620,260),narrow=w<430,h=narrow?216:252;
  const M={l:narrow?36:46,r:narrow?8:10,t:narrow?16:26,b:28},pw=w-M.l-M.r,ph=h-M.t-M.b;
  const keys=[];for(let i=5;i>=0;i--)keys.push(addMonths(viewMonth,-i));
  const data=keys.map(k=>({k,...sums(monthTx(k))}));
  const maxV=Math.max(...data.map(d=>Math.max(d.inc,d.exp)),1),step=niceStep(maxV/3),yMax=Math.ceil(maxV/step)*step;
  const Y=v=>M.t+ph*(1-v/yMax),gw=pw/6,bw=Math.min(narrow?16:24,gw*(narrow?.3:.26));
  const fs=narrow?9:10,a=anim&&!reduceMotion&&!LITE;
  let grid='';
  for(let v=step;v<=yMax;v+=step)grid+='<line x1="'+M.l+'" y1="'+r1(Y(v))+'" x2="'+(w-M.r)+'" y2="'+r1(Y(v))+'" stroke="rgba(234,246,238,.06)" stroke-dasharray="3 5"/><text x="'+(M.l-6)+'" y="'+r1(Y(v)+3.5)+'" text-anchor="end" font-size="'+fs+'" fill="var(--faint)">'+fmtC(v)+'</text>';
  let groups='';
  data.forEach((d,i)=>{
    const cx=M.l+i*gw+gw/2,x1=cx-bw-1.5,x2=cx+1.5,hi=Math.max(ph*d.inc/yMax,d.inc>0?2:0),he=Math.max(ph*d.exp/yMax,d.exp>0?2:0);
    const cur=d.k===viewMonth,{y,m}=parseKey(d.k);
    const lbl=monthShort(d.k)+(!narrow&&(i===0||m===1)?' ’'+String(y).slice(2):'');
    const delay=a?(i*60)+'ms':'0ms';
    const labels=narrow?'':'<text x="'+r1(x1+bw/2)+'" y="'+r1(Y(d.inc)-6)+'" text-anchor="middle" font-size="9.5" fill="var(--mint)" opacity=".85">'+fmtC(d.inc)+'</text><text x="'+r1(x2+bw/2)+'" y="'+r1(Y(d.exp)-6)+'" text-anchor="middle" font-size="9.5" fill="var(--coral-t)" opacity=".85">'+fmtC(d.exp)+'</text>';
    groups+='<g class="bar-g" data-month="'+d.k+'"><rect class="bg-h" x="'+r1(M.l+i*gw+1)+'" y="'+M.t+'" width="'+r1(gw-2)+'" height="'+ph+'" rx="9"/><rect class="bar" x="'+r1(x1)+'" y="'+r1(Y(d.inc))+'" width="'+r1(bw)+'" height="'+r1(hi)+'" rx="4" fill="url(#grad-inc)" style="transition-delay:'+delay+';'+(a?'transform:scaleY(0)':'')+'"/><rect class="bar" x="'+r1(x2)+'" y="'+r1(Y(d.exp))+'" width="'+r1(bw)+'" height="'+r1(he)+'" rx="4" fill="url(#grad-exp)" style="transition-delay:'+delay+';'+(a?'transform:scaleY(0)':'')+'"/>'+labels+'<text x="'+r1(cx)+'" y="'+(h-8)+'" text-anchor="middle" font-size="'+(narrow?9.5:11)+'" font-weight="'+(cur?'700':'500')+'" fill="'+(cur?'var(--lime)':'var(--muted)')+'">'+lbl+'</text>'+(cur?'<rect x="'+r1(cx-14)+'" y="'+(h-4)+'" width="28" height="2.5" rx="1.5" fill="var(--lime)"/>':'')+'</g>';
  });
  box.innerHTML='<svg width="'+w+'" height="'+h+'" viewBox="0 0 '+w+' '+h+'" style="display:block;width:100%;height:'+h+'px"><defs><linearGradient id="grad-inc" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#2EE6A8"/><stop offset="1" stop-color="#1a8f68"/></linearGradient><linearGradient id="grad-exp" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#FF5C7A"/><stop offset="1" stop-color="#b03050"/></linearGradient></defs>'+grid+groups+'</svg>';
  if(a)requestAnimationFrame(()=>requestAnimationFrame(()=>$$('rect.bar',box).forEach(r=>r.style.transform='')));
  $$('.bar-g',box).forEach(g=>{
    const d=data.find(x=>x.k===g.dataset.month);
    const show=()=>{tip.innerHTML='<b>'+monthLabel(d.k)+'</b><div class="row"><span>Доходы</span><b style="color:var(--mint)">'+fmtM0(d.inc)+'</b></div><div class="row"><span>Расходы</span><b style="color:var(--coral-t)">'+fmtM0(d.exp)+'</b></div><div class="row"><span>Итог</span><b class="'+(d.bal>=0?'good':'bad')+'">'+fmtSign(d.bal)+'</b></div>';tip.classList.add('show');
      const rect=box.getBoundingClientRect(),gr=g.getBoundingClientRect();tip.style.left=clamp(gr.left-rect.left+gr.width/2-tip.offsetWidth/2,4,Math.max(4,rect.width-tip.offsetWidth-4))+'px'};
    g.addEventListener('pointerenter',show);
    g.addEventListener('pointerleave',()=>tip.classList.remove('show'));
    g.addEventListener('click',()=>{setMonth(g.dataset.month);SFX.click();document.getElementById('overview').scrollIntoView({behavior:reduceMotion?'auto':'smooth'})});
  });
}

/* ═════ drawer ═════ */
const drawer=$('#drawer'),scrim=$('#scrim');
let lastFocus=null,drawerOpen=false;
const catOptions=(type,sel2)=>state.categories.filter(c=>c.kind===type).map(c=>'<option value="'+c.id+'"'+(c.id===sel2?' selected':'')+'>'+esc(c.name)+'</option>').join('');
const drHead=t=>'<div class="dr-head"><h3>'+t+'</h3><button class="icon-btn" type="button" data-action="drawer-close" aria-label="Закрыть">'+icon('x')+'</button></div>';
function buildTxForm(t){
  const isEdit=!!t,type=t?t.type:'expense';
  const defDate=t?t.date:iso(viewMonth,Math.min(TODAY.getDate(),daysIn(viewMonth)));
  const defCat=t?t.categoryId:(type==='expense'?(catMap.has('groceries')?'groceries':(expenseCats()[0]||{}).id):(state.categories.find(c=>c.kind==='income')||{}).id);
  return drHead(isEdit?'Редактировать':'Новая операция')+'<form id="txForm" data-id="'+(t?t.id:'')+'" novalidate style="display:flex;flex-direction:column;flex:1;min-height:0"><div class="dr-body"><div class="f-field"><label>Тип</label><input type="hidden" id="txType" value="'+type+'"><div class="seg-ctl seg-type"><button type="button" data-action="form-type" data-type="expense" class="'+(type==='expense'?'active':'')+'">− Расход</button><button type="button" data-action="form-type" data-type="income" class="'+(type==='income'?'active':'')+'">+ Доход</button></div></div><div class="f-field" id="fwAmount"><label>Сумма</label><div class="amount-wrap '+type+'"><input type="text" id="txAmount" inputmode="decimal" placeholder="0" autocomplete="off" value="'+(t?String(t.amount).replace('.',','):'')+'"></div><div class="f-err">Введите сумму больше нуля</div></div><div class="f-field" id="fwTitle"><label>Название</label><input type="text" id="txTitle" maxlength="80" placeholder="Например, «Пятёрочка»" autocomplete="off" value="'+(t?esc(t.title):'')+'"><div class="f-err">Введите название</div></div><div class="f-field"><label>Категория</label><select id="txCatSel">'+catOptions(type,defCat)+'</select></div><div class="f-field" id="fwDate"><label>Дата</label><input type="date" id="txDate" value="'+defDate+'"><div class="f-err">Выберите корректную дату</div></div><div class="f-field"><label>Заметка</label><textarea id="txNote" rows="3" maxlength="200" placeholder="Необязательно…">'+(t?esc(t.note||''):'')+'</textarea></div></div><div class="dr-foot"><button class="btn" type="button" data-action="drawer-close">Отмена</button><button class="btn btn-primary" type="submit">'+icon(isEdit?'check':'plus','ic ic-sm')+(isEdit?'Сохранить':'Добавить')+'</button></div></form>';
}
function buildTxView(t){
  const c=catMap.get(t.categoryId)||{name:'—',color:'#9DB8AC'},sign=t.type==='expense'?'−':'+';
  const linked=t.linkedLoanId?loanById(t.linkedLoanId):null;
  const foot=linked?'<button class="btn btn-primary" type="button" data-action="open-loan" data-id="'+linked.id+'">'+icon('bank','ic ic-sm')+'Открыть кредит</button><button class="btn btn-danger" type="button" data-action="del-tx" data-id="'+t.id+'" style="flex:0 0 auto">'+icon('trash','ic ic-sm')+'</button>'
    :'<button class="btn" type="button" data-action="dup-tx" data-id="'+t.id+'">'+icon('copy','ic ic-sm')+'Дублировать</button><button class="btn btn-primary" type="button" data-action="edit-tx" data-id="'+t.id+'">'+icon('pencil','ic ic-sm')+'Изменить</button><button class="btn btn-danger" type="button" data-action="del-tx" data-id="'+t.id+'" style="flex:0 0 auto">'+icon('trash','ic ic-sm')+'</button>';
  return drHead('Операция')+'<div class="dr-body"><span class="dr-type '+t.type+'">'+(t.type==='expense'?'Расход':'Доход')+'</span><div class="dr-amt '+t.type+'">'+sign+fmtM(t.amount)+'</div><div style="font:600 16px Unbounded;overflow-wrap:anywhere">'+esc(t.title)+'</div><dl class="dr-rows"><div class="dr-row"><dt>Категория</dt><dd><span class="cat-chip" style="--c:'+c.color+';font-size:12px;padding:4px 11px">'+esc(c.name)+'</span></dd></div><div class="dr-row"><dt>Дата</dt><dd>'+cap(FULL_F.format(new Date(t.date+'T00:00:00')))+'</dd></div>'+(linked?'<div class="dr-row"><dt>Кредит</dt><dd>'+esc(linked.name)+'</dd></div>':'')+'</dl>'+(t.note?'<div class="dr-note">'+esc(t.note)+'</div>':'<div class="dr-note" style="color:var(--faint)">Без заметки</div>')+(linked?'<div class="dr-note" style="margin-top:10px;font-size:12px">Платёж связан с кредитом: удаление вернёт сумму в остаток долга.</div>':'')+'<div class="dr-meta">Добавлено '+SHORT_F.format(new Date(t.createdAt))+'</div></div><div class="dr-foot">'+foot+'</div>';
}
function buildCatForm(c){
  const isEdit=!!c,color=c?c.color:PALETTE[0],icn=c?c.icon:'bag';
  return drHead(isEdit?'Категория':'Новая категория')+'<form id="catForm" data-id="'+(c?c.id:'')+'" novalidate style="display:flex;flex-direction:column;flex:1;min-height:0"><div class="dr-body"><div class="f-field" id="fwCatName"><label>Название</label><input type="text" id="catName" maxlength="28" placeholder="Например, «Питомец»" autocomplete="off" value="'+(c?esc(c.name):'')+'"><div class="f-err">Введите название</div></div><div class="f-field" id="fwCatLimit"><label>Лимит на месяц</label><div class="amount-wrap"><input type="text" id="catLimit" inputmode="decimal" placeholder="0" autocomplete="off" value="'+(c?String(c.limit):'')+'"></div><div class="f-err">Введите лимит больше нуля</div></div><div class="f-field"><label>Цвет</label><input type="hidden" id="catColor" value="'+color+'"><div class="swatches">'+PALETTE.map(p=>'<button type="button" class="swatch'+(p===color?' sel':'')+'" style="--c:'+p+'" data-action="pick-color" data-color="'+p+'" aria-label="Цвет"></button>').join('')+'</div></div><div class="f-field"><label>Иконка</label><input type="hidden" id="catIcon" value="'+icn+'"><div class="icon-pick">'+ICON_CHOICES.map(n=>'<button type="button" class="'+(n===icn?'sel':'')+'" data-action="pick-icon" data-icon="'+n+'" aria-label="Иконка">'+icon(n)+'</button>').join('')+'</div></div></div><div class="dr-foot">'+(isEdit?'<button class="btn btn-danger" type="button" data-action="del-cat" data-id="'+c.id+'" style="flex:0 0 auto">'+icon('trash','ic ic-sm')+'</button>':'')+'<button class="btn" type="button" data-action="drawer-close">Отмена</button><button class="btn btn-primary" type="submit">'+icon('check','ic ic-sm')+(isEdit?'Сохранить':'Создать')+'</button></div></form>';
}
function buildLoanView(l){
  drawerLoanId=l.id;
  const closed=l.balance<=0.005,A=loanMonthly(l),sm=simulate(l.balance,l.rate,A),rem=sm.months,next=loanNextDate(l);
  const paidPct=clamp((l.principal-l.balance)/l.principal*100,0,100),paidTotal=l.payments.reduce((s,p)=>s+p.amount,0),savedTotal=l.payments.reduce((s,p)=>s+(p.saved||0),0);
  const payoff=next&&isFinite(rem)&&rem>0?new Date(next.getFullYear(),next.getMonth()+rem-1,next.getDate()):null;
  let sched='';
  if(!closed&&isFinite(rem)&&next){
    sched='<div class="dr-section-t">График платежей · ближайшие 12</div><div class="sched-wrap"><table class="sched"><thead><tr><th>Дата</th><th>Платёж</th><th>Проценты</th><th>Долг</th><th>Остаток</th></tr></thead><tbody>'+
      sm.schedule.slice(0,12).map((r,i)=>{const d=nextWorkday(new Date(next.getFullYear(),next.getMonth()+i,clamp(l.paymentDay,1,dimY(next.getFullYear(),next.getMonth()+i))));
        return '<tr><td>'+DAY_F.format(d)+'</td><td>'+fmtM0(r.payment)+'</td><td class="int">'+fmtM0(r.interest)+'</td><td>'+fmtM0(r.principal)+'</td><td class="bal">'+fmtM0(r.balance)+'</td></tr>'}).join('')+'</tbody></table></div>';
  }
  const hist=l.payments.length?'<div class="dr-section-t">История платежей · '+l.payments.length+'</div><div class="pay-hist">'+[...l.payments].sort((a,b)=>b.date.localeCompare(a.date)).map(p=>'<div class="pay-row"><span class="pay-kind '+p.kind+'">'+(p.kind==='early'?'Досрочный':'Плановый')+'</span><span class="pay-date">'+DAY_F.format(new Date(p.date+'T00:00:00'))+(p.kind==='early'&&p.saved>0?'<small>экономия ≈ '+fmtM0(p.saved)+'</small>':'')+'</span><span class="pay-amt">'+fmtM0(p.amount)+'</span><button class="icon-btn" type="button" data-action="del-pay" data-loan="'+l.id+'" data-id="'+p.id+'" aria-label="Удалить платёж">'+icon('trash','ic ic-sm')+'</button></div>').join('')+'</div>':'';
  const row=(k,v)=>'<div class="dr-row"><dt>'+k+'</dt><dd>'+v+'</dd></div>';
  return drHead(esc(l.name))+'<div class="dr-body"><span class="dr-type '+(closed?'income':'expense')+'">'+(closed?'Кредит закрыт':'Активный кредит')+'</span><div class="dr-amt '+(closed?'income':'expense')+'">'+fmtM0(l.balance)+'</div><div class="dr-sub">остаток из '+fmtM0(l.principal)+' · '+esc(l.bank||'банк не указан')+'</div><div class="lc-bar" style="margin-top:12px"><i style="width:'+paidPct+'%"></i></div><div class="lc-paid">выплачено '+Math.round(paidPct)+'% тела долга</div>'+(sm.stuck?'<div class="dr-note" style="border-color:rgba(255,92,122,.4);color:var(--coral-t)">Платёж не покрывает проценты — долг не уменьшится. Увеличьте ежемесячный платёж.</div>':'')+'<dl class="dr-rows">'+row('Ставка',l.rate.toFixed(1).replace('.',',')+'% годовых')+row('Срок по договору',fmtMonths(l.termMonths)+' · с '+SHORT_F.format(new Date(l.startDate+'T00:00:00')))+row('Ежемесячный платёж',fmtM(A))+row('Следующий платёж',next?DAY_F.format(next)+' · '+WD_S.format(next):'—')+row('Осталось платежей',closed?'0':(isFinite(rem)?fmtMonths(rem):'∞'))+row('Прогноз закрытия',payoff?cap(MONTH_F.format(payoff))+' '+payoff.getFullYear():'—')+row('Проценты впереди',isFinite(sm.totalInterest)?fmtM0(sm.totalInterest):'∞')+row('Уже выплачено',fmtM0(paidTotal))+(savedTotal>0?row('Экономия от досрочных','<span style="color:var(--mint)">≈ '+fmtM0(savedTotal)+'</span>'):'')+row('Стратегия досрочных',l.earlyStrategy==='term'?'сокращать срок':'уменьшать платёж')+'</dl>'+sched+hist+'</div><div class="dr-foot"><button class="btn" type="button" data-action="pay-loan" data-id="'+l.id+'" '+(closed?'disabled':'')+'>'+icon('check','ic ic-sm')+'Платёж</button><button class="btn btn-primary" type="button" data-action="early-loan" data-id="'+l.id+'" '+(closed?'disabled':'')+'>'+icon('bolt','ic ic-sm')+'Досрочно</button><button class="btn" type="button" data-action="edit-loan" data-id="'+l.id+'" style="flex:0 0 auto">'+icon('pencil','ic ic-sm')+'</button><button class="btn btn-danger" type="button" data-action="del-loan" data-id="'+l.id+'" style="flex:0 0 auto">'+icon('trash','ic ic-sm')+'</button></div>';
}
function buildLoanForm(l){
  const isEdit=!!l,defStart=iso(viewMonth,Math.min(TODAY.getDate(),daysIn(viewMonth))),color=l?l.color:'#FF5C7A',strat=l?l.earlyStrategy:'term';
  return drHead(isEdit?'Редактировать кредит':'Новый кредит')+'<form id="loanForm" data-id="'+(l?l.id:'')+'" novalidate style="display:flex;flex-direction:column;flex:1;min-height:0"><div class="dr-body"><div class="f-field" id="fwLoanName"><label>Название</label><input type="text" id="loanName" maxlength="48" placeholder="Например, «Кредит наличными»" autocomplete="off" value="'+(l?esc(l.name):'')+'"><div class="f-err">Введите название</div></div><div class="f-field"><label>Банк</label><input type="text" id="loanBank" maxlength="32" placeholder="Необязательно" autocomplete="off" value="'+(l?esc(l.bank||''):'')+'"></div><div class="f-field" id="fwLoanPrincipal"><label>Сумма кредита</label><div class="amount-wrap"><input type="text" id="loanPrincipal" inputmode="decimal" placeholder="0" autocomplete="off" value="'+(l?String(l.principal):'')+'"></div><div class="f-err">Введите сумму больше нуля</div></div><div class="f-row2"><div class="f-field" id="fwLoanRate"><label>Ставка, % годовых</label><input type="text" id="loanRate" inputmode="decimal" placeholder="0 — рассрочка" autocomplete="off" value="'+(l?String(l.rate).replace('.',','):'')+'"><div class="f-err">От 0 до 100</div></div><div class="f-field" id="fwLoanTerm"><label>Срок, месяцев</label><input type="number" id="loanTerm" min="1" max="600" step="1" placeholder="36" value="'+(l?l.termMonths:'')+'"><div class="f-err">От 1 до 600</div></div></div><div class="f-row2"><div class="f-field" id="fwLoanStart"><label>Дата выдачи</label><input type="date" id="loanStart" value="'+(l?l.startDate:defStart)+'"><div class="f-err">Выберите дату</div></div><div class="f-field" id="fwLoanPayDay"><label>День платежа</label><input type="number" id="loanPayDay" min="1" max="31" step="1" value="'+(l?l.paymentDay:Math.min(TODAY.getDate(),28))+'"><div class="f-err">От 1 до 31</div></div></div><div class="f-field" id="fwLoanBalance"><label>Остаток сейчас</label><div class="amount-wrap"><input type="text" id="loanBalance" inputmode="decimal" placeholder="0" autocomplete="off" value="'+(l?String(r2(l.balance)):'')+'"></div><div class="f-err">Введите остаток от 0</div></div><div class="f-field"><label>Ежемесячный платёж</label><input type="text" id="loanMonthly" inputmode="decimal" placeholder="Пусто — рассчитать автоматически" autocomplete="off" value="'+(l?String(r2(loanMonthly(l))):'')+'"><div class="f-hint">Пусто = аннуитет от суммы, ставки и срока</div></div><div class="f-field"><label>Досрочные платежи</label><input type="hidden" id="loanStrategy" value="'+strat+'"><div class="seg-ctl"><button type="button" data-action="loan-strategy" data-strategy="term" class="'+(strat==='term'?'active':'')+'">Сокращать срок</button><button type="button" data-action="loan-strategy" data-strategy="payment" class="'+(strat==='payment'?'active':'')+'">Уменьшать платёж</button></div></div><div class="f-field"><label>Цвет</label><input type="hidden" id="loanColor" value="'+color+'"><div class="swatches">'+PALETTE.map(p=>'<button type="button" class="swatch'+(p===color?' sel':'')+'" style="--c:'+p+'" data-action="pick-loan-color" data-color="'+p+'" aria-label="Цвет"></button>').join('')+'</div></div></div><div class="dr-foot"><button class="btn" type="button" data-action="drawer-close">Отмена</button><button class="btn btn-primary" type="submit">'+icon('check','ic ic-sm')+(isEdit?'Сохранить':'Создать')+'</button></div></form>';
}
function buildPayForm(l,kind){
  drawerLoanId=l.id;const isEarly=kind==='early';
  return drHead(isEarly?'Досрочный платёж':'Плановый платёж')+'<form id="payForm" data-loan="'+l.id+'" novalidate style="display:flex;flex-direction:column;flex:1;min-height:0"><div class="dr-body"><div class="dr-sub" style="margin-bottom:14px">'+esc(l.name)+' · остаток <b style="color:var(--text)">'+fmtM0(l.balance)+'</b> · '+l.rate.toFixed(1).replace('.',',')+'% годовых</div><div class="f-field"><label>Тип платежа</label><input type="hidden" id="payKind" value="'+kind+'"><div class="seg-ctl seg-type"><button type="button" data-action="pay-kind" data-kind="regular" class="'+(!isEarly?'active':'')+'">Плановый</button><button type="button" data-action="pay-kind" data-kind="early" class="'+(isEarly?'active':'')+'">⚡ Досрочный</button></div></div><div class="f-field" id="fwPayAmount"><label>Сумма</label><div class="amount-wrap expense"><input type="text" id="payAmount" inputmode="decimal" placeholder="0" autocomplete="off" value="'+(isEarly?'':String(r2(loanMonthly(l))))+'"></div><div class="f-err">Введите корректную сумму</div></div><div class="f-field" id="fwPayDate"><label>Дата</label><input type="date" id="payDate" value="'+isoD(TODAY)+'"><div class="f-err">Выберите дату</div></div><div class="f-field" id="payStrategyField" style="'+(isEarly?'':'display:none')+'"><label>Стратегия</label><input type="hidden" id="payStrategy" value="'+l.earlyStrategy+'"><div class="seg-ctl"><button type="button" data-action="pay-strategy" data-strategy="term" class="'+(l.earlyStrategy==='term'?'active':'')+'">Сократить срок</button><button type="button" data-action="pay-strategy" data-strategy="payment" class="'+(l.earlyStrategy==='payment'?'active':'')+'">Уменьшить платёж</button></div></div><div class="pay-preview" id="payPreview"></div></div><div class="dr-foot"><button class="btn" type="button" data-action="drawer-close">Отмена</button><button class="btn btn-primary" type="submit">'+icon(isEarly?'bolt':'check','ic ic-sm')+(isEarly?'Внести досрочно':'Внести платёж')+'</button></div></form>';
}
function updatePayPreview(){
  const f=$('#payForm');if(!f)return;const l=loanById(f.dataset.loan);if(!l)return;
  const amount=parseMoney($('#payAmount').value),kind=$('#payKind').value,strategy=$('#payStrategy')?$('#payStrategy').value:l.earlyStrategy,box=$('#payPreview');
  if(!(amount>0)){box.innerHTML='<div class="hint">Введите сумму — покажем, как изменится долг'+(kind==='early'?', срок и экономия на процентах':'')+'.</div>';return}
  const row=(k,v,c)=>'<div class="row"><span>'+k+'</span><b class="'+(c||'')+'">'+v+'</b></div>';
  if(kind==='early'){
    if(amount>l.balance){box.innerHTML=row('Сумма больше остатка','максимум '+fmtM0(l.balance),'bad');return}
    const pv=earlyPreview(l,amount,strategy);let html=row('Остаток станет',fmtM0(pv.newBalance),'good');
    if(strategy==='term'){const dm=pv.monthsBefore-pv.monthsAfter;
      html+=row('Срок сократится',isFinite(dm)&&dm>0?'на '+fmtMonths(dm):'—','good')+row('Экономия на процентах','≈ '+fmtM0(pv.saved),'good')+'<div class="hint">Платёж останется '+fmtM0(pv.payBefore)+'/мес — зато закроете кредит раньше.</div>';
    }else html+=row('Новый платёж',fmtM0(pv.newPay)+'/мес','good')+row('Снижение платежа',fmtM0(Math.max(0,pv.payBefore-pv.newPay)),'good')+row('Экономия на процентах','≈ '+fmtM0(pv.saved),'good')+'<div class="hint">Срок по договору сохранится, ежемесячная нагрузка станет меньше.</div>';
    box.innerHTML=html;
  }else{
    const interest=r2(l.balance*l.rate/1200),principal=r2(Math.max(0,amount-interest)),nb=r2(Math.max(0,l.balance-principal));
    let html=row('Проценты за месяц',fmtM0(interest),'bad')+row('Пойдёт в тело долга',fmtM0(principal),'good')+row('Остаток станет',fmtM0(nb));
    if(principal<=0)html+='<div class="hint" style="color:var(--coral-t)">Платёж не покрывает проценты — долг не уменьшится.</div>';
    else if(nb<=0)html+='<div class="hint" style="color:var(--mint)">Этим платежом кредит закроется полностью 🎉</div>';
    box.innerHTML=html;
  }
}
function buildSettings(){
  const p=state.profile,pay=state.pay,st=pwaStatus();
  return drHead('Настройки')+'<div class="dr-body">'+
    '<div class="set-block"><h4>'+icon('gear')+'Профиль</h4>'+
    '<div class="avatar-preview"><span class="avatar" id="setAvatar" style="background:linear-gradient(135deg,'+p.color+',#2EE6A8)">'+esc((p.name.trim()[0]||'К').toUpperCase())+'</span><div><b id="setNamePreview">'+esc(p.name)+'</b><span>имя видно в приветствии и на аватаре</span></div></div>'+
    '<form id="profileForm" novalidate><div class="f-field" id="fwName"><label>Ваше имя</label><input type="text" id="setName" maxlength="24" autocomplete="off" value="'+esc(p.name)+'" placeholder="Как к вам обращаться"><div class="f-err">Введите имя</div></div>'+
    '<div class="f-field"><label>Цвет аватара</label><input type="hidden" id="setColor" value="'+p.color+'"><div class="swatches">'+PALETTE.map(c=>'<button type="button" class="swatch'+(c===p.color?' sel':'')+'" style="--c:'+c+'" data-action="pick-profile-color" data-color="'+c+'" aria-label="Цвет"></button>').join('')+'</div></div>'+
    '<button class="btn btn-primary" type="submit" style="width:100%;justify-content:center">'+icon('check','ic ic-sm')+'Сохранить имя</button></form></div>'+
    '<div class="set-block"><h4>'+icon('banknote')+'Выплаты</h4>'+
    '<form id="payForm2" novalidate><div class="f-row2"><div class="f-field" id="fwSalary"><label>Зарплата</label><input type="text" id="setSalary" inputmode="decimal" value="'+String(pay.salary)+'"><div class="f-err">Больше нуля</div></div>'+
    '<div class="f-field" id="fwAdvance"><label>Аванс</label><input type="text" id="setAdvance" inputmode="decimal" value="'+String(pay.advance)+'"><div class="f-err">Больше нуля</div></div></div>'+
    '<div class="f-row2"><div class="f-field" id="fwPayDay"><label>День зарплаты</label><input type="number" id="setPayDay" min="1" max="31" value="'+pay.payDay+'"><div class="f-err">1–31</div></div>'+
    '<div class="f-field" id="fwAdvDay"><label>День аванса</label><input type="number" id="setAdvDay" min="1" max="31" value="'+pay.advanceDay+'"><div class="f-err">1–31</div></div></div>'+
    '<div class="f-hint" style="margin-bottom:12px">Если дата выпадает на выходной или праздник — выплата накануне, в последний рабочий день (ст. 136 ТК РФ).</div>'+
    '<button class="btn btn-primary" type="submit" style="width:100%;justify-content:center">'+icon('check','ic ic-sm')+'Сохранить выплаты</button></form></div>'+
    '<div class="set-block"><h4>'+icon('phone')+'Приложение</h4>'+
    '<div class="status-line"><span class="status-dot'+(st.installed?'':' warn')+'"></span>'+st.text+'</div>'+
    '<div class="status-line"><span class="status-dot'+(navigator.onLine?'':' warn')+'"></span>'+(navigator.onLine?'В сети':'Офлайн — все функции работают')+'</div>'+
    '<div class="status-line"><span class="status-dot'+(LITE?' warn':'')+'"></span>'+(LITE?'Лёгкий режим графики: плавный скролл на телефоне':'Полная графика')+'</div>'+
    '<div class="set-actions" style="margin-top:10px">'+
    (deferredPrompt?'<button class="btn btn-primary" type="button" data-action="install">'+icon('download','ic ic-sm')+'Установить</button>':'')+
    '<button class="btn" type="button" data-action="install-guide">'+icon('phone','ic ic-sm')+'Инструкция</button>'+
    '<button class="btn" type="button" data-action="check-update">'+icon('undo','ic ic-sm')+'Проверить обновление</button></div>'+
    '<div class="f-hint" style="margin-top:10px">Версия '+APP_VERSION+'. Данные хранятся на устройстве, интернет не нужен.</div></div>'+
    '<div class="set-block"><h4>'+icon('download')+'Данные</h4><div class="set-actions">'+
    '<button class="btn" type="button" data-action="export-json">'+icon('download','ic ic-sm')+'Экспорт JSON</button>'+
    '<button class="btn" type="button" data-action="import-json">'+icon('upload','ic ic-sm')+'Импорт JSON</button>'+
    '<button class="btn" type="button" data-action="export-csv">'+icon('download','ic ic-sm')+'Экспорт CSV</button>'+
    '<button class="btn" type="button" data-action="toggle-sound">'+icon(state.sound?'sound-on':'sound-off','ic ic-sm')+(state.sound?'Звук включён':'Звук выключен')+'</button>'+
    '<button class="btn" type="button" data-action="toggle-lite">'+icon('spark','ic ic-sm')+(LITE?'Включить полную графику':'Включить лёгкий режим')+'</button>'+
    '</div><div class="f-hint" style="margin:10px 0 12px">JSON — полная резервная копия: операции, кредиты, лимиты, профиль. Храните файл в облаке или отправьте себе в мессенджер.</div>'+
    '<div class="set-actions"><button class="btn btn-danger" type="button" data-action="clean-start">'+icon('trash','ic ic-sm')+'Начать с чистого листа</button>'+
    '<button class="btn btn-ghost" type="button" data-action="reset-demo">'+icon('undo','ic ic-sm')+'Вернуть демо-данные</button></div></div>'+
    '</div><div class="dr-foot"><button class="btn btn-primary" type="button" data-action="drawer-close">Готово</button></div>';
}
function buildInstallGuide(tab){
  const t=tab||(isIOS()?'ios':'android'),st=pwaStatus();
  const tabs='<div class="seg-ctl" style="margin-bottom:16px"><button type="button" data-action="guide-tab" data-tab="ios" class="'+(t==='ios'?'active':'')+'">iPhone</button><button type="button" data-action="guide-tab" data-tab="android" class="'+(t==='android'?'active':'')+'">Android</button><button type="button" data-action="guide-tab" data-tab="desktop" class="'+(t==='desktop'?'active':'')+'">ПК</button></div>';
  const steps=arr=>'<div class="steps">'+arr.map(s=>'<div class="step"><div>'+s+'</div></div>').join('')+'</div>';
  let body='';
  if(t==='ios')body=steps(['Откройте ссылку в <b>Safari</b> (не Chrome).','Нажмите <b>«Поделиться»</b> — квадрат со стрелкой внизу.','Прокрутите список → <b>«На экран „Домой“»</b>.','Название <b>Копейка</b> → <b>«Добавить»</b>.','Запускайте с иконки: полный экран и работа <b>без интернета</b>.'])+'<div class="dr-note">Данные Safari и установленной версии раздельные. Перенос: в Safari → Настройки → Экспорт JSON, затем в приложении → Импорт JSON.</div>';
  else if(t==='android')body=steps(['Откройте ссылку в <b>Chrome</b>.','Нажмите <b>«Установить»</b> в шапке или баннер внизу.','Если кнопки нет — меню <b>⋮</b> → <b>«Установить приложение»</b>.','Подтвердите — иконка появится на рабочем столе.','Откройте с иконки: полный экран, офлайн, данные на телефоне.']);
  else body=steps(['Откройте ссылку в <b>Chrome</b> или <b>Edge</b>.','В адресной строке справа нажмите значок <b>установки</b>.','Или кнопка <b>«Установить»</b> в шапке приложения.','Подтвердите — откроется отдельным окном.']);
  const hosting=location.protocol==='file:'?'<div class="dr-note" style="border-color:rgba(255,176,32,.45);color:var(--amber)">Файл открыт локально (<code>file://</code>). Для установки выложите папку на GitHub Pages или Netlify и откройте по ссылке <code>https://…</code></div>':'';
  return drHead('Установка на телефон')+'<div class="dr-body"><div class="status-line"><span class="status-dot'+(st.installed?'':' warn')+'"></span>'+st.text+'</div>'+hosting+tabs+body+'<div class="dr-section-t">Проверка офлайн</div><div class="dr-note">Включите авиарежим и откройте приложение с иконки — операции, кредиты и графики работают. Данные никуда не отправляются.</div></div><div class="dr-foot">'+(deferredPrompt?'<button class="btn btn-primary" type="button" data-action="install">'+icon('download','ic ic-sm')+'Установить сейчас</button>':'')+'<button class="btn" type="button" data-action="drawer-close">Понятно</button></div>';
}
function openDrawer(html,label){
  drawer.innerHTML=html;drawer.setAttribute('aria-label',label||'Панель');
  drawer.classList.add('open');drawer.setAttribute('aria-hidden','false');
  scrim.classList.add('show');document.body.classList.add('locked');
  if(!drawerOpen)lastFocus=document.activeElement;
  drawerOpen=true;
  setTimeout(()=>{const f=drawer.querySelector('input:not([type=hidden]),select,textarea,button');if(f&&!matchMedia('(pointer:coarse)').matches)f.focus();if(drawer.querySelector('#payForm'))updatePayPreview()},120);
}
function closeDrawer(){
  if(!drawerOpen)return;
  drawer.classList.remove('open');drawer.setAttribute('aria-hidden','true');
  scrim.classList.remove('show');document.body.classList.remove('locked');
  drawerOpen=false;drawerLoanId=null;
  if(lastFocus&&lastFocus.isConnected)lastFocus.focus();
}
const setErr=(id,bad)=>{const w=$('#'+id);if(w)w.classList.toggle('invalid',bad)};
function submitTx(){
  const f=$('#txForm');if(!f)return;const id=f.dataset.id||null;
  const type=$('#txType').value,title=$('#txTitle').value.trim(),amount=parseMoney($('#txAmount').value),categoryId=$('#txCatSel').value,date=$('#txDate').value,note=$('#txNote').value.trim();
  const badA=!(amount>0&&amount<1e9),badT=!title,badD=!/^\d{4}-\d{2}-\d{2}$/.test(date)||isNaN(new Date(date+'T00:00:00'));
  setErr('fwAmount',badA);setErr('fwTitle',badT);setErr('fwDate',badD);
  if(badA||badT||badD){SFX.err();const fi=drawer.querySelector('.f-field.invalid input');if(fi)fi.focus();return}
  let tx;
  if(id){const i=state.transactions.findIndex(t=>t.id===id);if(i<0)return;tx={...state.transactions[i],type,title,amount,categoryId,date,note};state.transactions[i]=tx}
  else{tx={id:uid(),type,title,amount,categoryId,date,note,createdAt:Date.now()};state.transactions.push(tx)}
  lastAdded=tx.id;save();closeDrawer();
  const k=date.slice(0,7);
  if(k!==viewMonth){viewMonth=k;sel.clear();renderAll(true)}else renderAll(false);
  SFX.add();toast((id?'Операция обновлена':'Операция добавлена')+': <b>'+esc(title)+'</b> · '+fmtSign(type==='expense'?-amount:amount),{type:'success'});
}
function submitCat(){
  const f=$('#catForm');if(!f)return;const id=f.dataset.id||null;
  const name=$('#catName').value.trim(),limit=parseMoney($('#catLimit').value),color=$('#catColor').value,icn=$('#catIcon').value;
  const badN=!name,badL=!(limit>0&&limit<1e9);setErr('fwCatName',badN);setErr('fwCatLimit',badL);
  if(badN||badL){SFX.err();return}
  if(id){const c=catMap.get(id);if(c)Object.assign(c,{name,limit,color,icon:icn})}
  else state.categories.splice(state.categories.findIndex(c=>c.kind==='income'),0,{id:uid(),name,limit,color,icon:icn,kind:'expense'});
  save();closeDrawer();renderAll(false);SFX.ok();
  toast(id?'Категория <b>'+esc(name)+'</b> обновлена':'Категория <b>'+esc(name)+'</b> создана',{type:'success'});
}
function submitLoan(){
  const f=$('#loanForm');if(!f)return;const id=f.dataset.id||null;
  const name=$('#loanName').value.trim(),bank=$('#loanBank').value.trim(),principal=parseMoney($('#loanPrincipal').value),rate=parseMoney($('#loanRate').value),term=Math.round(Number($('#loanTerm').value));
  const startDate=$('#loanStart').value,payDay=Math.round(Number($('#loanPayDay').value)),balance=parseMoney($('#loanBalance').value);
  const mRaw=$('#loanMonthly').value.trim(),monthly=mRaw?parseMoney(mRaw):0,strategy=$('#loanStrategy').value,color=$('#loanColor').value;
  const badN=!name,badP=!(principal>0&&principal<1e10),badR=!(rate>=0&&rate<=100),badT=!(term>=1&&term<=600),badD=!/^\d{4}-\d{2}-\d{2}$/.test(startDate),badPD=!(payDay>=1&&payDay<=31),badB=!(balance>=0&&balance<1e10),badM=mRaw&&!(monthly>0);
  setErr('fwLoanName',badN);setErr('fwLoanPrincipal',badP);setErr('fwLoanRate',badR);setErr('fwLoanTerm',badT);setErr('fwLoanStart',badD);setErr('fwLoanPayDay',badPD);setErr('fwLoanBalance',badB);
  if(badN||badP||badR||badT||badD||badPD||badB||badM){SFX.err();const fi=drawer.querySelector('.f-field.invalid input');if(fi)fi.focus();return}
  const mp=monthly>0?monthly:r2(annuity(principal,rate,term));
  if(id){const l=loanById(id);if(!l)return;Object.assign(l,{name,bank,principal,rate,termMonths:term,startDate,paymentDay:payDay,balance:r2(balance),monthlyPayment:r2(mp),earlyStrategy:strategy,color})}
  else state.loans.push({id:uid(),name,bank,principal,rate,termMonths:term,startDate,paymentDay:payDay,balance:r2(balance),monthlyPayment:r2(mp),earlyStrategy:strategy,color,payments:[],createdAt:Date.now()});
  save();closeDrawer();renderAll(false);SFX.ok();
  toast(id?'Кредит <b>'+esc(name)+'</b> обновлён':'Кредит <b>'+esc(name)+'</b> добавлен · платёж '+fmtM0(mp)+'/мес',{type:'success'});
}
function submitPay(){
  const f=$('#payForm');if(!f)return;const l=loanById(f.dataset.loan);if(!l)return;
  const kind=$('#payKind').value,strategy=$('#payStrategy')?$('#payStrategy').value:l.earlyStrategy,amount=parseMoney($('#payAmount').value),date=$('#payDate').value;
  const badD=!/^\d{4}-\d{2}-\d{2}$/.test(date)||isNaN(new Date(date+'T00:00:00'));
  const badA=!(amount>0&&amount<1e10)||(kind==='early'&&amount>l.balance+0.005);
  setErr('fwPayAmount',badA);setErr('fwPayDate',badD);
  if(badA||badD){SFX.err();const e=$('#fwPayAmount .f-err');if(e)e.textContent=kind==='early'&&amount>l.balance?'Сумма больше остатка долга':'Введите корректную сумму';return}
  let p;
  if(kind==='early'){const pv=earlyPreview(l,amount,strategy);
    p={id:uid(),date,amount:r2(amount),kind:'early',interest:0,principal:r2(amount),strategy,prevPayment:strategy==='payment'?loanMonthly(l):null,newPayment:strategy==='payment'?r2(pv.newPay):null,saved:r2(pv.saved),note:strategy==='term'?'Сокращение срока':'Уменьшение платежа'};
  }else{const interest=r2(l.balance*l.rate/1200),principal=r2(Math.max(0,Math.min(amount,l.balance+interest)-interest));
    p={id:uid(),date,amount:r2(amount),kind:'regular',interest,principal,prevPayment:null,newPayment:null,saved:0,note:''}}
  l.payments.push(p);applyPayment(l,p,1);
  const tx=loanTx(l,p);state.transactions.push(tx);lastAdded=tx.id;
  save();closeDrawer();
  const k=date.slice(0,7);
  if(k!==viewMonth){viewMonth=k;sel.clear();renderAll(true)}else renderAll(false);
  const closed=l.balance<=0.005;
  if(kind==='early'){SFX.early();toast('Досрочный платёж <b>'+fmtM0(amount)+'</b> · экономия ≈ <b>'+fmtM0(p.saved)+'</b>'+(strategy==='payment'?' · новый платёж '+fmtM0(l.monthlyPayment)+'/мес':''),{type:'success'})}
  else{SFX.pay();toast('Платёж внесён: <b>'+fmtM0(amount)+'</b> · в тело долга '+fmtM0(p.principal),{type:'success'})}
  if(closed)setTimeout(()=>{SFX.ok();toast('🎉 Кредит <b>'+esc(l.name)+'</b> полностью закрыт!',{type:'success',dur:9000})},400);
}
function submitProfile(){
  const name=$('#setName').value.trim();
  if(!name){setErr('fwName',true);SFX.err();return}
  state.profile.name=name;state.profile.color=$('#setColor').value;
  save();renderProfile();SFX.ok();
  const av=$('#setAvatar');if(av){av.textContent=(name[0]||'К').toUpperCase();av.style.background='linear-gradient(135deg,'+state.profile.color+',#2EE6A8)'}
  const np=$('#setNamePreview');if(np)np.textContent=name;
  toast('Имя обновлено: <b>'+esc(name)+'</b>',{type:'success'});
}
function submitPaySettings(){
  const salary=parseMoney($('#setSalary').value),advance=parseMoney($('#setAdvance').value),payDay=Math.round(Number($('#setPayDay').value)),advDay=Math.round(Number($('#setAdvDay').value));
  const b1=!(salary>0),b2=!(advance>0),b3=!(payDay>=1&&payDay<=31),b4=!(advDay>=1&&advDay<=31);
  setErr('fwSalary',b1);setErr('fwAdvance',b2);setErr('fwPayDay',b3);setErr('fwAdvDay',b4);
  if(b1||b2||b3||b4){SFX.err();return}
  state.pay={salary,advance,payDay,advanceDay:advDay};PAYCFG=state.pay;
  save();renderAll(false);SFX.ok();
  toast('Выплаты обновлены: зарплата <b>'+fmtM0(salary)+'</b> '+payDay+'-го, аванс <b>'+fmtM0(advance)+'</b> '+advDay+'-го',{type:'success'});
}
function deletePayment(loanId,pid){
  const l=loanById(loanId);if(!l)return;const p=l.payments.find(x=>x.id===pid);if(!p)return;
  const tx=state.transactions.find(t=>t.linkedPaymentId===pid);
  applyPayment(l,p,-1);l.payments=l.payments.filter(x=>x.id!==pid);
  state.transactions=state.transactions.filter(t=>t.linkedPaymentId!==pid);
  save();renderAll(false);
  if(drawerOpen&&drawerLoanId===loanId)openDrawer(buildLoanView(l),'Кредит');
  SFX.del();
  toast('Платёж удалён — остаток долга возвращён',{type:'danger',undo:()=>{l.payments.push(p);applyPayment(l,p,1);if(tx)state.transactions.push(tx);save();renderAll(false);if(drawerOpen&&drawerLoanId===loanId)openDrawer(buildLoanView(l),'Кредит');SFX.undo();toast('Платёж восстановлен',{type:'success'})}});
}
function delLoan(id){
  const idx=state.loans.findIndex(l=>l.id===id);if(idx<0)return;
  const l=state.loans[idx],txs=state.transactions.filter(t=>t.linkedLoanId===id);
  state.loans.splice(idx,1);state.transactions=state.transactions.filter(t=>t.linkedLoanId!==id);
  save();closeDrawer();renderAll(false);SFX.del();
  toast('Кредит <b>'+esc(l.name)+'</b> удалён вместе с платежами',{type:'danger',undo:()=>{state.loans.splice(idx,0,l);state.transactions.push(...txs);save();renderAll(false);SFX.undo();toast('Кредит восстановлен',{type:'success'})}});
}

/* ═════ actions ═════ */
function setMonth(k){viewMonth=k;sel.clear();closePopover();renderAll(true)}
function openTx(id){const t=state.transactions.find(t=>t.id===id);if(t){openDrawer(buildTxView(t),'Операция');SFX.click()}}
function editTx(id){const t=state.transactions.find(t=>t.id===id);if(!t)return;if(t.linkedPaymentId){openTx(id);return}openDrawer(buildTxForm(t),'Редактирование операции')}
function delTx(id){
  const t=state.transactions.find(t=>t.id===id);if(!t)return;
  if(t.linkedPaymentId){deletePayment(t.linkedLoanId,t.linkedPaymentId);return}
  state.transactions=state.transactions.filter(x=>x.id!==id);sel.delete(id);
  save();if(drawerOpen)closeDrawer();renderAll(false);SFX.del();
  toast('Удалено: <b>'+esc(t.title)+'</b> · '+fmtM(t.amount),{type:'danger',undo:()=>{state.transactions.push(t);lastAdded=t.id;save();renderAll(false);SFX.undo();toast('Операция восстановлена',{type:'success'})}});
}
function dupTx(id){
  const t=state.transactions.find(t=>t.id===id);if(!t||t.linkedPaymentId)return;
  const copy={...t,id:uid(),createdAt:Date.now()};state.transactions.push(copy);lastAdded=copy.id;save();closeDrawer();
  const k=copy.date.slice(0,7);if(k!==viewMonth){viewMonth=k;renderAll(true)}else renderAll(false);
  SFX.add();toast('Операция продублирована: <b>'+esc(copy.title)+'</b>',{type:'success'});
}
function bulkDelete(){
  const ids=[...sel];if(!ids.length)return;
  const removed=state.transactions.filter(t=>sel.has(t.id)),effects=[];
  removed.forEach(t=>{if(t.linkedPaymentId){const l=loanById(t.linkedLoanId),p=l&&l.payments.find(x=>x.id===t.linkedPaymentId);if(l&&p){effects.push({l,p});applyPayment(l,p,-1);l.payments=l.payments.filter(x=>x.id!==p.id)}}});
  state.transactions=state.transactions.filter(t=>!sel.has(t.id));sel.clear();save();renderAll(false);SFX.del();
  const n=removed.length;
  toast('Удалено '+n+' '+plural(n,['операция','операции','операций'])+(effects.length?' · остатки кредитов пересчитаны':''),{type:'danger',undo:()=>{state.transactions.push(...removed);effects.forEach(({l,p})=>{l.payments.push(p);applyPayment(l,p,1)});save();renderAll(false);SFX.undo();toast('Восстановлено '+n+' '+plural(n,['операция','операции','операций']),{type:'success'})}});
}
function bulkClear(){sel.clear();renderTx();SFX.click()}
function resetFilters(){ui={query:'',type:'all',cat:'all',sort:'date-desc'};sel.clear();renderToolbar();renderChips();renderTx();SFX.click()}
function applyView(id){const v=allViews().find(v=>v.id===id);if(!v)return;ui={query:v.query||'',type:v.type||'all',cat:v.cat||'all',sort:v.sort||'date-desc'};sel.clear();renderToolbar();renderChips();renderTx();SFX.click()}
function delView(id){const v=state.views.find(v=>v.id===id);if(!v)return;state.views=state.views.filter(x=>x.id!==id);save();renderChips();SFX.del();toast('Вид «'+esc(v.name)+'» удалён',{type:'info',undo:()=>{state.views.push(v);save();renderChips();SFX.undo()}})}
function openPopover(){
  const parts=[ui.type==='all'?'все типы':ui.type==='expense'?'расходы':'доходы'];
  if(ui.cat!=='all')parts.push('категория: '+(catMap.get(ui.cat)||{}).name);
  if(ui.query)parts.push('поиск: «'+ui.query+'»');
  parts.push({'date-desc':'сначала новые','date-asc':'сначала старые','amount-desc':'сумма ↓','amount-asc':'сумма ↑'}[ui.sort]);
  $('#viewSummary').textContent='Текущие фильтры: '+parts.join(' · ');
  $('#viewPopover').classList.add('open');setTimeout(()=>$('#viewName').focus(),80);
}
function closePopover(){$('#viewPopover').classList.remove('open')}
function confirmView(){
  const name=$('#viewName').value.trim();
  if(!name){$('#viewName').style.borderColor='var(--coral)';SFX.err();return}
  state.views.push({id:uid(),name,query:ui.query,type:ui.type,cat:ui.cat,sort:ui.sort});
  save();$('#viewName').value='';closePopover();renderChips();SFX.ok();toast('Вид «<b>'+esc(name)+'</b>» сохранён',{type:'success'});
}
function moveCat(id,dir){
  const cats=expenseCats(),i=cats.findIndex(c=>c.id===id),j=i+dir;if(i<0||j<0||j>=cats.length)return;
  flipGrid('#budgetGrid','.b-card',()=>{const t=cats[i];cats[i]=cats[j];cats[j]=t;state.categories=[...cats,...state.categories.filter(c=>c.kind==='income')];save()},renderBudgets);SFX.click();
}
function inlineLimit(id,btn){
  const c=catMap.get(id);if(!c)return;
  const input=document.createElement('input');input.type='text';input.inputMode='decimal';input.className='inline-limit-input';input.value=String(c.limit);
  btn.replaceWith(input);input.focus();input.select();
  let done=false;
  const commit=ok=>{if(done)return;done=true;const v=parseMoney(input.value);
    if(ok&&v>0&&v<1e9){c.limit=v;save();renderAll(false);SFX.ok()}else{if(ok)SFX.err();renderBudgets(false)}};
  input.addEventListener('keydown',e=>{if(e.key==='Enter')commit(true);if(e.key==='Escape')commit(false)});
  input.addEventListener('blur',()=>commit(true));
}
function delCat(id){
  const c=catMap.get(id);if(!c)return;
  const used=state.transactions.filter(t=>t.categoryId===id).length;
  if(used>0){SFX.err();toast('В категории «'+esc(c.name)+'» есть операции ('+used+' шт.) — сначала удалите или перенесите их',{type:'warn'});return}
  const idx=state.categories.findIndex(x=>x.id===id);state.categories.splice(idx,1);
  if(ui.cat===id)ui.cat='all';
  save();closeDrawer();renderAll(false);SFX.del();
  toast('Категория «'+esc(c.name)+'» удалена',{type:'danger',undo:()=>{state.categories.splice(idx,0,c);save();renderAll(false);SFX.undo()}});
}
function toggleSound(){
  state.sound=!state.sound;save();
  if(master)master.gain.value=state.sound?0.5:0;
  const b=$('#soundBtn');
  b.innerHTML='<svg class="ic"><use href="#i-sound-'+(state.sound?'on':'off')+'"/></svg>';
  b.setAttribute('aria-pressed',String(state.sound));
  b.setAttribute('aria-label',state.sound?'Выключить звук':'Включить звук');
  b.title=state.sound?'Звук включён':'Звук выключен';
  if(state.sound)SFX.ok();
}
function download(name,content,type){
  const blob=new Blob([content],{type});const a=document.createElement('a');
  a.href=URL.createObjectURL(blob);a.download=name;document.body.appendChild(a);a.click();a.remove();
  setTimeout(()=>URL.revokeObjectURL(a.href),3000);
}
function exportCSV(){
  const rows=[['Дата','Тип','Категория','Название','Сумма','Заметка']];
  const sorted=[...state.transactions].sort((a,b)=>a.date.localeCompare(b.date));
  for(const t of sorted)rows.push([t.date.split('-').reverse().join('.'),t.type==='expense'?'Расход':'Доход',(catMap.get(t.categoryId)||{}).name||'',t.title,String(t.amount).replace('.',','),t.note||'']);
  download('kopeyka-'+isoD(TODAY)+'.csv','\uFEFF'+rows.map(r=>r.map(v=>'"'+String(v).replace(/"/g,'""')+'"').join(';')).join('\r\n'),'text/csv;charset=utf-8');
  SFX.ok();toast('Экспортировано '+sorted.length+' '+plural(sorted.length,['операция','операции','операций']),{type:'success'});
}
function exportJSON(){download('kopeyka-backup-'+isoD(TODAY)+'.json',JSON.stringify(state,null,2),'application/json');SFX.ok();toast('Резервная копия сохранена в загрузки',{type:'success'})}
function importJSON(){$('#importFile').click()}
function handleImport(file){
  const rd=new FileReader();
  rd.onload=()=>{
    try{
      const data=JSON.parse(String(rd.result));
      if(!data||!Array.isArray(data.transactions))throw new Error('bad');
      const snap=JSON.parse(JSON.stringify(state));
      state=normalize(data);PAYCFG=state.pay;save();
      viewMonth=CUR_KEY;sel.clear();ui={query:'',type:'all',cat:'all',sort:'date-desc'};
      closeDrawer();renderAll(true);SFX.ok();
      toast('Загружено '+state.transactions.length+' '+plural(state.transactions.length,['операция','операции','операций'])+' и '+state.loans.length+' '+plural(state.loans.length,['кредит','кредита','кредитов']),{type:'success',undo:()=>{state=snap;PAYCFG=state.pay;save();renderAll(true);SFX.undo();toast('Прежние данные возвращены',{type:'success'})}});
    }catch(e){SFX.err();toast('Не удалось прочитать файл — нужен JSON из кнопки «Экспорт JSON»',{type:'warn'})}
  };
  rd.onerror=()=>{SFX.err();toast('Файл не читается',{type:'warn'})};
  rd.readAsText(file);
}
function cleanStart(){
  const snap=JSON.parse(JSON.stringify(state));
  state.transactions=[];state.loans=[];state.views=[];
  save();closeDrawer();viewMonth=CUR_KEY;sel.clear();renderAll(true);SFX.del();
  toast('Чистый лист: операции и кредиты удалены, категории и настройки сохранены',{type:'danger',dur:11000,undo:()=>{state=snap;PAYCFG=state.pay;save();renderAll(true);SFX.undo();toast('Данные возвращены',{type:'success'})}});
}
function resetDemo(){
  const snap=JSON.parse(JSON.stringify(state)),sound=state.sound,profile=state.profile,pay=state.pay;
  state=fresh();state.sound=sound;state.profile=profile;state.pay=pay;PAYCFG=pay;
  viewMonth=CUR_KEY;sel.clear();ui={query:'',type:'all',cat:'all',sort:'date-desc'};
  save();closeDrawer();renderAll(true);SFX.ok();
  toast('Демо-данные восстановлены',{type:'info',undo:()=>{state=snap;PAYCFG=state.pay;save();renderAll(true);SFX.undo();toast('Ваши данные возвращены',{type:'success'})}});
}

/* ═════ PWA ═════ */
let deferredPrompt=null,swReg=null;
const isStandalone=()=>matchMedia('(display-mode: standalone)').matches||matchMedia('(display-mode: fullscreen)').matches||navigator.standalone===true;
const isIOS=()=>/iphone|ipad|ipod/i.test(navigator.userAgent)||(navigator.platform==='MacIntel'&&navigator.maxTouchPoints>1);
function pwaStatus(){
  if(isStandalone())return{installed:true,text:'Приложение установлено и запущено с иконки'};
  if(location.protocol==='file:')return{installed:false,text:'Открыто как локальный файл — установка недоступна'};
  if(!('serviceWorker' in navigator))return{installed:false,text:'Браузер не поддерживает установку'};
  return{installed:false,text:'Работает в браузере — можно установить на устройство'};
}
function updateNetChip(){$('#netChip').classList.toggle('hidden',navigator.onLine)}
function initPWA(){
  updateNetChip();
  addEventListener('online',()=>{updateNetChip();toast('Снова в сети. Данные всегда хранятся на устройстве',{type:'info',dur:4000})});
  addEventListener('offline',()=>{updateNetChip();toast('Офлайн-режим: всё продолжает работать',{type:'info',dur:4000})});
  addEventListener('beforeinstallprompt',e=>{e.preventDefault();deferredPrompt=e;$('#installBtn').classList.remove('hidden')});
  addEventListener('appinstalled',()=>{deferredPrompt=null;$('#installBtn').classList.add('hidden');SFX.ok();toast('🎉 «Копейка» установлена — запускайте с иконки',{type:'success',dur:9000})});
  if(isIOS()&&!isStandalone()&&location.protocol!=='file:'&&!localStorage.getItem('kopeyka.iosHint')){
    setTimeout(()=>{try{localStorage.setItem('kopeyka.iosHint','1')}catch(e){}
      toast('iPhone: «Поделиться» → <b>На экран «Домой»</b>',{type:'info',dur:14000,action:{label:'Инструкция',fn:()=>openDrawer(buildInstallGuide('ios'),'Установка')}})},2500);
  }
  if('serviceWorker' in navigator&&location.protocol!=='file:'){
    navigator.serviceWorker.register('sw.js').then(reg=>{
      swReg=reg;
      reg.addEventListener('updatefound',()=>{
        const nw=reg.installing;if(!nw)return;
        nw.addEventListener('statechange',()=>{
          if(nw.state==='installed'&&navigator.serviceWorker.controller)toast('Доступна новая версия приложения',{type:'info',dur:20000,action:{label:'Обновить',fn:()=>nw.postMessage('SKIP_WAITING')}});
        });
      });
    }).catch(()=>{});
    let reloaded=false;
    navigator.serviceWorker.addEventListener('controllerchange',()=>{if(reloaded)return;reloaded=true;location.reload()});
  }
}
function doInstall(){
  if(deferredPrompt){
    deferredPrompt.prompt();
    deferredPrompt.userChoice.then(ch=>{
      deferredPrompt=null;$('#installBtn').classList.add('hidden');
      if(ch.outcome==='accepted')SFX.ok();else toast('Установку можно запустить позже: Настройки → Установить',{type:'info'});
    });
  }else openDrawer(buildInstallGuide(),'Установка');
}
function checkUpdate(){
  if(!swReg){toast('Обновления проверяются только в установленной версии по https-ссылке',{type:'info'});return}
  swReg.update().then(()=>{
    if(swReg.installing||swReg.waiting)toast('Загружаем обновление…',{type:'info',action:{label:'Применить',fn:()=>{(swReg.waiting||swReg.installing).postMessage('SKIP_WAITING')}}});
    else toast('У вас последняя версия '+APP_VERSION,{type:'success'});
  }).catch(()=>toast('Не удалось проверить обновление — нет сети',{type:'warn'}));
}

/* ═════ events ═════ */
document.addEventListener('click',e=>{
  if(e.target.closest('.check'))return;
  const el=e.target.closest('[data-action]');
  if(!e.target.closest('#viewPopover')&&(!el||el.dataset.action!=='save-view'))closePopover();
  if(!el)return;
  const a=el.dataset.action,id=el.dataset.id;
  switch(a){
    case 'nav-prev':setMonth(addMonths(viewMonth,-1));SFX.click();break;
    case 'nav-next':setMonth(addMonths(viewMonth,1));SFX.click();break;
    case 'nav-today':if(viewMonth!==CUR_KEY){setMonth(CUR_KEY);SFX.click()}break;
    case 'sound-toggle':case 'toggle-sound':toggleSound();if(a==='toggle-sound'&&drawerOpen)openDrawer(buildSettings(),'Настройки');break;
    case 'toggle-lite':LITE=!LITE;document.body.classList.toggle('lite',LITE);renderAll(false);if(drawerOpen)openDrawer(buildSettings(),'Настройки');SFX.click();break;
    case 'settings':openDrawer(buildSettings(),'Настройки');SFX.click();break;
    case 'install':doInstall();break;
    case 'install-guide':openDrawer(buildInstallGuide(),'Установка');SFX.click();break;
    case 'guide-tab':openDrawer(buildInstallGuide(el.dataset.tab),'Установка');SFX.click();break;
    case 'check-update':checkUpdate();break;
    case 'new-tx':openDrawer(buildTxForm(null),'Новая операция');SFX.click();break;
    case 'open-tx':openTx(id);break;
    case 'edit-tx':editTx(id);SFX.click();break;
    case 'del-tx':delTx(id);break;
    case 'dup-tx':dupTx(id);break;
    case 'seg-type':ui.type=el.dataset.type;sel.clear();renderToolbar();renderChips();renderTx();SFX.click();break;
    case 'reset-filters':resetFilters();break;
    case 'apply-view':applyView(id);break;
    case 'del-view':e.stopPropagation();delView(id);break;
    case 'save-view':$('#viewPopover').classList.contains('open')?closePopover():openPopover();SFX.click();break;
    case 'confirm-view':confirmView();break;
    case 'bulk-delete':bulkDelete();break;
    case 'bulk-clear':bulkClear();break;
    case 'add-cat':openDrawer(buildCatForm(null),'Новая категория');SFX.click();break;
    case 'edit-cat':{const c=catMap.get(id);if(c)openDrawer(buildCatForm(c),'Категория');SFX.click();break}
    case 'del-cat':delCat(id);break;
    case 'inline-limit':inlineLimit(id,el);break;
    case 'move-cat':moveCat(id,+el.dataset.dir);break;
    case 'cat-filter':applyCatFilter(id);break;
    case 'new-loan':openDrawer(buildLoanForm(null),'Новый кредит');SFX.click();break;
    case 'open-loan':{const l=loanById(id);if(l)openDrawer(buildLoanView(l),'Кредит');SFX.click();break}
    case 'edit-loan':{const l=loanById(id);if(l)openDrawer(buildLoanForm(l),'Редактирование кредита');SFX.click();break}
    case 'del-loan':delLoan(id);break;
    case 'pay-loan':{const l=loanById(id);if(l&&l.balance>0)openDrawer(buildPayForm(l,'regular'),'Платёж по кредиту');SFX.click();break}
    case 'early-loan':{const l=loanById(id);if(l&&l.balance>0)openDrawer(buildPayForm(l,'early'),'Досрочный платёж');SFX.click();break}
    case 'del-pay':deletePayment(el.dataset.loan,id);break;
    case 'loan-strategy':$('#loanStrategy').value=el.dataset.strategy;$$('[data-action=loan-strategy]',drawer).forEach(b=>b.classList.toggle('active',b===el));SFX.click();break;
    case 'pay-strategy':$('#payStrategy').value=el.dataset.strategy;$$('[data-action=pay-strategy]',drawer).forEach(b=>b.classList.toggle('active',b===el));updatePayPreview();SFX.click();break;
    case 'pay-kind':{const l=loanById(drawerLoanId);if(l)openDrawer(buildPayForm(l,el.dataset.kind),'Платёж по кредиту');SFX.click();break}
    case 'pick-loan-color':$('#loanColor').value=el.dataset.color;$$('.swatch',drawer).forEach(s=>s.classList.toggle('sel',s===el));SFX.click();break;
    case 'pick-profile-color':{
      $('#setColor').value=el.dataset.color;$$('.swatch',drawer).forEach(s=>s.classList.toggle('sel',s===el));
      const av=$('#setAvatar');if(av)av.style.background='linear-gradient(135deg,'+el.dataset.color+',#2EE6A8)';SFX.click();break}
    case 'drawer-close':closeDrawer();SFX.click();break;
    case 'form-type':{
      const t=el.dataset.type;$('#txType').value=t;
      $$('.seg-type button',drawer).forEach(b=>b.classList.toggle('active',b.dataset.type===t));
      const s=$('#txCatSel'),cur=s.value;
      s.innerHTML=catOptions(t,(catMap.get(cur)&&catMap.get(cur).kind===t)?cur:null);
      drawer.querySelector('.amount-wrap').className='amount-wrap '+t;SFX.click();break}
    case 'pick-color':$('#catColor').value=el.dataset.color;$$('.swatch',drawer).forEach(s=>s.classList.toggle('sel',s===el));SFX.click();break;
    case 'pick-icon':$('#catIcon').value=el.dataset.icon;$$('.icon-pick button',drawer).forEach(s=>s.classList.toggle('sel',s===el));SFX.click();break;
    case 'export-csv':exportCSV();break;
    case 'export-json':exportJSON();break;
    case 'import-json':importJSON();break;
    case 'clean-start':cleanStart();break;
    case 'reset-demo':resetDemo();break;
  }
});
document.addEventListener('change',e=>{
  const t=e.target;
  if(t.classList.contains('tx-check')){const id=t.dataset.id;t.checked?sel.add(id):sel.delete(id);const row=t.closest('.tx');if(row)row.classList.toggle('selected',t.checked);updateBulk();SFX.click()}
  else if(t.id==='checkAll'){const ids=filteredTx().map(x=>x.id);if(t.checked)ids.forEach(id=>sel.add(id));else sel.clear();renderTx();SFX.click()}
  else if(t.id==='fCat'){ui.cat=t.value;sel.clear();renderChips();renderTx();SFX.click()}
  else if(t.id==='fSort'){ui.sort=t.value;sel.clear();renderChips();renderTx();SFX.click()}
  else if(t.id==='importFile'&&t.files&&t.files[0]){handleImport(t.files[0]);t.value=''}
});
let searchTm=null;
document.addEventListener('input',e=>{
  if(e.target.id==='fSearch'){clearTimeout(searchTm);searchTm=setTimeout(()=>{ui.query=e.target.value.trim();sel.clear();renderChips();renderTx()},140)}
  if(e.target.closest('.f-field'))e.target.closest('.f-field').classList.remove('invalid');
  if(e.target.id==='viewName')e.target.style.borderColor='';
  if(e.target.closest('#payForm'))updatePayPreview();
  if(e.target.id==='setName'){const v=e.target.value.trim(),p=$('#setNamePreview'),av=$('#setAvatar');if(p)p.textContent=v||'Без имени';if(av)av.textContent=(v[0]||'К').toUpperCase()}
});
drawer.addEventListener('submit',e=>{
  e.preventDefault();
  const id=e.target.id;
  if(id==='txForm')submitTx();else if(id==='catForm')submitCat();else if(id==='loanForm')submitLoan();
  else if(id==='payForm')submitPay();else if(id==='profileForm')submitProfile();else if(id==='payForm2')submitPaySettings();
});
document.addEventListener('keydown',e=>{
  if(e.key==='Escape'){
    if($('#viewPopover').classList.contains('open')){closePopover();return}
    if(drawerOpen){closeDrawer();return}
    if(sel.size){bulkClear();return}
    return;
  }
  if(e.key==='Enter'&&e.target.id==='viewName'){e.preventDefault();confirmView();return}
  if(e.key==='Enter'&&e.target.id==='navMonth'){setMonth(CUR_KEY);return}
  if(e.key==='Enter'&&e.target.classList){
    if(e.target.classList.contains('loan-card')){const l=loanById(e.target.dataset.id);if(l)openDrawer(buildLoanView(l),'Кредит');return}
    if(e.target.classList.contains('tx')){openTx(e.target.dataset.id);return}
    if(e.target.classList.contains('lg-row')){applyCatFilter(e.target.dataset.id);return}
    if(e.target.classList.contains('top-row')){openTx(e.target.dataset.id);return}
  }
  if(drawerOpen&&e.key==='Tab'){
    const f=$$('button,input:not([type=hidden]),select,textarea',drawer).filter(x=>!x.disabled&&x.offsetParent!==null);
    if(!f.length)return;const first=f[0],last=f[f.length-1];
    if(e.shiftKey&&document.activeElement===first){e.preventDefault();last.focus()}
    else if(!e.shiftKey&&document.activeElement===last){e.preventDefault();first.focus()}
    return;
  }
  const tag=(document.activeElement||{}).tagName;
  if(tag==='INPUT'||tag==='TEXTAREA'||tag==='SELECT'||drawerOpen)return;
  if(e.key==='/'){e.preventDefault();$('#fSearch').focus()}
  else if(e.code==='KeyN'&&!e.metaKey&&!e.ctrlKey&&!e.altKey){e.preventDefault();openDrawer(buildTxForm(null),'Новая операция');SFX.click()}
});
function bindDrag(gridSel,cardSel,getOrder,setOrder,renderFn){
  const grid=$(gridSel);let dragId=null,noDrag=false,dropTarget=null;
  grid.addEventListener('pointerdown',e=>{noDrag=!!e.target.closest('button,input')});
  grid.addEventListener('dragstart',e=>{
    const card=e.target.closest(cardSel);
    if(!card||noDrag||LITE){e.preventDefault();return}
    dragId=card.dataset.id;e.dataTransfer.effectAllowed='move';
    try{e.dataTransfer.setData('text/plain',dragId)}catch(err){}
    setTimeout(()=>card.classList.add('dragging'),0);
  });
  grid.addEventListener('dragover',e=>{
    if(!dragId)return;e.preventDefault();e.dataTransfer.dropEffect='move';
    const cards=$$(cardSel+':not(.dragging)',grid);let target=null;
    for(const c of cards){const r=c.getBoundingClientRect();if(e.clientY<r.bottom&&e.clientX<r.left+r.width/2){target=c;break}}
    $$('.drop-hint',grid).forEach(c=>c.classList.remove('drop-hint'));
    if(target){target.classList.add('drop-hint');dropTarget=target.dataset.id}else dropTarget='end';
  });
  grid.addEventListener('drop',e=>{
    e.preventDefault();if(!dragId)return;const id=dragId,tgt=dropTarget;
    flipGrid(gridSel,cardSel,()=>{
      const order=getOrder(),from=order.findIndex(x=>x.id===id);if(from<0)return;
      const[moved]=order.splice(from,1);
      let to=tgt==='end'?order.length:order.findIndex(x=>x.id===tgt);if(to<0)to=order.length;
      order.splice(to,0,moved);setOrder(order);save();
    },renderFn);
    SFX.click();dragId=null;dropTarget=null;
  });
  grid.addEventListener('dragend',()=>{dragId=null;dropTarget=null;$$('.dragging,.drop-hint',grid).forEach(c=>c.classList.remove('dragging','drop-hint'))});
}
/* ── метрики и скролл: без чтения layout на каждом кадре ── */
const navEl=$('#nav'),bgEl=$('#bg'),progEl=$('#progressBar'),mainEl=document.querySelector('main');
const metrics={max:0,navH:70};
let scrollTick=false,lastY=-1,lastMeasure=0;
function measureNav(){
  const h=Math.ceil(navEl.getBoundingClientRect().height);
  if(h&&h!==metrics.navH){metrics.navH=h;document.documentElement.style.setProperty('--nav-h',h+'px')}
}
function measure(){measureNav();metrics.max=Math.max(0,document.documentElement.scrollHeight-innerHeight);lastMeasure=performance.now()}
function onScroll(){
  if(scrollTick)return;scrollTick=true;
  requestAnimationFrame(()=>{
    scrollTick=false;
    const y=window.scrollY||window.pageYOffset||0;
    if(y===lastY)return;lastY=y;
    const now=performance.now();
    if(now-lastMeasure>500){metrics.max=Math.max(0,document.documentElement.scrollHeight-innerHeight);lastMeasure=now}
    progEl.style.transform='scaleX('+(metrics.max>0?clamp(y/metrics.max,0,1):0)+')';
    navEl.classList.toggle('scrolled',y>8);
    if(!LITE&&!reduceMotion)bgEl.style.transform='translate3d(0,'+r1(y*.04)+'px,0)';
  });
}
addEventListener('scroll',onScroll,{passive:true});
let resizeTm=null;
addEventListener('resize',()=>{
  clearTimeout(resizeTm);
  resizeTm=setTimeout(()=>{evalLite();measure();renderArea(false);renderBars(false);lastY=-1;onScroll()},180);
},{passive:true});
addEventListener('orientationchange',()=>setTimeout(()=>{measure();renderArea(false);renderBars(false)},260));
function initObservers(){
  if('IntersectionObserver' in window){
    const ro=new IntersectionObserver(es=>es.forEach(x=>{if(x.isIntersecting){x.target.classList.add('in');ro.unobserve(x.target)}}),{threshold:.06});
    $$('.reveal').forEach(el=>ro.observe(el));
    const links=$$('.nav-links a');
    const so=new IntersectionObserver(es=>es.forEach(x=>{if(x.isIntersecting)links.forEach(l=>{const on=l.getAttribute('href')==='#'+x.target.id;l.classList.toggle('active',on);on?l.setAttribute('aria-current','true'):l.removeAttribute('aria-current')})}),{rootMargin:'-35% 0px -55% 0px'});
    ['overview','budgets','loans','transactions','analytics'].forEach(id=>so.observe(document.getElementById(id)));
  }else $$('.reveal').forEach(el=>el.classList.add('in'));
  if('ResizeObserver' in window){
    new ResizeObserver(()=>measureNav()).observe(navEl);
    let raf=null,lastW={area:0,bars:0};
    const ro=new ResizeObserver(entries=>{
      let need=false;
      for(const en of entries){
        const w=Math.round(en.contentRect.width),key=en.target.id==='areaChart'?'area':'bars';
        if(Math.abs(w-lastW[key])>2){lastW[key]=w;need=true}
      }
      if(!need||raf)return;
      raf=requestAnimationFrame(()=>{raf=null;renderArea(false);renderBars(false);measure()});
    });
    ro.observe($('#areaChart'));ro.observe($('#barsChart'));
    new ResizeObserver(()=>{if(raf)return;raf=requestAnimationFrame(()=>{raf=null;measure()})}).observe(mainEl);
  }
}
addEventListener('pointerdown',function unlock(){if(state.sound)ac();removeEventListener('pointerdown',unlock)},{once:true});

/* ═════ init ═════ */
(function init(){
  evalLite();
  const sb=$('#soundBtn');
  if(!state.sound){sb.innerHTML='<svg class="ic"><use href="#i-sound-off"/></svg>';sb.setAttribute('aria-pressed','false');sb.setAttribute('aria-label','Включить звук');sb.title='Звук выключен'}
  const guideBtn=$('[data-action="install-guide"]');
  if(guideBtn&&matchMedia('(max-width:560px)').matches)guideBtn.innerHTML=icon('phone','ic ic-sm')+'На телефон';
  bindDrag('#budgetGrid','.b-card',()=>expenseCats(),order=>{state.categories=[...order,...state.categories.filter(c=>c.kind==='income')]},renderBudgets);
  bindDrag('#loanGrid','.loan-card',()=>state.loans,order=>{state.loans=order},renderLoans);
  measureNav();
  renderAll(true);initObservers();initPWA();measure();onScroll();
  document.body.classList.add('ready');
  if(new URLSearchParams(location.search).get('action')==='new')setTimeout(()=>openDrawer(buildTxForm(null),'Новая операция'),400);
  if(document.fonts&&document.fonts.ready)document.fonts.ready.then(()=>{measure();renderArea(false);renderBars(false)});
})();
