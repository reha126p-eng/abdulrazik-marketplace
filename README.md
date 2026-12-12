# abdulrazik-marketplace<!doctype html>
<html lang="fa" dir="rtl">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#092b50">
<title>ABDULRAZIK | بازار آنلاین</title>
<style>
:root{--navy:#092b50;--blue:#1266a8;--gold:#e4b64c;--bg:#f3f6fa;--ink:#172536;--muted:#718096;--line:#e6ebf1}
*{box-sizing:border-box}body{margin:0;background:var(--bg);font-family:Tahoma,Arial,sans-serif;color:var(--ink)}
header{background:linear-gradient(120deg,#061b36,#0d4b79);color:#fff;padding:18px max(18px,calc((100% - 1100px)/2));}
.top{display:flex;align-items:center;justify-content:space-between;gap:12px;flex-wrap:wrap}.brand{font-size:23px;font-weight:900;letter-spacing:.5px}.brand span{color:var(--gold)}.tag{font-size:12px;color:#d7e8f7}
nav{display:flex;gap:8px;flex-wrap:wrap;margin-top:18px}nav button,.btn{border:0;border-radius:10px;padding:11px 15px;background:#fff;color:var(--navy);font-weight:700;cursor:pointer}nav button.active,.btn.primary{background:var(--gold);color:#172536}
main{max-width:1100px;margin:22px auto;padding:0 16px}.hero{background:#fff;border-radius:18px;padding:22px;box-shadow:0 5px 22px #102d4a0c}.hero h1{margin:0 0 8px;font-size:24px}.hero p{color:var(--muted);margin:0 0 18px;line-height:1.8}
.search{display:flex;gap:8px;flex-wrap:wrap}.search input{flex:1;min-width:180px}.field,input,select,textarea{width:100%;padding:12px;border:1px solid var(--line);border-radius:10px;background:#fff;font:inherit;color:var(--ink)}.search input{width:auto}
.section-head{display:flex;align-items:center;justify-content:space-between;margin:24px 2px 12px}.section-head h2{font-size:18px;margin:0}.muted{color:var(--muted);font-size:12px}
.categories{display:grid;grid-template-columns:repeat(4,1fr);gap:10px}.cat{background:#fff;border:1px solid var(--line);border-radius:13px;padding:16px;text-align:center;font-weight:700}
.service-grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:14px}
.discount-grid{grid-template-columns:repeat(3,minmax(0,1fr))}
.service-card{background:#fff;border:1px solid var(--line);border-radius:18px;padding:12px 8px;display:flex;flex-direction:column;align-items:center;gap:8px;font:inherit;cursor:pointer;box-shadow:0 4px 14px #092b5010;color:var(--ink)}
.service-card b{font-size:14px}.service-card small{color:var(--muted);font-size:12px}
.service-icon{width:100%;max-width:132px;aspect-ratio:1;border-radius:24px;display:grid;place-items:center;font-size:48px;color:white;background:linear-gradient(145deg,#031b3a,#0879b5);box-shadow:inset 0 0 0 3px #20d5ff,0 5px 15px #092b5030}
.af-net{background:linear-gradient(145deg,#001b3e,#006d9c)}.af-credit{background:linear-gradient(145deg,#001b3e,#00a875)}
.ir-net{background:linear-gradient(145deg,#003d77,#00a86b)}.ir-charge{background:linear-gradient(145deg,#075b37,#b51f37)}
.pubg{background:linear-gradient(145deg,#152c52,#bd8a16)}.imo{background:linear-gradient(145deg,#0877d5,#6b35d2)}.mtn{background:linear-gradient(145deg,#f5ce20,#e87513);color:#14243b}
.panel{display:none;background:#fff;border-radius:18px;padding:20px;box-shadow:0 5px 22px #102d4a0c}.panel.show{display:block}.dashboard-grid{display:grid;grid-template-columns:repeat(2,1fr);gap:10px;margin-top:15px}.dash-item{padding:15px;border:1px solid var(--line);border-radius:12px;background:#fff;text-align:right;cursor:pointer;font:inherit}.dash-item b{display:block;margin-bottom:5px}.form-grid{display:grid;grid-template-columns:repeat(2,1fr);gap:12px}.form-grid .wide{grid-column:1/-1}.notice{background:#fff8e7;border:1px solid #f2dfaa;border-radius:12px;padding:12px;color:#70551b;line-height:1.8;font-size:13px}
footer{text-align:center;padding:28px;color:var(--muted);font-size:12px}

.wallet-actions{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:12px;margin:14px 0 18px}
.wallet-action{display:flex;align-items:center;justify-content:space-between;gap:10px;background:#fff;border:1px solid var(--line);border-radius:18px;padding:18px 16px;font:inherit;font-weight:800;cursor:pointer;box-shadow:0 3px 12px #092b5010}
.wallet-action .wa-icon{font-size:28px;color:#4265a7}
.wallet-card{background:#fff;border:1px solid var(--line);border-radius:20px;padding:18px;margin:14px 0;box-shadow:0 4px 16px #092b500c}
.level-strip{background:#e5ebf1;border-radius:16px;padding:13px;display:flex;justify-content:space-between;gap:8px;color:#53677b;font-size:13px;margin-bottom:14px}
.balance-row{display:flex;justify-content:space-between;align-items:center;gap:12px;padding:14px 0;border-bottom:1px solid var(--line)}
.balance-row:last-child{border-bottom:0}.balance-label{font-weight:700}.balance-value{font-weight:800;text-align:left}
.balance-value.blue{color:#4168b0}.balance-value.green{color:#07836d}.balance-value.red{color:#c53030}
.wallet-title{display:flex;align-items:center;justify-content:space-between;gap:10px;margin-bottom:8px}
.wallet-title h2{font-size:18px;margin:0}
.transaction-list{display:grid;gap:8px}.transaction{display:flex;justify-content:space-between;gap:12px;border-bottom:1px solid var(--line);padding:12px 0;font-size:13px}
.modal-form{display:grid;gap:12px;margin-top:12px}.modal-form label{font-size:13px;font-weight:700;display:block;margin-bottom:6px}
.stat-grid{display:grid;grid-template-columns:repeat(2,1fr);gap:10px}
.stat{background:#f6f8fb;border-radius:13px;padding:13px}.stat strong{display:block;font-size:18px;margin-top:7px}

.internet-flow{background:#fff;border:1px solid var(--line);border-radius:18px;padding:18px;margin-top:12px}
.operator-grid{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:10px;margin:14px 0}
.operator-choice{border:2px solid var(--line);border-radius:13px;background:#fff;padding:12px 6px;text-align:center;font:inherit;cursor:pointer;font-weight:700}
.operator-choice.selected{border-color:#4265b5;background:#edf2ff;color:#3157a8}
.operator-logo{width:54px;height:42px;border-radius:10px;margin:0 auto 7px;display:grid;place-items:center;font-size:13px;font-weight:900;background:#f0f3f8;color:#24466b}
.operator-choice small{display:block;color:var(--muted);font-size:11px;margin-top:4px}
.package-tabs{display:flex;gap:7px;overflow-x:auto;padding:6px 0 12px}
.package-tab{white-space:nowrap;border:1px solid #9aaccb;background:#fff;color:#4265a7;border-radius:22px;padding:10px 15px;font:inherit;cursor:pointer}
.package-tab.active{background:#4265b5;color:white;border-color:#4265b5}
.package-list{display:grid;gap:12px;margin-top:8px}
.package-card{border:1px solid var(--line);border-radius:17px;padding:16px;background:#fff;box-shadow:0 4px 14px #092b5010}
.package-head{display:flex;justify-content:space-between;align-items:center;gap:10px;margin-bottom:12px}
.package-head b{font-size:16px}
.package-prices{display:grid;gap:8px}
.package-price{display:flex;justify-content:space-between;gap:10px;font-size:14px}
.package-price.buy{color:#c6535a}.package-price.sell{color:#159b68;font-weight:800}
.package-buy{width:100%;margin-top:14px;background:#4265b5;color:#fff;border:0;border-radius:12px;padding:13px;font:inherit;font-weight:800;cursor:pointer}
.flow-back{border:0;background:transparent;color:#4265b5;font:inherit;font-weight:700;cursor:pointer;padding:6px 0}
.flow-hint{background:#fff8e7;border:1px solid #f2dfaa;color:#70551b;border-radius:12px;padding:12px;font-size:12px;line-height:1.8;margin-top:14px}
@media(max-width:650px){.categories{grid-template-columns:repeat(2,1fr)}.service-grid{gap:10px}.discount-grid{grid-template-columns:repeat(3,minmax(0,1fr))}.service-icon{font-size:34px;border-radius:18px}.service-card{padding:9px 5px}.service-card b{font-size:12px}.service-card small{font-size:10px}.dashboard-grid,.form-grid{grid-template-columns:1fr}.form-grid .wide{grid-column:auto}.hero h1{font-size:20px}}
</style>
</head>
<body>
<header>
 <div class="top"><div><div class="brand">ABDULRAZIK<span>.</span></div><div class="tag">بازار آنلاین خرید و فروش</div></div><button class="btn" onclick="showPanel('account')">حساب کاربری</button></div>
 <nav>
  <button class="active" onclick="showPanel('home',this)">صفحه اصلی</button>
  <button onclick="showPanel('post',this)">ثبت آگهی</button>
  <button onclick="showPanel('account',this)">پنل من</button>
 </nav>
</header>
<main>
<section id="home" class="panel show">
 <div class="hero"><h1>به ABDULRAZIK خوش آمدید</h1><p>کالای مورد نظرت را پیدا کن یا آگهی فروش خودت را ثبت کن.</p>
  <div class="search"><input id="search" placeholder="جست‌وجوی کالا، مثلاً موبایل..." oninput="filterProducts()"><select id="currency" onchange="renderProducts()"><option value="تومان">تومان</option><option value="دلار">دلار</option></select><button class="btn primary" onclick="filterProducts()">جست‌وجو</button></div>
 </div>
 
 <div class="wallet-actions">
  <button class="wallet-action" onclick="openWallet('balance')"><span>مشاهده کیف پول</span><span class="wa-icon">▣</span></button>
  <button class="wallet-action" onclick="openWallet('receipts')"><span>فیش‌ها</span><span class="wa-icon">▤</span></button>
  <button class="wallet-action" onclick="openWallet('transfer')"><span>انتقال</span><span class="wa-icon">⇄</span></button>
  <button class="wallet-action" onclick="openWallet('accounting')"><span>حسابداری شخصی</span><span class="wa-icon">▦</span></button>
 </div>
 <div class="wallet-card">
  <div class="level-strip"><span>✦ سطح کاربری شما</span><b>نقره‌ای</b></div>
  <div class="balance-row"><span class="balance-label">واحد پولی</span><select id="homeCurrency" style="width:auto;min-width:120px" onchange="syncCurrency(this.value)"><option value="تومان">🇮🇷 تومان</option><option value="دلار">🇺🇸 دلار</option></select></div>
  <div class="balance-row"><span class="balance-label">کیف پول من</span><span class="balance-value" id="homeBalance">۰ تومان</span></div>
  <div class="balance-row"><span class="balance-label">فروش کل</span><span class="balance-value blue" id="homeSales">۰ تومان</span></div>
  <div class="balance-row"><span class="balance-label">فروش امروز</span><span class="balance-value green" id="homeToday">۰ تومان</span></div>
  <div class="balance-row"><span class="balance-label">بدهی</span><span class="balance-value red" id="homeDebt">۰ تومان</span></div>
 </div>
<div class="section-head"><h2>اپراتور افغانستان</h2><span class="muted">خدمات سیم‌کارت</span></div>
 <div class="service-grid">
  <button class="service-card" onclick="openAfghanInternet()"><div class="service-icon af-net">📶</div><b>بسته اینترنت</b><small>افغانستان</small></button>
  <button class="service-card" onclick="serviceOrder('کریدیت کارت افغانستان')"><div class="service-icon af-credit">💳</div><b>کریدیت کارت</b><small>افغانستان</small></button>
 </div>
 <div class="section-head"><h2>اپراتور ایران</h2><span class="muted">خدمات سیم‌کارت</span></div>
 <div class="service-grid">
  <button class="service-card" onclick="serviceOrder('بسته اینترنت ایران')"><div class="service-icon ir-net">📡</div><b>بسته اینترنت</b><small>ایران</small></button>
  <button class="service-card" onclick="serviceOrder('شارژ ایران')"><div class="service-icon ir-charge">🇮🇷</div><b>شارژ ایران</b><small>ایران</small></button>
 </div>
 <div class="section-head"><h2>🎁 بسته‌های تخفیفی</h2><span class="muted">خرید خدمات دیجیتال</span></div>
 <div class="service-grid discount-grid">
  <button class="service-card" onclick="serviceOrder('بسته یوسی PUBG')"><div class="service-icon pubg">🎮</div><b>یوسی پابجی</b><small>PUBG Mobile</small></button>
  <button class="service-card" onclick="serviceOrder('بسته ویژه IMO')"><div class="service-icon imo">💬</div><b>بسته ویژه ایمو</b><small>IMO</small></button>
  <button class="service-card" onclick="serviceOrder('بسته تخفیف MTN / ATOMA')"><div class="service-icon mtn">📱</div><b>تخفیف MTN / ATOMA</b><small>بسته‌های ویژه</small></button>
 </div>
 <div class="notice" style="margin-top:18px">برای ثبت سفارش، یکی از خدمات بالا را انتخاب کنید. قیمت و موجودی هر بسته پس از راه‌اندازی پنل مدیریت نمایش داده می‌شود.</div>
</section>

<section id="afghanInternet" class="panel">
 <button class="flow-back" onclick="showPanel('home')">‹ بازگشت به صفحه اصلی</button>
 <h2>بسته اینترنت افغانستان</h2>
 <p class="muted">شماره افغانستان و اپراتور سیم‌کارت را انتخاب کنید.</p>
 <div class="internet-flow">
  <form id="afghanNumberForm">
   <label>شماره تلفن افغانستان</label>
   <input id="afghanPhone" inputmode="tel" autocomplete="tel" placeholder="مثلاً 07XXXXXXXX یا +937XXXXXXXX" required>
   <label style="display:block;margin-top:14px">اپراتور سیم‌کارت</label>
   <div class="operator-grid">
    <button type="button" class="operator-choice" data-operator="روشن" onclick="chooseOperator(this)"><span class="operator-logo">ROSHAN</span>روشن</button>
    <button type="button" class="operator-choice" data-operator="سلام" onclick="chooseOperator(this)"><span class="operator-logo">salaam</span>سلام</button>
    <button type="button" class="operator-choice" data-operator="اتصالات" onclick="chooseOperator(this)"><span class="operator-logo">etisalat</span>اتصالات</button>
    <button type="button" class="operator-choice" data-operator="افغان بیسیم" onclick="chooseOperator(this)"><span class="operator-logo">AWCC</span>افغان بیسیم</button>
    <button type="button" class="operator-choice" data-operator="MTN" onclick="chooseOperator(this)"><span class="operator-logo">MTN</span>MTN</button>
    <button type="button" class="operator-choice" data-operator="ATOMA" onclick="chooseOperator(this)"><span class="operator-logo">ATOMA</span>ATOMA</button>
   </div>
   <button class="btn primary" type="submit" style="width:100%">مشاهده بسته‌های اینترنت</button>
  </form>
 </div>
 <div id="afghanPackagesArea" style="display:none">
  <div class="section-head"><h3 id="afghanPackageHeading">بسته‌های اینترنت</h3><span class="muted" id="selectedAfghanPhone"></span></div>
  <div class="package-tabs" id="afghanPackageTabs">
   <button type="button" class="package-tab active" data-kind="همه" onclick="selectPackageKind(this)">همه</button>
   <button type="button" class="package-tab" data-kind="روزانه" onclick="selectPackageKind(this)">روزانه</button>
   <button type="button" class="package-tab" data-kind="هفتگی" onclick="selectPackageKind(this)">هفتگی</button>
   <button type="button" class="package-tab" data-kind="ماهانه" onclick="selectPackageKind(this)">ماهانه</button>
   <button type="button" class="package-tab" data-kind="شبانه" onclick="selectPackageKind(this)">شبانه</button>
   <button type="button" class="package-tab" data-kind="اجتماعی" onclick="selectPackageKind(this)">اجتماعی</button>
  </div>
  <div id="afghanPackageList" class="package-list"></div>
 </div>
 <div class="flow-hint">قیمت‌های اولیه این صفحه نمونه و بر اساس اعداد قابل مشاهده در تصویر شما هستند؛ تا زمان تأیید تعرفه رسمی اپراتور و اتصال به تأمین‌کننده، خرید واقعی انجام نمی‌شود.</div>
</section>

<section id="post" class="panel">
 <h2>ثبت آگهی جدید</h2><p class="muted">اطلاعات کالایی را که می‌خواهید بفروشید وارد کنید.</p>
 <form id="postForm" class="form-grid">
  <div><label>عنوان کالا یا خدمت</label><input id="title" required placeholder="مثلاً بسته اینترنت ایران"></div>
  <div><label>دسته‌بندی</label><select id="category"><option>موبایل</option><option>خودرو</option><option>خانه و زندگی</option><option>کامپیوتر</option><option>سایر</option></select></div>
  <div><label>قیمت</label><input id="price" type="number" min="0" required placeholder="قیمت"></div>
  <div><label>واحد پول</label><select id="postCurrency"><option>تومان</option><option>دلار</option></select></div>
  <div class="wide"><label>توضیحات</label><textarea id="description" rows="3" placeholder="توضیحات کالا"></textarea></div>
  <div class="wide"><button class="btn primary" type="submit">ثبت آگهی در این پیش‌نمایش</button></div>
 </form>
 <p class="notice">در این نسخه، آگهی فقط در همین مرورگر ذخیره می‌شود. خدمات اینترنت، شارژ و بسته‌های تخفیفی در صفحه اصلی به‌صورت دسته‌بندی نمایش داده می‌شوند؛ ثبت سفارش و پرداخت واقعی در مرحله اتصال به سرور فعال خواهد شد.</p>
</section>

<section id="wallet" class="panel">
 <div class="wallet-title"><h2 id="walletPageTitle">کیف پول من</h2><button class="btn" onclick="showPanel('home')">بازگشت</button></div>
 <div class="wallet-card">
  <div class="level-strip"><span>✦ سطح کاربری شما</span><b>نقره‌ای</b></div>
  <div class="balance-row"><span class="balance-label">موجودی کیف پول</span><span class="balance-value" id="walletBalance">۰ تومان</span></div>
  <div class="balance-row"><span class="balance-label">واحد پولی</span><select id="walletCurrency" style="width:auto;min-width:120px" onchange="syncCurrency(this.value)"><option value="تومان">تومان</option><option value="دلار">دلار</option></select></div>
 </div>
 <div id="walletView"></div>
 <p class="notice">مهم: موجودی، فیش و انتقال در این نسخه آزمایشی و محلی هستند و پول واقعی جابه‌جا نمی‌شود. برای فعال‌سازی واقعی باید سرور امن، احراز هویت، ثبت تراکنش و اتصال به درگاه/ارائه‌دهنده پرداخت مجاز راه‌اندازی شود.</p>
</section>
<section id="account" class="panel">
 <h2>پنل کاربری ABDULRAZIK</h2><p class="muted">مدیریت حساب و فعالیت‌های شما</p>
 <div class="dashboard-grid">
  <button class="dash-item"><b>👤 پروفایل من</b><span class="muted">اطلاعات حساب کاربری</span></button>
  <button class="dash-item"><b>📦 آگهی‌های من</b><span class="muted">مدیریت آگهی‌های ثبت‌شده</span></button>
  <button class="dash-item"><b>🛒 سفارش‌ها</b><span class="muted">پیگیری خریدها</span></button>
  <button class="dash-item"><b>💳 کارت‌های بانکی من</b><span class="muted">درگاه پرداخت در مراحل بعد</span></button>
  <button class="dash-item"><b>👥 مشتریان</b><span class="muted">مدیریت خریداران</span></button>
  <button class="dash-item"><b>🤝 معرفی دوستان</b><span class="muted">دعوت از دوستان</span></button>
  <button class="dash-item"><b>🔐 امنیت حساب</b><span class="muted">تنظیمات امنیتی</span></button>
  <button class="dash-item"><b>🎧 پشتیبانی</b><span class="muted">ارتباط با پشتیبانی</span></button>
 </div>
 <p class="notice" style="margin-top:16px">این پنل فعلاً نمایشی است؛ ورود امن، سطح دسترسی مدیر و پرداخت واقعی هنوز فعال نشده‌اند.</p>
</section>
</main>
<footer>© ABDULRAZIK — بازار آنلاین خرید و فروش</footer>
<script>
let items=[
 {title:"گوشی هوشمند",category:"موبایل",price:12500000,currency:"تومان",desc:"نمونه آگهی"},
 {title:"لپ‌تاپ",category:"کامپیوتر",price:350,currency:"دلار",desc:"نمونه آگهی"},
 {title:"میز و صندلی",category:"خانه و زندگی",price:4200000,currency:"تومان",desc:"نمونه آگهی"}
];
try{items=items.concat(JSON.parse(localStorage.getItem("ab_market_items")||"[]"))}catch(e){}
function showPanel(id,btn){document.querySelectorAll(".panel").forEach(x=>x.classList.remove("show"));document.getElementById(id).classList.add("show");document.querySelectorAll("nav button").forEach(x=>x.classList.remove("active"));if(btn)btn.classList.add("active");window.scrollTo(0,0)}

let walletCurrency="تومان";
let walletData={balance:{تومان:0,دلار:0},sales:{تومان:0,دلار:0},today:{تومان:0,دلار:0},debt:{تومان:0,دلار:0},transactions:[]};
try{const saved=JSON.parse(localStorage.getItem("ab_market_wallet")||"null");if(saved)walletData=saved}catch(e){}
function faNum(n){return Number(n||0).toLocaleString("fa-IR")}
function money(n,c){return faNum(n)+" "+c}
function saveWallet(){localStorage.setItem("ab_market_wallet",JSON.stringify(walletData));updateWalletSummary()}
function updateWalletSummary(){
 const c=walletCurrency;
 const map={homeBalance:walletData.balance[c],homeSales:walletData.sales[c],homeToday:walletData.today[c],homeDebt:walletData.debt[c],walletBalance:walletData.balance[c]};
 Object.entries(map).forEach(([id,v])=>{let el=document.getElementById(id);if(el)el.textContent=money(v,c)});
 const hc=document.getElementById("homeCurrency"),wc=document.getElementById("walletCurrency");
 if(hc)hc.value=c;if(wc)wc.value=c;
}
function syncCurrency(c){walletCurrency=c;updateWalletSummary();const v=document.getElementById("walletView");if(v&&document.getElementById("wallet").classList.contains("show"))renderWalletView(window.walletMode||"balance")}
function openWallet(mode){window.walletMode=mode;showPanel("wallet");renderWalletView(mode)}
function renderWalletView(mode){
 window.walletMode=mode;
 const title={balance:"مشاهده کیف پول",receipts:"فیش‌ها",transfer:"انتقال",accounting:"حسابداری شخصی"}[mode]||"کیف پول";
 document.getElementById("walletPageTitle").textContent=title;
 const root=document.getElementById("walletView");const c=walletCurrency;
 if(mode==="balance"){
  root.innerHTML=`<div class="wallet-card"><h3>خلاصه موجودی</h3><div class="stat-grid"><div class="stat">فروش کل<strong>${money(walletData.sales[c],c)}</strong></div><div class="stat">فروش امروز<strong>${money(walletData.today[c],c)}</strong></div><div class="stat">بدهی<strong>${money(walletData.debt[c],c)}</strong></div><div class="stat">موجودی<strong>${money(walletData.balance[c],c)}</strong></div></div></div><button class="btn primary" onclick="renderWalletView('receipts')">مشاهده فیش‌ها</button>`;
 }else if(mode==="receipts"){
  let rows=walletData.transactions.filter(t=>t.currency===c);
  root.innerHTML=`<div class="wallet-card"><h3>فیش‌های ${c}</h3><div class="transaction-list">${rows.length?rows.slice().reverse().map(t=>`<div class="transaction"><span>${safe(t.note)}<br><small class="muted">${safe(t.date)}</small></span><b>${money(t.amount,c)}</b></div>`).join(""):'<p class="muted">هنوز فیشی ثبت نشده است.</p>'}</div></div>`;
 }else if(mode==="transfer"){
  root.innerHTML=`<div class="wallet-card"><h3>فرم انتقال آزمایشی</h3><form class="modal-form" onsubmit="demoTransfer(event)"><div><label>شماره حساب یا شناسه گیرنده</label><input id="transferTo" required placeholder="شماره یا شناسه"></div><div><label>مبلغ (${c})</label><input id="transferAmount" type="number" min="1" required></div><div><label>توضیحات</label><input id="transferNote" placeholder="اختیاری"></div><button class="btn primary">ثبت انتقال آزمایشی</button></form></div>`;
 }else{
  root.innerHTML=`<div class="wallet-card"><h3>حسابداری شخصی</h3><div class="stat-grid"><div class="stat">درآمد / فروش<strong>${money(walletData.sales[c],c)}</strong></div><div class="stat">موجودی کیف پول<strong>${money(walletData.balance[c],c)}</strong></div><div class="stat">بدهی<strong>${money(walletData.debt[c],c)}</strong></div><div class="stat">تعداد تراکنش<strong>${faNum(walletData.transactions.filter(t=>t.currency===c).length)}</strong></div></div><p class="muted">گزارش‌ها در این نسخه فقط بر اساس اطلاعات آزمایشی ذخیره‌شده در همین مرورگر است.</p></div>`;
 }
}
function demoTransfer(e){
 e.preventDefault();const amount=Number(document.getElementById("transferAmount").value);const to=document.getElementById("transferTo").value.trim();const note=document.getElementById("transferNote").value.trim();
 if(amount<=0){alert("مبلغ معتبر وارد کنید.");return}
 if(amount>walletData.balance[walletCurrency]){alert("موجودی آزمایشی کافی نیست. این انتقال انجام نشد.");return}
 walletData.balance[walletCurrency]-=amount;walletData.transactions.push({currency:walletCurrency,amount:-amount,note:"انتقال آزمایشی به "+to+(note?" - "+note:""),date:new Date().toLocaleString("fa-IR")});saveWallet();renderWalletView("receipts");alert("انتقال فقط در پیش‌نمایش ثبت شد؛ پول واقعی جابه‌جا نشده است.");
}

let selectedAfghanOperator="";
let selectedAfghanPhone="";
let selectedAfghanKind="همه";
const afghanPackages=[
 {id:"r1",operator:"روشن",name:"۱ جی‌بی اینترنت ماهانه",kind:"ماهانه",buy:441596,sell:449928},
 {id:"r2",operator:"روشن",name:"۲ جی‌بی اینترنت ماهانه",kind:"ماهانه",buy:883192,sell:899856},
 {id:"r3",operator:"روشن",name:"۱.۲ جی‌بی اینترنت ماهانه",kind:"ماهانه",buy:512418,sell:520750},
 {id:"r4",operator:"روشن",name:"۶ جی‌بی اینترنت ماهانه",kind:"ماهانه",buy:1716392,sell:1728890}
];
function openAfghanInternet(){
 selectedAfghanOperator="";selectedAfghanPhone="";
 document.querySelectorAll(".operator-choice").forEach(b=>b.classList.remove("selected"));
 document.getElementById("afghanPhone").value="";
 document.getElementById("afghanPackagesArea").style.display="none";
 showPanel("afghanInternet");
}
function chooseOperator(btn){
 selectedAfghanOperator=btn.dataset.operator;
 document.querySelectorAll(".operator-choice").forEach(b=>b.classList.toggle("selected",b===btn));
}
function normalizeAfghanPhone(raw){
 let n=String(raw||"").replace(/[\s()-]/g,"");
 if(n.startsWith("+93"))n="0"+n.slice(3);
 else if(n.startsWith("0093"))n="0"+n.slice(4);
 else if(n.startsWith("93")&&n.length===11)n="0"+n.slice(2);
 return n;
}
document.getElementById("afghanNumberForm").addEventListener("submit",e=>{
 e.preventDefault();
 const raw=document.getElementById("afghanPhone").value;
 const phone=normalizeAfghanPhone(raw);
 if(!/^07\d{8}$/.test(phone)){
  alert("شماره افغانستان را به شکل 07XXXXXXXX وارد کنید.");
  return;
 }
 if(!selectedAfghanOperator){
  alert("لطفاً اپراتور سیم‌کارت را انتخاب کنید.");
  return;
 }
 selectedAfghanPhone=phone;
 document.getElementById("selectedAfghanPhone").textContent=selectedAfghanOperator+" | "+phone;
 document.getElementById("afghanPackagesArea").style.display="block";
 selectedAfghanKind="همه";
 document.querySelectorAll(".package-tab").forEach(b=>b.classList.toggle("active",b.dataset.kind==="همه"));
 renderAfghanPackages();
});
function selectPackageKind(btn){
 selectedAfghanKind=btn.dataset.kind;
 document.querySelectorAll(".package-tab").forEach(b=>b.classList.toggle("active",b===btn));
 renderAfghanPackages();
}
function renderAfghanPackages(){
 const list=document.getElementById("afghanPackageList");
 const found=afghanPackages.filter(p=>p.operator===selectedAfghanOperator&&(selectedAfghanKind==="همه"||p.kind===selectedAfghanKind));
 document.getElementById("afghanPackageHeading").textContent="بسته‌های "+selectedAfghanOperator;
 if(!found.length){
  list.innerHTML='<div class="notice">برای این اپراتور و این نوع بسته هنوز تعرفه‌ای وارد نشده است. بسته‌های موجود را از بخش «همه» بررسی کنید یا بعداً پس از ثبت تعرفه‌ها دوباره مراجعه کنید.</div>';
  return;
 }
 list.innerHTML=found.map(p=>`<article class="package-card">
  <div class="package-head"><b>${safe(p.name)}</b><span class="badge">${safe(p.kind)}</span></div>
  <div class="package-prices">
   <div class="package-price buy"><span>قیمت خرید</span><strong>${faNum(p.buy)} تومان</strong></div>
   <div class="package-price sell"><span>قیمت فروش</span><strong>${faNum(p.sell)} تومان</strong></div>
  </div>
  <button class="package-buy" onclick="requestAfghanPackage('${p.id}')">انتخاب و ثبت سفارش</button>
 </article>`).join("");
}
function requestAfghanPackage(id){
 const p=afghanPackages.find(x=>x.id===id);if(!p)return;
 const ok=confirm("تأیید سفارش آزمایشی؟\\nاپراتور: "+selectedAfghanOperator+"\\nشماره: "+selectedAfghanPhone+"\\nبسته: "+p.name+"\\nقیمت فروش: "+faNum(p.sell)+" تومان\\n\\nاین سفارش هنوز به اپراتور متصل نیست و خرید واقعی انجام نمی‌شود.");
 if(!ok)return;
 let orders=[];try{orders=JSON.parse(localStorage.getItem("ab_market_orders")||"[]")}catch(e){}
 orders.push({service:"بسته اینترنت افغانستان",operator:selectedAfghanOperator,phone:selectedAfghanPhone,package:p.name,price:p.sell,currency:"تومان",status:"درخواست آزمایشی",date:new Date().toLocaleString("fa-IR")});
 localStorage.setItem("ab_market_orders",JSON.stringify(orders));
 alert("درخواست آزمایشی در همین مرورگر ثبت شد. برای فعال شدن خرید واقعی باید API تأمین‌کننده بسته اینترنت متصل شود.");
}

function renderProducts(){}
function filterProducts(){
 let q=(document.getElementById("search").value||"").trim();
 let cards=[...document.querySelectorAll(".service-card")];
 cards.forEach(c=>c.style.display=(!q||c.innerText.includes(q))?"flex":"none");
}
function serviceOrder(service){
 const phone=prompt("شماره موبایل یا شناسه دریافت‌کننده را وارد کنید:");
 if(phone===null)return;
 if(!phone.trim()){alert("لطفاً شماره یا شناسه را وارد کنید.");return;}
 const detail=prompt("توضیح یا مقدار بسته را وارد کنید (اختیاری):")||"";
 alert("درخواست شما در پیش‌نمایش ثبت شد.\\nخدمت: "+service+"\\nشماره: "+phone+"\\nتوضیح: "+detail+"\\n\\nبرای سفارش واقعی، باید پنل سفارش و پرداخت امن راه‌اندازی شود.");
}
function safe(s){return String(s).replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]))}
document.getElementById("postForm").addEventListener("submit",e=>{e.preventDefault();let x={title:document.getElementById("title").value,category:document.getElementById("category").value,price:Number(document.getElementById("price").value),currency:document.getElementById("postCurrency").value,desc:document.getElementById("description").value};items.push(x);localStorage.setItem("ab_market_items",JSON.stringify(items.slice(3)));e.target.reset();alert("آگهی در پیش‌نمایش این دستگاه ثبت شد.");showPanel("home");renderProducts()});
renderProducts();updateWalletSummary();
</script>
</body></html>
