# excel2
<!doctype html>
<html lang="fa" dir="rtl">
<head>
<meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>نبرد اکسل | مسابقه ۱۰ دقیقه‌ای</title>
<style>
:root{--navy:#102b46;--blue:#1769aa;--green:#159957;--gold:#f2b544;--bg:#edf4fa;--ink:#203247;--muted:#60758a;--line:#d8e3ec}
*{box-sizing:border-box}body{margin:0;background:radial-gradient(circle at 15% 5%,#d9f4e7,transparent 30%),linear-gradient(135deg,#edf4fa,#f8fbff);font-family:Tahoma,Arial,sans-serif;color:var(--ink);line-height:1.8}
header{background:linear-gradient(110deg,#102b46,#1769aa 55%,#159957);color:white;padding:22px 18px 26px;text-align:center}
header h1{margin:0;font-size:clamp(25px,5vw,39px)}header p{margin:4px 0;color:#e3f2ff}
.wrap{max-width:900px;margin:20px auto;padding:0 14px}
.card{background:#fff;border:1px solid var(--line);border-radius:18px;box-shadow:0 12px 35px #17324d12;padding:22px}
.hidden{display:none!important}.stats{display:flex;gap:10px;justify-content:center;flex-wrap:wrap;margin:15px 0}
.stat{background:#f2f7fb;border:1px solid var(--line);border-radius:12px;padding:8px 15px;min-width:110px;text-align:center}
.stat b{display:block;color:var(--navy);font-size:21px}.stat span{font-size:12px;color:var(--muted)}
.btn{border:0;border-radius:11px;padding:11px 20px;font: bold 15px Tahoma;cursor:pointer;background:var(--green);color:white;box-shadow:0 4px 0 #0b7540}
.btn.secondary{background:#eaf1f7;color:var(--navy);box-shadow:none;border:1px solid var(--line)}.btn:disabled{opacity:.5;cursor:not-allowed}
.center{text-align:center}.intro-grid{display:grid;grid-template-columns:repeat(2,1fr);gap:10px;margin:18px 0}
.rule{background:#f7fbff;border:1px solid var(--line);border-radius:12px;padding:12px;font-size:13px}
.topline{display:flex;justify-content:space-between;align-items:center;gap:10px;flex-wrap:wrap}
.timer{font-size:24px;font-weight:bold;color:#0c7042;background:#e6f7ed;border-radius:12px;padding:5px 13px;font-variant-numeric:tabular-nums}
.timer.warn{background:#fff0e8;color:#b43b25}.bar{height:9px;background:#e9eff4;border-radius:20px;overflow:hidden;margin:12px 0 18px}.bar span{display:block;height:100%;width:0;background:linear-gradient(90deg,#1769aa,#159957);transition:.25s}
.tag{font-size:12px;background:#eaf4ff;color:#18527e;padding:4px 10px;border-radius:30px}
.question{font-size:20px;font-weight:bold;color:var(--navy);margin:18px 0}
.options{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.option{background:#fff;border:2px solid #dce5ed;color:var(--ink);padding:12px;border-radius:12px;text-align:right;font:14px Tahoma;cursor:pointer;min-height:57px}
.option:hover{border-color:#65a8d7;background:#f4faff}.option.correct{border-color:#159957;background:#e9f8f0}.option.wrong{border-color:#d45a4c;background:#fff0ee}.option:disabled{cursor:default}
.feedback{margin-top:14px;padding:11px 13px;border-radius:10px;font-size:13px;display:none}.feedback.show{display:block}.feedback.good{background:#e9f8f0;color:#12643a}.feedback.bad{background:#fff0ee;color:#96392e}
.actions{display:flex;justify-content:space-between;gap:10px;margin-top:18px}
.result-score{font-size:48px;color:var(--green);font-weight:bold}.rank{font-size:19px;color:var(--navy);font-weight:bold}
input[type=text]{font:15px Tahoma;padding:11px;border:1px solid var(--line);border-radius:10px;width:min(100%,330px)}
table{border-collapse:collapse;width:100%;margin-top:12px;font-size:13px}td,th{padding:9px;border-bottom:1px solid var(--line);text-align:center}th{background:#f0f6fa}
@media(max-width:600px){.options,.intro-grid{grid-template-columns:1fr}.card{padding:16px}.question{font-size:18px}}
</style>
</head>
<body>
<header><h1>🏆 نبرد اکسل</h1><p>مسابقه سرعتی و مهارتی | پودمان دوم: ساخت بانک داده در صفحه گسترده</p><div>هنرستان ۱۷ شهریور • مدرس: رامین حمیدی</div></header>
<div class="wrap">
<section id="start" class="card center">
<h2>آماده‌ای قهرمان اکسل بشی؟</h2>
<p>در ۱۰ دقیقه به ۲۰ چالش از چهار ویدئوی آموزشی پاسخ بده، امتیاز جمع کن و رکورد خودت رو ثبت کن!</p>
<div class="stats"><div class="stat"><b>۱۰:۰۰</b><span>زمان مسابقه</span></div><div class="stat"><b>۲۰</b><span>چالش</span></div><div class="stat"><b>۱۰۰۰</b><span>حداکثر امتیاز پایه</span></div></div>
<input id="player" type="text" maxlength="24" placeholder="نام و نام خانوادگی خود را وارد کن">
<div class="intro-grid">
<div class="rule"><b>مرحله ۱ | فیلتر و مرتب‌سازی</b><br>Filter، Number Filters، Sort</div>
<div class="rule"><b>مرحله ۲ | سازمان‌دهی</b><br>Freeze Panes، Group</div>
<div class="rule"><b>مرحله ۳ | اعتبارسنجی</b><br>Data Validation، List، پیام‌ها</div>
<div class="rule"><b>مرحله ۴ | گزارش‌گیری</b><br>PivotTable، Max، Min، Refresh، PivotChart</div>
</div>
<p class="small">هر پاسخ درست ۵۰ امتیاز دارد. پاسخ اشتباه امتیازی ندارد. برای هر سؤال فقط یک بار می‌توانی پاسخ بدهی. مسابقه با پایان زمان یا پاسخ به همه سؤال‌ها تمام می‌شود.</p>
<button class="btn" id="startBtn">شروع مسابقه</button>
</section>
<section id="game" class="card hidden">
<div class="topline"><span class="tag" id="round">مرحله ۱ از ۴</span><div class="timer" id="timer">۱۰:۰۰</div></div>
<div class="bar"><span id="progress"></span></div>
<div class="topline"><span id="qnum">سؤال ۱ از ۲۰</span><b>امتیاز: <span id="score">۰</span></b><span>درست پیاپی: <span id="streak">۰</span> 🔥</span></div>
<div class="question" id="question"></div>
<div class="options" id="options"></div>
<div class="feedback" id="feedback"></div>
<div class="actions"><button class="btn secondary" id="quitBtn">پایان مسابقه</button><button class="btn" id="nextBtn" disabled>سؤال بعدی ←</button></div>
</section>
<section id="result" class="card center hidden">
<h2>🏁 مسابقه به پایان رسید!</h2><div class="result-score" id="finalScore">۰</div><div>امتیاز نهایی از ۱۰۰۰</div><p class="rank" id="rank"></p>
<p id="summary"></p>
<div class="stats"><div class="stat"><b id="correctCount">۰</b><span>پاسخ درست</span></div><div class="stat"><b id="wrongCount">۰</b><span>پاسخ نادرست</span></div><div class="stat"><b id="unanswered">۰</b><span>بی‌پاسخ</span></div><div class="stat"><b id="timeUsed">۰۰:۰۰</b><span>زمان استفاده‌شده</span></div></div>
<div class="rule"><b>ثبت نتیجه</b><p id="playerResult"></p><p>از صفحه نتیجه عکس بگیر و برای هنرآموزت بفرست.</p></div>
<div class="actions" style="justify-content:center"><button class="btn" id="againBtn">تلاش دوباره</button><button class="btn secondary" id="reviewBtn">مرور پاسخ‌ها</button></div>
<div id="review" class="hidden" style="text-align:right;margin-top:18px"></div>
</section>
</div>
<script>
const questions=[
{cat:"فیلتر و مرتب‌سازی",q:"برای نمایش فقط هنرجویان پایه دهم، بدون حذف اطلاعات سایر پایه‌ها، از چه ابزاری استفاده می‌کنیم؟",o:["Sort","Filter","Freeze Panes","Group"],a:1,e:"Filter فقط رکوردهای مطابق شرط را نمایش می‌دهد و بقیه را موقتاً پنهان می‌کند."},
{cat:"فیلتر و مرتب‌سازی",q:"برای نمایش نمرات کمتر از ۱۲، کدام معیار Number Filters مناسب است؟",o:["Greater Than","Between","Less Than","Equals"],a:2,e:"Less Than یعنی کوچک‌تر از مقدار تعیین‌شده."},
{cat:"فیلتر و مرتب‌سازی",q:"علامت قیف کنار فلش عنوان ستون چه مفهومی دارد؟",o:["مرتب‌سازی انجام شده","فیلتر روی ستون فعال است","سلول قفل شده","اطلاعات حذف شده‌اند"],a:1,e:"قیف نشان می‌دهد روی آن ستون شرط فیلتر اعمال شده است."},
{cat:"فیلتر و مرتب‌سازی",q:"برای نمایش نمرات بین ۱۵ تا ۲۰ از کدام معیار استفاده می‌کنیم؟",o:["Equals","Does Not Equal","Greater Than","Between"],a:3,e:"Between برای تعیین بازه بین دو مقدار به کار می‌رود."},
{cat:"فیلتر و مرتب‌سازی",q:"برای مرتب‌سازی نام خانوادگی به ترتیب صعودی حروف الفبا کدام گزینه مناسب است؟",o:["Sort Z to A","Sort Largest to Smallest","Sort A to Z","Sort Smallest to Largest"],a:2,e:"A to Z متن را به ترتیب صعودی حروف الفبا مرتب می‌کند."},
{cat:"سازمان‌دهی اطلاعات",q:"برای ثابت نگه داشتن سطر اول هنگام حرکت به پایین جدول از کدام گزینه استفاده می‌کنیم؟",o:["Freeze First Column","Freeze Top Row","Group","Unfreeze Panes"],a:1,e:"Freeze Top Row سطر اول را ثابت نگه می‌دارد."},
{cat:"سازمان‌دهی اطلاعات",q:"برای ثابت نگه داشتن ستون اول هنگام پیمایش افقی کدام گزینه را انتخاب می‌کنیم؟",o:["Freeze First Column","Freeze Top Row","Sort A to Z","Refresh"],a:0,e:"Freeze First Column ستون اول را ثابت نگه می‌دارد."},
{cat:"سازمان‌دهی اطلاعات",q:"برای خارج کردن سطر یا ستون از حالت ثابت‌شده از چه گزینه‌ای استفاده می‌شود؟",o:["Group","Freeze Panes","Unfreeze Panes","Clear Filter"],a:2,e:"Unfreeze Panes حالت ثابت بودن را لغو می‌کند."},
{cat:"سازمان‌دهی اطلاعات",q:"مسیر درست گروه‌بندی سطرها یا ستون‌ها کدام است؟",o:["Insert → Table","Data → Outline → Group","View → Freeze Panes","Home → Sort"],a:1,e:"ابزار Group در زبانه Data و گروه Outline قرار دارد."},
{cat:"سازمان‌دهی اطلاعات",q:"برای جمع کردن و مخفی کردن موقت یک گروه، معمولاً روی کدام علامت کلیک می‌کنیم؟",o:["علامت مثبت (+)","علامت منفی (−)","علامت قیف","علامت ضربدر"],a:1,e:"علامت منفی گروه را جمع می‌کند؛ علامت مثبت آن را دوباره باز می‌کند."},
{cat:"اعتبارسنجی داده‌ها",q:"کاربرد اصلی Data Validation چیست؟",o:["ساخت نمودار","کنترل و محدود کردن داده‌های ورودی","مرتب‌سازی داده‌ها","ثابت کردن عنوان ستون"],a:1,e:"Data Validation برای کنترل صحت و نوع داده‌های ورودی استفاده می‌شود."},
{cat:"اعتبارسنجی داده‌ها",q:"برای ایجاد فهرست کشویی از کدام گزینه در Allow استفاده می‌کنیم؟",o:["Decimal","Whole Number","List","Date"],a:2,e:"List گزینه‌ای برای ساخت فهرست کشویی از مقادیر مجاز است."},
{cat:"اعتبارسنجی داده‌ها",q:"برای نمایش راهنما هنگام انتخاب سلول، از کدام زبانه استفاده می‌شود؟",o:["Settings","Input Message","Error Alert","Review"],a:1,e:"Input Message پیام راهنما را هنگام انتخاب سلول نشان می‌دهد."},
{cat:"اعتبارسنجی داده‌ها",q:"کدام Style ورود داده نامعتبر را متوقف می‌کند؟",o:["Information","Warning","Stop","Custom"],a:2,e:"Stop از ثبت مقدار نامعتبر جلوگیری می‌کند."},
{cat:"اعتبارسنجی داده‌ها",q:"برای مجاز کردن اعداد اعشاری بین صفر تا پنج، کدام تنظیم صحیح است؟",o:["Whole Number / Between 0 and 5","Decimal / Between / Minimum 0 / Maximum 5","List / Between","Date / Between"],a:1,e:"Decimal اعداد اعشاری را می‌پذیرد و Between بازه را مشخص می‌کند."},
{cat:"PivotTable و گزارش‌گیری",q:"PivotTable چه کاربردی دارد؟",o:["حذف رکوردها","سازمان‌دهی و تحلیل داده‌ها و تهیه گزارش","ضبط صدا","تغییر جهت صفحه"],a:1,e:"PivotTable داده‌های اصلی را سازمان‌دهی می‌کند تا گزارش‌های تحلیلی بسازیم."},
{cat:"PivotTable و گزارش‌گیری",q:"برای ایجاد PivotTable از کدام مسیر استفاده می‌کنیم؟",o:["Data → Filter","View → Freeze Panes","Insert → PivotTable","Home → Sort"],a:2,e:"PivotTable از زبانه Insert و گروه Tables ایجاد می‌شود."},
{cat:"PivotTable و گزارش‌گیری",q:"فیلدهایی که محاسبات روی آن‌ها انجام می‌شود در کدام بخش قرار می‌گیرند؟",o:["Rows","Columns","Filters","Values"],a:3,e:"Values محل قرارگیری مقادیری است که محاسبات روی آن‌ها انجام می‌شود."},
{cat:"PivotTable و گزارش‌گیری",q:"برای نمایش کمترین میانگین نمرات از کدام گزینه استفاده می‌کنیم؟",o:["Max","Min","Sum","Count"],a:1,e:"Min کمترین مقدار را نمایش می‌دهد؛ Max برای بیشترین مقدار است."},
{cat:"PivotTable و گزارش‌گیری",q:"پس از تغییر داده‌های جدول اصلی، برای به‌روزرسانی PivotTable چه می‌کنیم؟",o:["Refresh","Sort","Group","Freeze"],a:0,e:"Refresh گزارش PivotTable را بر اساس داده‌های جدید به‌روزرسانی می‌کند."}
];
let order=[],idx=0,score=0,correct=0,wrong=0,streak=0,answered=false,seconds=600,timer=null,player="",startSeconds=600,history=[];
const $=id=>document.getElementById(id);
const fa=n=>String(n).replace(/\d/g,d=>"۰۱۲۳۴۵۶۷۸۹"[d]);
function shuffle(a){let x=a.slice();for(let i=x.length-1;i>0;i--){let j=Math.floor(Math.random()*(i+1));[x[i],x[j]]=[x[j],x[i]]}return x}
function start(){player=$("player").value.trim()||"هنرجوی اکسل";order=shuffle(questions.map((_,i)=>i));idx=0;score=0;correct=0;wrong=0;streak=0;seconds=600;history=[];$("start").classList.add("hidden");$("result").classList.add("hidden");$("game").classList.remove("hidden");render();clearInterval(timer);timer=setInterval(tick,1000)}
function tick(){seconds--;if(seconds<=0){seconds=0;finish()}updateTimer()}
function updateTimer(){let m=Math.floor(seconds/60),s=seconds%60;$("timer").textContent=fa(String(m).padStart(2,"0")+":"+String(s).padStart(2,"0"));$("timer").classList.toggle("warn",seconds<=60)}
function render(){answered=false;let q=questions[order[idx]];$("round").textContent=q.cat;$("qnum").textContent=`سؤال ${fa(idx+1)} از ۲۰`;$("score").textContent=fa(score);$("streak").textContent=fa(streak);$("question").textContent=q.q;$("options").innerHTML="";q.o.forEach((op,i)=>{let b=document.createElement("button");b.className="option";b.textContent=""+["الف","ب","ج","د"][i]+") "+op;b.onclick=()=>choose(i);$("options").appendChild(b)});$("feedback").className="feedback";$("feedback").textContent="";$("nextBtn").disabled=true;$("nextBtn").textContent=idx===19?"دیدن نتیجه":"سؤال بعدی ←";$("progress").style.width=(idx/20*100)+"%";updateTimer()}
function choose(i){if(answered)return;answered=true;let q=questions[order[idx]],ok=i===q.a;let buttons=[...$("options").children];buttons.forEach((b,j)=>{b.disabled=true;if(j===q.a)b.classList.add("correct");if(j===i&&!ok)b.classList.add("wrong")});if(ok){score+=50;correct++;streak++}else{wrong++;streak=0}history.push({q:q.q,chosen:i,answer:q.a,ok,explain:q.e,cat:q.cat});$("score").textContent=fa(score);$("streak").textContent=fa(streak);$("feedback").className="feedback show "+(ok?"good":"bad");$("feedback").textContent=(ok?"آفرین! پاسخ درست است. +۵۰ امتیاز. ":"این پاسخ درست نبود. ")+q.e;$("nextBtn").disabled=false;$("progress").style.width=((idx+1)/20*100)+"%"}
function next(){if(!answered)return;if(idx===19){finish();return}idx++;render()}
function finish(){clearInterval(timer);$("game").classList.add("hidden");$("result").classList.remove("hidden");let unanswered=20-history.length,used=600-seconds;$("finalScore").textContent=fa(score);$("correctCount").textContent=fa(correct);$("wrongCount").textContent=fa(wrong);$("unanswered").textContent=fa(unanswered);$("timeUsed").textContent=fa(String(Math.floor(used/60)).padStart(2,"0")+":"+String(used%60).padStart(2,"0"));let pct=correct/20;if(pct>=.9)$("rank").textContent="🥇 استاد اکسل!";else if(pct>=.75)$("rank").textContent="🥈 قهرمان صفحه‌گسترده!";else if(pct>=.5)$("rank").textContent="🥉 کارشناس در حال پیشرفت!";else $("rank").textContent="💪 تمرین کن و رکوردت را بهتر کن!";$("summary").textContent=`${player}، ${correct} پاسخ درست از ۲۰ سؤال ثبت کردی.`;$("playerResult").textContent=`نام: ${player} | امتیاز: ${score} از ۱۰۰۰ | پاسخ درست: ${correct} | زمان: ${Math.floor(used/60)} دقیقه و ${used%60} ثانیه`}
function review(){let el=$("review");el.classList.toggle("hidden");el.innerHTML="<h3>مرور پاسخ‌ها</h3>"+history.map((h,i)=>`<div class="rule" style="margin:8px 0"><b>${fa(i+1)}. ${h.q}</b><br>پاسخ شما: ${h.chosen<0?"بدون پاسخ":h.chosen>=0?["الف","ب","ج","د"][h.chosen]:""} | پاسخ صحیح: ${["الف","ب","ج","د"][h.answer]}<br><span style="color:${h.ok?"#159957":"#b43b25"}">${h.ok?"درست":"نادرست"}</span> — ${h.explain}</div>`).join("")}
$("startBtn").onclick=start;$("nextBtn").onclick=next;$("quitBtn").onclick=finish;$("againBtn").onclick=()=>{$("start").classList.remove("hidden");$("result").classList.add("hidden")};$("reviewBtn").onclick=review;
</script>
</body></html>
