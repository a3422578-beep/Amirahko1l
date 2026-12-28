<!doctype html>
<html lang="fa" dir="rtl">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>AH DESIGN STUDIO</title>
<style>
:root{--bg:#0b0b0d;--panel:#151518;--panel2:#1d1d21;--gold:#d8b45a;--gold2:#f0d58b;--muted:#aaa;--line:#34343a;--white:#f7f5ef}
*{box-sizing:border-box}body{margin:0;background:var(--bg);color:var(--white);font-family:Tahoma,Arial,sans-serif;line-height:1.8}
header{background:linear-gradient(135deg,#171717,#080808);border-bottom:1px solid #4b3b1b;padding:18px max(5vw,18px);display:flex;align-items:center;justify-content:space-between;gap:12px;position:sticky;top:0;z-index:5}
.brand{font-weight:900;color:var(--gold2);letter-spacing:1px;font-size:21px}.brand small{display:block;color:#aaa;font-size:10px;letter-spacing:2px}
nav{display:flex;gap:8px;flex-wrap:wrap}button,a.btn{border:1px solid var(--line);background:#222;color:var(--white);padding:9px 13px;border-radius:10px;text-decoration:none;cursor:pointer;font:inherit;font-size:13px}button:hover,a.btn:hover{border-color:var(--gold);color:var(--gold2)}.primary{background:var(--gold)!important;color:#15120a!important;border-color:var(--gold)!important;font-weight:bold}
main{max-width:1100px;margin:auto;padding:28px 18px 70px}.hero{padding:42px 28px;border:1px solid #57451e;border-radius:22px;background:radial-gradient(circle at 15% 15%,#40331a 0,#171512 35%,#111113 75%);margin-bottom:24px}
.eyebrow{color:var(--gold);font-size:12px;letter-spacing:2px}.hero h1{font-size:clamp(28px,5vw,48px);line-height:1.35;margin:10px 0}.hero p{color:#c6c2b9;max-width:650px}.actions{display:flex;gap:10px;flex-wrap:wrap;margin-top:22px}
.section{margin:34px 0}.section h2{font-size:22px;margin:0 0 15px}.section h2 span{color:var(--gold)}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(210px,1fr));gap:13px}.card{background:var(--panel);border:1px solid var(--line);border-radius:16px;padding:17px}.card h3{margin:7px 0;color:var(--gold2);font-size:16px}.card p{margin:0;color:#b8b8b8;font-size:13px}.symbol{font-size:24px;color:var(--gold)}
form{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:13px}.field{display:flex;flex-direction:column;gap:6px}.field.full{grid-column:1/-1}label{font-size:13px;color:#ddd}input,select,textarea{width:100%;padding:12px;border-radius:10px;border:1px solid var(--line);background:#0e0e10;color:white;font:inherit;font-size:14px}input:focus,select:focus,textarea:focus{outline:1px solid var(--gold)}textarea{min-height:95px;resize:vertical}.hint{font-size:11px;color:#999}.notice{border:1px dashed #7b622d;background:#211c11;padding:14px;border-radius:12px;color:#ead9ad;font-size:13px}.price{color:var(--gold2);font-weight:bold}.hidden{display:none!important}.portfolio{min-height:130px;display:grid;place-items:center;text-align:center;border:1px dashed #64512b;border-radius:14px;color:#aaa;padding:22px}
.order{border-bottom:1px solid var(--line);padding:13px 0}.order strong{color:var(--gold2)}.status{color:#e8c66f;font-size:12px}.footer{border-top:1px solid var(--line);padding:22px;text-align:center;color:#888;font-size:12px}
@media(max-width:650px){header{align-items:flex-start;flex-direction:column}form{grid-template-columns:1fr}.field.full{grid-column:auto}.hero{padding:28px 19px}}
</style>
</head>
<body>
<header>
 <div class="brand">AH DESIGN STUDIO<small>AH BAGHERPOUR · CREATIVE STUDIO</small></div>
 <nav>
  <button onclick="showSection('home')">خانه</button>
  <button onclick="showSection('services')">خدمات</button>
  <button onclick="showSection('portfolio')">نمونه‌کارها</button>
  <button onclick="showSection('order')">ثبت سفارش</button>
  <button onclick="showSection('admin')">مدیریت</button>
 </nav>
</header>
<main>
<section id="home">
 <div class="hero">
  <div class="eyebrow">DESIGN · BRANDING · ADVERTISING</div>
  <h1>خلاقیت، قدرت تبلیغات</h1>
  <p>برای برندت متفاوت دیده شو. سفارش طراحی بنر، پوستر، محتوای اینستاگرام، هویت بصری و تبلیغات خودرو را آنلاین ثبت کن.</p>
  <div class="actions"><button class="primary" onclick="showSection('order')">ثبت سفارش جدید</button><button onclick="showSection('services')">مشاهده خدمات</button></div>
 </div>
 <div class="grid">
  <div class="card"><div class="symbol">✦</div><h3>طراحی اختصاصی</h3><p>طرح متناسب با نیاز و هویت کسب‌وکار شما</p></div>
  <div class="card"><div class="symbol">◈</div><h3>فرآیند شفاف</h3><p>ثبت جزئیات سفارش و پیگیری وضعیت آن</p></div>
  <div class="card"><div class="symbol">↗</div><h3>ارتباط مستقیم</h3><p>گفت‌وگو از طریق صفحه اینستاگرام</p></div>
 </div>
</section>
<section id="services" class="section hidden">
 <h2>خدمات <span>ما</span></h2>
 <div class="grid" id="serviceGrid"></div>
 <p class="hint">تعرفه هر خدمت هنوز وارد نشده است؛ قیمت نهایی پس از تعیین تعرفه رسمی اعلام می‌شود.</p>
</section>
<section id="portfolio" class="section hidden">
 <h2>گالری <span>نمونه‌کارها</span></h2>
 <div class="portfolio"><div><div class="symbol">▧</div><strong>نمونه‌کارها به‌زودی اضافه می‌شوند</strong><br><span class="hint">در نسخه بعدی می‌توان تصاویر و ویدئوهای پروژه‌ها را اینجا بارگذاری کرد.</span></div></div>
</section>
<section id="order" class="section hidden">
 <h2>فرم ثبت <span>سفارش</span></h2>
 <div class="notice">لطفاً اطلاعات را دقیق وارد کنید. زمان تحویل با شما هماهنگ می‌شود و هزینه تا زمان تعیین تعرفه، قطعی نیست.</div><br>
 <form id="orderForm">
  <div class="field"><label for="customer">نام و نام خانوادگی *</label><input id="customer" required placeholder="نام شما"></div>
  <div class="field"><label for="contact">شماره تماس یا راه ارتباطی *</label><input id="contact" required placeholder="شماره تماس"></div>
  <div class="field"><label for="service">نوع خدمت *</label><select id="service" required></select></div>
  <div class="field"><label for="size">ابعاد / محل انتشار</label><input id="size" placeholder="مثلاً استوری 1080×1920"></div>
  <div class="field full"><label for="brief">متن و توضیحات سفارش *</label><textarea id="brief" required placeholder="متن روی طرح، موضوع، جزئیات و خواسته‌ها..."></textarea></div>
  <div class="field"><label for="colors">رنگ‌بندی دلخواه</label><input id="colors" placeholder="مثلاً مشکی و طلایی"></div>
  <div class="field"><label for="deadline">مهلت تحویل موردنظر</label><input id="deadline" placeholder="مثلاً تا پنجشنبه / توافقی"></div>
  <div class="field"><label for="budget">بودجه پیشنهادی</label><input id="budget" placeholder="مبلغ یا توافقی"></div>
  <div class="field"><label for="files">پیوست عکس یا فایل</label><input id="files" type="file" multiple accept="image/*,.pdf,.psd,.ai,.zip"><span class="hint">در این نمونه اولیه، نام فایل انتخاب‌شده ثبت می‌شود؛ بارگذاری آنلاین نیازمند سرور است.</span></div>
  <div class="field full"><button class="primary" type="submit">ثبت سفارش</button></div>
 </form>
 <div id="confirmation" class="notice hidden"></div>
</section>
<section id="payment" class="section">
 <h2>روش <span>پرداخت</span></h2>
 <div class="card">
  <p>پرداخت به‌صورت کارت‌به‌کارت و پس از هماهنگی مبلغ نهایی انجام می‌شود.</p>
  <p>بانک: <strong>سامان</strong></p>
  <p>شماره کارت: <strong class="price" id="cardNumber">6219 8619 5701 6362</strong></p>
  <button onclick="copyCard()">کپی شماره کارت</button>
  <p class="hint">نام صاحب کارت و تأیید پرداخت در این نسخه نمایش داده نمی‌شود؛ پیش از واریز، مشخصات گیرنده را در بانک بررسی کنید.</p>
 </div>
</section>
<section id="admin" class="section hidden">
 <h2>پنل <span>مدیریت سفارش‌ها</span></h2>
 <div class="notice">این پنل نمایشی و محلی است و فقط سفارش‌های ثبت‌شده در همین مرورگر را نشان می‌دهد. برای استفاده واقعی چنددستگاهی، پنل امن و سرور لازم است.</div>
 <div id="ordersList" class="card" style="margin-top:14px">هنوز سفارشی ثبت نشده است.</div>
 <button onclick="exportOrders()">دریافت خروجی سفارش‌ها (JSON)</button>
 <button onclick="clearOrders()">پاک کردن سفارش‌های این مرورگر</button>
</section>
<section class="section">
 <h2>ارتباط با <span>ما</span></h2>
 <div class="card">
  <p>برای هماهنگی و ارسال پیام، از طریق اینستاگرام اقدام کنید.</p>
  <a class="btn primary" href="https://www.instagram.com/ah-bagherpour/" target="_blank" rel="noopener">ورود به @ah-bagherpour</a>
 </div>
</section>
</main>
<div class="footer">© AH DESIGN STUDIO · طراحی و تبلیغات</div>
<script>
const services=["طراحی بنر","طراحی پوستر","طراحی استوری","طراحی پست اینستاگرام","طراحی لوگو","طراحی کارت ویزیت","طراحی کاور هایلایت","طراحی کاتالوگ و تراکت","تدوین ویدئو و ریلز","طراحی تبلیغات خودرو و سیستم صوتی"];
const icons=["▰","▣","▤","▦","✧","▧","◉","▥","▶","◈"];
const grid=document.getElementById("serviceGrid"),select=document.getElementById("service");
services.forEach((s,i)=>{grid.insertAdjacentHTML("beforeend",`<article class="card"><div class="symbol">${icons[i]}</div><h3>${s}</h3><p>تعرفه: در انتظار تعیین قیمت</p></article>`);select.add(new Option(s,s));});
function showSection(id){document.querySelectorAll("main>section").forEach(s=>s.classList.add("hidden"));document.getElementById(id).classList.remove("hidden");if(id==="admin")renderOrders();window.scrollTo({top:0,behavior:"smooth"});}
function getOrders(){try{return JSON.parse(localStorage.getItem("ah_orders")||"[]")}catch(e){return []}}
document.getElementById("orderForm").addEventListener("submit",e=>{
 e.preventDefault();const files=[...document.getElementById("files").files].map(f=>f.name);
 const order={id:"AH-"+Date.now().toString().slice(-7),date:new Date().toLocaleString("fa-IR"),customer:customer.value,contact:contact.value,service:service.value,size:size.value,brief:brief.value,colors:colors.value,deadline:deadline.value,budget:budget.value,files,status:"ثبت اولیه"};
 const all=getOrders();all.unshift(order);localStorage.setItem("ah_orders",JSON.stringify(all));
 const c=document.getElementById("confirmation");c.classList.remove("hidden");c.innerHTML=`سفارش شما با کد <strong>${order.id}</strong> در همین مرورگر ثبت شد. برای هماهنگی نهایی از اینستاگرام پیام بدهید.`;
 e.target.reset();c.scrollIntoView({behavior:"smooth"});
});
function renderOrders(){const box=document.getElementById("ordersList"),orders=getOrders();if(!orders.length){box.textContent="هنوز سفارشی ثبت نشده است.";return;}box.innerHTML=orders.map(o=>`<div class="order"><strong>${o.id}</strong> · ${o.date}<br>${escapeHtml(o.customer)} — ${escapeHtml(o.service)}<br><span class="status">وضعیت: ${escapeHtml(o.status)}</span><br><small>${escapeHtml(o.brief)}</small></div>`).join("");}
function escapeHtml(s){return String(s||"").replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]));}
function copyCard(){navigator.clipboard?.writeText("6219861957016362").then(()=>alert("شماره کارت کپی شد.")).catch(()=>alert("شماره کارت: 6219861957016362"));}
function exportOrders(){const blob=new Blob([JSON.stringify(getOrders(),null,2)],{type:"application/json"}),a=document.createElement("a");a.href=URL.createObjectURL(blob);a.download="ah-design-orders.json";a.click();URL.revokeObjectURL(a.href);}
function clearOrders(){if(confirm("همه سفارش‌های ذخیره‌شده در این مرورگر پاک شوند؟")){localStorage.removeItem("ah_orders");renderOrders();}}
</script>
</body></html>o
