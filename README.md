# moaaz-apps
My Apps Download Store

<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#ffffff">
<title>Moaaz Software | برامج إدارة المحلات</title>
<meta name="description" content="برامج متخصصة لإدارة الماركت والعطارة ومحلات الفراخ.">
<style>
:root {
  --blue:#174b85;
  --blue2:#2563a8;
  --green:#16a477;
  --ink:#172b45;
  --muted:#718096;
  --bg:#f5f8fc;
  --white:#fff;
  --border:#e5ebf2;
}
*{box-sizing:border-box}
html{scroll-behavior:smooth}
body{
  margin:0;
  background:var(--bg);
  color:var(--ink);
  font-family:Arial,Tahoma,sans-serif;
}
a{text-decoration:none;color:inherit}
header{
  background:white;
  border-bottom:1px solid var(--border);
  padding:17px 6%;
  display:flex;
  align-items:center;
  justify-content:space-between;
  position:sticky;
  top:0;
  z-index:10;
}
.logo{font-size:23px;font-weight:bold;color:var(--blue)}
.logo span{color:var(--green)}
nav{display:flex;gap:23px;font-size:14px;color:#52657a}
nav a:hover{color:var(--green)}
.hero{
  padding:75px 18px;
  text-align:center;
  background:linear-gradient(135deg,#eaf3ff,#ffffff 65%,#e9f8f2);
}
.tag{
  display:inline-block;
  padding:9px 17px;
  background:#e3f5ee;
  color:#12825e;
  border-radius:30px;
  font-size:13px;
}
.hero h1{
  font-size:clamp(28px,5vw,45px);
  line-height:1.5;
  margin:18px auto 10px;
  color:#173b68;
}
.hero p{
  color:var(--muted);
  line-height:2;
  max-width:600px;
  margin:10px auto 25px;
}
.primary{
  display:inline-block;
  background:var(--blue);
  color:white;
  padding:14px 25px;
  border-radius:10px;
  font-weight:bold;
}
.primary:hover{background:var(--green)}
.container{max-width:1100px;margin:auto;padding:35px 18px}
.section-title{text-align:center;margin-bottom:28px}
.section-title h2{font-size:27px;color:#173b68}
.section-title p{color:var(--muted);line-height:1.8}
.categories{
  display:flex;
  justify-content:center;
  gap:10px;
  flex-wrap:wrap;
  margin:22px 0;
}
.categories button{
  border:1px solid var(--border);
  background:white;
  color:#52657a;
  border-radius:25px;
  padding:11px 20px;
  cursor:pointer;
  font-size:14px;
}
.categories button.active{
  background:var(--blue);
  color:white;
}
.search{
  display:block;
  width:100%;
  max-width:500px;
  margin:20px auto 30px;
  padding:15px;
  border:1px solid var(--border);
  border-radius:12px;
  background:white;
  font-size:15px;
  outline:none;
}
.search:focus{border-color:var(--blue)}
.grid{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
  gap:20px;
}
.card{
  background:white;
  border:1px solid var(--border);
  border-radius:17px;
  padding:22px;
  box-shadow:0 5px 20px rgba(20,50,90,.04);
  transition:.2s;
}
.card:hover{
  transform:translateY(-4px);
  box-shadow:0 10px 25px rgba(20,50,90,.09);
}
.app-icon{
  width:62px;height:62px;
  display:grid;place-items:center;
  border-radius:16px;
  background:#eaf3ff;
  font-size:30px;
}
.card h3{color:#173b68;margin:17px 0 8px}
.card p{color:var(--muted);font-size:14px;line-height:1.9;min-height:52px}
.prices{
  background:#f5f8fc;
  border-radius:12px;
  padding:13px;
  margin-top:15px;
  font-size:13px;
  line-height:2.2;
}
.price{color:var(--green);font-weight:bold}
.actions{display:grid;gap:9px;margin-top:15px}
.btn{
  display:block;
  text-align:center;
  padding:12px;
  border-radius:9px;
  font-weight:bold;
  font-size:14px;
}
.buy{background:var(--blue);color:white}
.trial{background:#e6f6ef;color:#13835e}
.empty{text-align:center;color:var(--muted);padding:30px;display:none}
.features{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(210px,1fr));
  gap:15px;
}
.feature{
  background:white;
  padding:22px;
  border-radius:14px;
  border:1px solid var(--border);
  text-align:center;
}
.feature .symbol{font-size:30px}
.feature h3{color:var(--blue)}
.feature p{color:var(--muted);font-size:14px;line-height:1.8}
.contact{
  text-align:center;
  background:#eaf2fc;
  border-radius:20px;
  padding:40px 20px;
  margin-top:35px;
}
.contact p{color:var(--muted);line-height:1.9}
footer{
  background:#173b68;
  color:white;
  text-align:center;
  padding:27px 15px;
  margin-top:45px;
}
footer p{color:#d1deed;font-size:13px}
@media(max-width:600px){
  nav{gap:10px;font-size:12px}
  .logo{font-size:19px}
  header{padding:15px 4%}
  .hero{padding:55px 15px}
}
</style>
</head>
<body>

<header>
  <a class="logo" href="#">Moaaz <span>Software</span></a>
  <nav>
    <a href="#">الرئيسية</a>
    <a href="#programs">البرامج</a>
    <a href="#features">مميزاتنا</a>
    <a href="#contact">تواصل معنا</a>
  </nav>
</header>

<section class="hero">
  <span class="tag">حلول برمجية لأصحاب الأعمال</span>
  <h1>إدارة محلك أصبحت أسهل مع Moaaz Software</h1>
  <p>
    برامج متخصصة مصممة بعناية لإدارة الماركت والعطارة ومحلات الفراخ.
    نظم مبيعاتك ومخزونك وحساباتك في مكان واحد.
  </p>
  <a href="#programs" class="primary">اكتشف برامجنا ←</a>
</section>

<main>
<section class="container" id="programs">
  <div class="section-title">
    <h2>برامجنا</h2>
    <p>اختر البرنامج المناسب لنشاطك التجاري</p>
  </div>

  <input class="search" id="search"
    placeholder="ابحث عن البرنامج الذي يناسبك...">

  <div class="categories">
    <button class="active" data-cat="الكل">الكل</button>
    <button data-cat="ماركت">الماركت</button>
    <button data-cat="عطارة">العطارة</button>
    <button data-cat="فراخ">محلات الفراخ</button>
  </div>

  <div class="grid" id="apps"></div>
  <div class="empty" id="empty">لا توجد برامج مطابقة للبحث.</div>
</section>

<section class="container" id="features">
  <div class="section-title">
    <h2>لماذا تختار برامجنا؟</h2>
    <p>حلول عملية تناسب طبيعة نشاطك</p>
  </div>

  <div class="features">
    <div class="feature">
      <div class="symbol">📊</div>
      <h3>إدارة الحسابات</h3>
      <p>تابع المبيعات والمصروفات والأرباح بسهولة.</p>
    </div>
    <div class="feature">
      <div class="symbol">📦</div>
      <h3>إدارة المخزون</h3>
      <p>نظم الأصناف والكميات والأسعار.</p>
    </div>
    <div class="feature">
      <div class="symbol">🛠️</div>
      <h3>دعم فني</h3>
      <p>خدمات دعم ومساعدة حسب نوع الترخيص.</p>
    </div>
    <div class="feature">
      <div class="symbol">🔐</div>
      <h3>تراخيص وتفعيل</h3>
      <p>نظام تفعيل وتجديد للتراخيص والاشتراكات.</p>
    </div>
  </div>
</section>

<section class="container" id="contact">
  <div class="contact">
    <h2>هل تحتاج إلى برنامج لمشروعك؟</h2>
    <p>تواصل معنا لمعرفة التفاصيل والأسعار وطلب تجربة البرنامج.</p>
    <a href="#programs" class="primary">استعرض البرامج</a>
    <p>سيتم إضافة بيانات التواصل وواتساب هنا.</p>
  </div>
</section>
</main>

<footer>
  <strong>Moaaz Software</strong>
  <p>حلول برمجية تساعد أعمالك على النمو</p>
  <p>© 2026 Moaaz Software - جميع الحقوق محفوظة</p>
</footer>

<script>
const apps = [
  {
    name:"نظام إدارة الماركت",
    category:"ماركت",
    icon:"🛒",
    description:"برنامج لإدارة المبيعات والمخزون والأصناف والحسابات داخل السوبر ماركت.",
    finalPrice:"يحدد لاحقًا",
    annualPrice:"يحدد لاحقًا"
  },
  {
    name:"نظام إدارة العطارة",
    category:"عطارة",
    icon:"🌿",
    description:"إدارة أصناف العطارة والأوزان والمبيعات والمشتريات والمخزون.",
    finalPrice:"يحدد لاحقًا",
    annualPrice:"يحدد لاحقًا"
  },
  {
    name:"نظام إدارة محلات الفراخ",
    category:"فراخ",
    icon:"🐔",
    description:"إدارة أصناف الفراخ والمنتجات والمبيعات والمخزون والحسابات.",
    finalPrice:"يحدد لاحقًا",
    annualPrice:"يحدد لاحقًا"
  }
];

const grid=document.getElementById("apps");
const empty=document.getElementById("empty");
const search=document.getElementById("search");
let category="الكل";

function render(){
  const term=search.value.trim().toLowerCase();

  const filtered=apps.filter(app=>
    (app.name+" "+app.description+" "+app.category)
      .toLowerCase().includes(term) &&
    (category==="الكل" || app.category===category)
  );

  grid.innerHTML="";

  empty.style.display=filtered.length?"none":"block";

  filtered.forEach((app,index)=>{
    const card=document.createElement("article");
    card.className="card";
    card.innerHTML=`
      <div class="app-icon">${app.icon}</div>
      <h3>${app.name}</h3>
      <p>${app.description}</p>
      <div class="prices">
        شراء نهائي: <span class="price">${app.finalPrice}</span><br>
        اشتراك سنوي: <span class="price">${app.annualPrice}</span>
      </div>
      <div class="actions">
        <a class="btn buy" href="#contact">طلب شراء البرنامج</a>
        <a class="btn trial" href="#contact">طلب تجربة مجانية</a>
      </div>
    `;
    grid.appendChild(card);
  });
}

search.addEventListener("input",render);

document.querySelectorAll(".categories button").forEach(btn=>{
  btn.addEventListener("click",()=>{
    document.querySelectorAll(".categories button")
      .forEach(b=>b.classList.remove("active"));

    btn.classList.add("active");
    category=btn.dataset.cat;
    render();
  });
});

render();
</script>
</body>
</html>

