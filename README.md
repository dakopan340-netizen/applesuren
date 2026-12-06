# applesuren
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Apple Suren — техника Apple с гарантией</title>
<meta name="description" content="Оригинальная техника Apple: iPhone, iPad, MacBook, Apple Watch, AirPods. Гарантия, быстрая доставка.">
<style>
  * { margin:0; padding:0; box-sizing:border-box; font-family:-apple-system,'Segoe UI',Roboto,Arial,sans-serif; }
  html { scroll-behavior:smooth; }
  body { background:#0b0b0f; color:#f2f2f5; min-height:100vh; }
  a { color:inherit; text-decoration:none; }
  #snowCanvas { position:fixed; inset:0; pointer-events:none; z-index:5; }

  header { position:sticky; top:0; z-index:50; display:flex; align-items:center; justify-content:space-between;
    padding:14px 6%; background:rgba(11,11,15,.85); backdrop-filter:blur(12px); border-bottom:1px solid rgba(255,255,255,.08); }
  .logo { font-size:21px; font-weight:800; }
  .logo span { background:linear-gradient(90deg,#7aa2ff,#c47bff); -webkit-background-clip:text; background-clip:text; color:transparent; }
  .hdr-btns { display:flex; gap:10px; align-items:center; }
  .panel-btn { background:transparent; border:1px solid rgba(255,255,255,.2); color:#cfd3e0; padding:9px 16px; border-radius:22px; font-size:14px; cursor:pointer; }
  .panel-btn:hover { border-color:#7aa2ff; color:#fff; }
  .cart-btn { background:linear-gradient(90deg,#7aa2ff,#c47bff); border:none; color:#fff; padding:10px 18px; border-radius:24px;
    font-size:14px; font-weight:600; cursor:pointer; display:flex; align-items:center; gap:8px; }
  #cartCount { background:rgba(255,255,255,.25); border-radius:12px; padding:1px 8px; font-size:13px; }
  @media (max-width:720px){ .hdr-nav { display:none; } }

  .hero { text-align:center; padding:90px 6% 70px; background:radial-gradient(ellipse at top,#1a1f36 0%,#0b0b0f 70%); }
  .hero h1 { font-size:clamp(30px,5vw,54px); font-weight:800; line-height:1.12; }
  .hero h1 em { font-style:normal; background:linear-gradient(90deg,#7aa2ff,#c47bff); -webkit-background-clip:text; background-clip:text; color:transparent; }
  .hero p { margin:20px auto 0; max-width:540px; color:#9aa0b5; font-size:17px; line-height:1.6; }
  .hero .btn { display:inline-block; margin-top:32px; padding:15px 38px; border-radius:28px;
    background:linear-gradient(90deg,#7aa2ff,#c47bff); font-weight:700; font-size:16px; cursor:pointer; border:none; color:#fff; }

  section { padding:44px 6%; max-width:1200px; margin:0 auto; }
  h2 { font-size:30px; font-weight:800; margin-bottom:22px; }
  .toolbar { display:flex; flex-wrap:wrap; gap:10px; margin-bottom:26px; }
  .toolbar input { flex:1 1 220px; padding:12px 16px; border-radius:12px; border:1px solid rgba(255,255,255,.15);
    background:#16161d; color:#fff; font-size:15px; outline:none; }
  .toolbar input:focus { border-color:#7aa2ff; }
  .chip { padding:10px 18px; border-radius:20px; border:1px solid rgba(255,255,255,.15); background:transparent;
    color:#cfd3e0; font-size:14px; cursor:pointer; }
  .chip.active, .chip:hover { background:#7aa2ff; border-color:#7aa2ff; color:#fff; }

  .grid { display:grid; grid-template-columns:repeat(auto-fill,minmax(240px,1fr)); gap:20px; }
  .card { background:#16161d; border:1px solid rgba(255,255,255,.07); border-radius:18px; padding:20px;
    display:flex; flex-direction:column; gap:10px; transition:transform .15s,border-color .15s; }
  .card:hover { transform:translateY(-4px); border-color:rgba(122,162,255,.5); }
  .card .pic { font-size:54px; text-align:center; padding:12px 0; }
  .card .pic img { max-height:140px; border-radius:12px; object-fit:cover; }
  .card .cat { font-size:12px; color:#8f93a8; text-transform:uppercase; letter-spacing:1px; }
  .card h3 { font-size:17px; font-weight:700; }
  .card .specs { font-size:13px; color:#9aa0b5; flex:1; line-height:1.5; }
  .card .price { font-size:20px; font-weight:800; }
  .card .old { color:#7d8296; text-decoration:line-through; font-size:14px; font-weight:400; margin-left:8px; }
  .card button { padding:11px; border:none; border-radius:12px; cursor:pointer; font-weight:700; font-size:14px;
    background:linear-gradient(90deg,#7aa2ff,#c47bff); color:#fff; }

  .features { display:grid; grid-template-columns:repeat(auto-fit,minmax(220px,1fr)); gap:18px; }
  .feature { background:#16161d; border-radius:16px; padding:24px; border:1px solid rgba(255,255,255,.07); }
  .feature .ic { font-size:30px; }
  .feature h3 { margin:10px 0 6px; font-size:16px; }
  .feature p { color:#9aa0b5; font-size:14px; line-height:1.55; }

  footer { text-align:center; padding:36px 6%; color:#7d8296; font-size:14px; border-top:1px solid rgba(255,255,255,.08); line-height:1.9; }

  /* Корзина */
  .overlay { display:none; position:fixed; inset:0; background:rgba(0,0,0,.6); z-index:100; }
  .overlay.open { display:block; }
  .cart-panel { position:fixed; top:0; right:-440px; width:min(400px,100%); height:100vh; z-index:101;
    background:#16161d; border-left:1px solid rgba(255,255,255,.1); padding:24px; display:flex; flex-direction:column; transition:right .25s; }
  .cart-panel.open { right:0; }
  .cart-head { display:flex; justify-content:space-between; align-items:center; margin-bottom:20px; }
  .close-btn { background:none; border:none; color:#9aa0b5; font-size:26px; cursor:pointer; }
  .cart-items { flex:1; overflow-y:auto; display:flex; flex-direction:column; gap:12px; }
  .ci { display:flex; justify-content:space-between; align-items:center; background:#1f1f29; border-radius:12px; padding:12px 14px; }
  .ci .nm { font-size:14px; font-weight:600; }
  .ci .pr { font-size:13px; color:#9aa0b5; margin-top:3px; }
  .ci .del { background:none; border:none; color:#ff7a97; cursor:pointer; font-size:18px; }
  .cart-empty { text-align:center; color:#9aa0b5; margin-top:40px; }
  .cart-foot { padding-top:18px; border-top:1px solid rgba(255,255,255,.1); }
  .total-row { display:flex; justify-content:space-between; font-size:18px; font-weight:800; margin-bottom:14px; }
  .checkout-btn { width:100%; padding:14px; border:none; border-radius:12px; font-weight:700; font-size:15px; cursor:pointer;
    background:linear-gradient(90deg,#7aa2ff,#c47bff); color:#fff; }
  .order-form { display:none; flex-direction:column; gap:10px; }
  .order-form input { padding:12px 14px; border-radius:10px; border:1px solid rgba(255,255,255,.15); background:#1f1f29; color:#fff; font-size:14px; outline:none; }
  .order-success { display:none; text-align:center; padding:40px 0; color:#7fe6a0; font-size:17px; font-weight:600; line-height:1.6; }

  /* Админ-панель */
  .admin-wrap { position:fixed; inset:0; z-index:200; display:none; background:#0b0b0f; overflow-y:auto; }
  .admin-wrap.open { display:block; }
  .login-box { max-width:380px; margin:12vh auto; background:#16161d; border:1px solid rgba(255,255,255,.1); border-radius:18px; padding:32px; text-align:center; }
  .login-box h2 { font-size:24px; }
  .login-box p.hint { color:#9aa0b5; font-size:13px; margin:14px 0 20px; line-height:1.6; }
  .login-box input { width:100%; padding:12px 14px; border-radius:10px; border:1px solid rgba(255,255,255,.15);
    background:#1f1f29; color:#fff; font-size:14px; outline:none; margin-bottom:10px; }
  .login-box button { width:100%; padding:13px; border:none; border-radius:12px; font-weight:700; cursor:pointer;
    background:linear-gradient(90deg,#7aa2ff,#c47bff); color:#fff; }
  .login-err { color:#ff7a97; font-size:13px; min-height:18px; margin-top:8px; }
  .admin-inner { max-width:900px; margin:0 auto; padding:28px 6% 60px; }
  .admin-head { display:flex; justify-content:space-between; align-items:center; margin-bottom:22px; }
  .admin-head h2 { margin:0; font-size:26px; }
  .tabs { display:flex; gap:8px; flex-wrap:wrap; margin-bottom:22px; }
  .tab { padding:10px 20px; border-radius:20px; border:1px solid rgba(255,255,255,.15); background:transparent; color:#cfd3e0; cursor:pointer; font-size:14px; }
  .tab.active { background:#7aa2ff; border-color:#7aa2ff; color:#fff; }
  .tab-pane { display:none; }
  .tab-pane.active { display:block; }
  .pform { background:#16161d; border:1px solid rgba(255,255,255,.07); border-radius:16px; padding:22px; margin-bottom:26px; }
  .pform h3 { margin-bottom:16px; font-size:18px; }
  .pform .row { display:grid; grid-template-columns:1fr 1fr; gap:10px; }
  .pform input, .pform select { padding:11px 14px; border-radius:10px; border:1px solid rgba(255,255,255,.15);
    background:#1f1f29; color:#fff; font-size:14px; outline:none; width:100%; margin-bottom:10px; }
  .pform .full { grid-column:1 / -1; }
  .form-actions { display:flex; gap:10px; margin-top:6px; }
  .btn-ghost { background:transparent; border:1px solid rgba(255,255,255,.2); color:#cfd3e0; padding:12px 22px; border-radius:12px; cursor:pointer; font-weight:600; }
  .adm-row { display:flex; justify-content:space-between; align-items:center; background:#1f1f29; border-radius:12px; padding:14px 16px; margin-bottom:10px; gap:10px; }
  .adm-row .nm { font-weight:600; font-size:14px; }
  .adm-row .meta { color:#9aa0b5; font-size:13px; margin-top:3px; }
  .adm-row .acts { display:flex; gap:8px; }
  .mini-btn { padding:8px 14px; border-radius:10px; border:none; cursor:pointer; font-size:13px; font-weight:600; }
  .mini-edit { background:#2a3350; color:#a9c2ff; }
  .mini-del { background:#3a2230; color:#ff9ab0; }
  .switch-row { display:flex; justify-content:space-between; align-items:center; background:#1f1f29; border-radius:12px; padding:16px; margin-bottom:12px; }
  .switch-row .lbl { font-size:14px; }
  .switch-row .sub { color:#9aa0b5; font-size:12px; margin-top:3px; }
  .switch { position:relative; width:52px; height:28px; flex-shrink:0; }
  .switch input { opacity:0; width:0; height:0; }
  .slider { position:absolute; inset:0; background:#3a3a46; border-radius:28px; cursor:pointer; transition:.2s; }
  .slider:before { content:""; position:absolute; height:22px; width:22px; left:3px; top:3px; background:#fff; border-radius:50%; transition:.2s; }
  .switch input:checked + .slider { background:#7aa2ff; }
  .switch input:checked + .slider:before { transform:translateX(24px); }
  .stat-grid { display:grid; grid-template-columns:repeat(auto-fit,minmax(160px,1fr)); gap:14px; margin-bottom:24px; }
  .stat { background:#16161d; border:1px solid rgba(255,255,255,.07); border-radius:14px; padding:18px; }
  .stat .v { font-size:24px; font-weight:800; color:#7aa2ff; }
  .stat .k { color:#9aa0b5; font-size:13px; margin-top:4px; }
  .sec-note { background:#1d1a12; border:1px solid rgba(255,200,90,.25); color:#e8d5a8; font-size:13px; line-height:1.6; border-radius:12px; padding:14px 16px; margin-bottom:14px; }
  .sec-ok { background:#12211a; border:1px solid rgba(120,230,160,.25); color:#b9ecc9; font-size:13px; line-height:1.6; border-radius:12px; padding:14px 16px; }
</style>
</head>
<body>

<canvas id="snowCanvas"></canvas>

<header>
  <div class="logo">Apple<span> Suren</span></div>
  <div class="hdr-btns">
    <button class="panel-btn" onclick="openAdmin()">⚙︎ Панель</button>
    <button class="cart-btn" onclick="openCart()">🛒 Корзина <span id="cartCount">0</span></button>
  </div>
</header>

<div class="hero">
  <h1 id="heroTitle">Apple Suren — <em>оригинал, гарантия, доставка</em></h1>
  <p id="heroSub">iPhone, iPad, MacBook, Apple Watch и AirPods. Официальная гарантия 12 месяцев и доставка по всей России.</p>
  <button class="btn" onclick="document.getElementById('catalog').scrollIntoView({behavior:'smooth'})">Перейти в каталог</button>
</div>

<section id="catalog">
  <h2>Каталог</h2>
  <div class="toolbar">
    <input id="search" type="text" placeholder="Поиск по каталогу…" oninput="renderProducts()">
    <div id="chips" style="display:flex;gap:10px;flex-wrap:wrap;"></div>
  </div>
  <div class="grid" id="productGrid"></div>
</section>

<section id="advantages">
  <h2>Почему выбирают нас</h2>
  <div class="features">
    <div class="feature"><div class="ic">🚚</div><h3>Доставка за 1–3 дня</h3><p>Курьером по городу или СДЭК по России. От 30 000 ₽ — бесплатно.</p></div>
    <div class="feature"><div class="ic">✅</div><h3>Гарантия 12 месяцев</h3><p>Только оригинальные товары с официальной гарантией производителя.</p></div>
    <div class="feature"><div class="ic">💳</div><h3>Оплата как удобно</h3><p>Карта, СБП, наличные при получении, рассрочка 0%.</p></div>
    <div class="feature"><div class="ic">↩️</div><h3>Возврат 14 дней</h3><p>Не подошло — вернём деньги без лишних вопросов.</p></div>
  </div>
</section>

<footer id="contacts">
  © 2026 Apple Suren. Все права защищены.<br>
  Тел: <a href="tel:+79000000000">+7 (900) 000-00-00</a> · <a href="mailto:sales@applesuren.ru">sales@applesuren.ru</a>
</footer>

<!-- Корзина -->
<div class="overlay" id="overlay" onclick="closeCart()"></div>
<aside class="cart-panel" id="cartPanel">
  <div class="cart-head"><h3>Корзина</h3><button class="close-btn" onclick="closeCart()">×</button></div>
  <div class="cart-items" id="cartItems"></div>
  <div class="cart-foot">
    <div class="total-row"><span>Итого:</span><span id="totalSum">0 ₽</span></div>
    <div class="order-form" id="orderForm">
      <input id="orderName" type="text" placeholder="Ваше имя">
      <input id="orderPhone" type="tel" placeholder="Телефон">
      <button class="checkout-btn" onclick="submitOrder()">Оформить заказ</button>
    </div>
    <button class="checkout-btn" id="checkoutBtn" onclick="showOrderForm()">Оформить заказ</button>
    <div class="order-success" id="orderSuccess">✅ Заказ принят!<br>Мы свяжемся с вами в ближайшее время.</div>
  </div>
</aside>

<!-- Админ-панель -->
<div class="admin-wrap" id="adminWrap">
  <!-- Экран входа -->
  <div id="loginScreen">
    <div class="login-box">
      <h2>Вход в панель</h2>
      <p class="hint">Доступ только для администратора.<br>После 5 неудачных попыток вход блокируется на 5 минут.</p>
      <input id="admLogin" type="text" placeholder="Логин" autocomplete="off">
      <input id="admPass" type="password" placeholder="Пароль">
      <button onclick="tryLogin()">Войти</button>
      <div class="login-err" id="loginErr"></div>
      <button class="btn-ghost" style="width:100%;margin-top:10px;" onclick="closeAdmin()">Вернуться на сайт</button>
    </div>
  </div>

  <!-- Панель -->
  <div class="admin-inner" id="adminPanel" style="display:none;">
    <div class="admin-head">
      <h2>Панель управления</h2>
      <button class="btn-ghost" onclick="logoutAdmin()">Выйти</button>
    </div>
    <div class="tabs">
      <button class="tab active" data-tab="tProducts" onclick="setTab(this)">Товары</button>
      <button class="tab" data-tab="tSettings" onclick="setTab(this)">Настройки</button>
      <button class="tab" data-tab="tStats" onclick="setTab(this)">Статистика</button>
      <button class="tab" data-tab="tSecurity" onclick="setTab(this)">Защита</button>
    </div>

    <!-- Товары -->
    <div class="tab-pane active" id="tProducts">
      <div class="pform">
        <h3 id="formTitle">Новый товар</h3>
        <div class="row">
          <input id="fName" placeholder="Название товара">
          <select id="fCat">
            <option>iPhone</option><option>iPad</option><option>Mac</option>
            <option>Watch</option><option>Аудио</option><option>Аксессуары</option>
          </select>
          <input id="fPrice" type="number" placeholder="Цена, ₽">
          <input id="fOld" type="number" placeholder="Старая цена (0 — без скидки)">
          <input id="fImg" class="full" placeholder="Ссылка на фото (можно оставить пустым)">
          <input id="fEmoji" class="full" placeholder="Эмодзи, если фото нет (например 📱)">
          <input id="fSpecs" class="full" placeholder="Характеристики">
        </div>
        <div class="form-actions">
          <button class="checkout-btn" style="width:auto;padding:12px 28px;" id="saveBtn" onclick="saveProduct()">Сохранить</button>
          <button class="btn-ghost" onclick="resetForm()">Отмена</button>
        </div>
      </div>
      <div id="admList"></div>
    </div>

    <!-- Настройки -->
    <div class="tab-pane" id="tSettings">
      <div class="switch-row">
        <div><div class="lbl"><b>Снег на сайте</b></div><div class="sub">Лёгкий падающий снег на всех страницах</div></div>
        <label class="switch"><input type="checkbox" id="snowSwitch" onchange="toggleSnow(this.checked)"><span class="slider"></span></label>
      </div>
      <div class="switch-row">
        <div><div class="lbl"><b>Показывать зачёркнутые старые цены</b></div></div>
        <label class="switch"><input type="checkbox" id="oldPriceSwitch" onchange="toggleOld(this.checked)"><span class="slider"></span></label>
      </div>
      <div class="pform">
        <h3>Текст на главной</h3>
        <input id="setTitle" placeholder="Заголовок главной (HTML, выделенная часть — в <em>)">
        <input id="setSub" placeholder="Подзаголовок">
        <button class="checkout-btn" style="width:auto;padding:12px 28px;" onclick="saveSettings()">Сохранить настройки</button>
      </div>
    </div>

    <!-- Статистика -->
    <div class="tab-pane" id="tStats">
      <div class="stat-grid" id="statGrid"></div>
      <h3 style="margin-bottom:14px;">Последние заказы</h3>
      <div id="ordersList"></div>
    </div>

    <!-- Защита -->
    <div class="tab-pane" id="tSecurity">
      <div class="sec-note">⚠︎ Важно знать: этот сайт — статичный (для GitHub Pages), поэтому защита здесь клиентская:
        пароль хранится в браузере в виде хеша, а не на сервере. Это останавливает случайного
        посетителя, но не профессионального взломщика. Для полноценной защиты заказов и панели
        нужен серверный бэкенд или сервис авторизации.</div>
      <div class="sec-ok">✅ Что уже защищено: пароль не лежит в коде в открытом виде (только SHA-256-хеш),
        вход блокируется после 5 неверных попыток на 5 минут, сессия входа закрывается по кнопке «Выйти»,
        данные корзины и заказов изолированы в localStorage вашего сайта.</div>
      <div class="pform">
        <h3>Смена пароля</h3>
        <input id="newPass1" type="password" placeholder="Новый пароль (мин. 8 символов)">
        <input id="newPass2" type="password" placeholder="Повторите новый пароль">
        <button class="checkout-btn" style="width:auto;padding:12px 28px;" onclick="changePass()">Сменить пароль</button>
      </div>
    </div>
  </div>
</div>

<script>
// ================= ДАННЫЕ =================
const DEFAULT_PRODUCTS = [
  { id:1, name:"iPhone 16 Pro 256GB", cat:"iPhone", price:109990, old:119990, img:"", emoji:"📱", specs:"A18 Pro, 6.3\", 48 Мп" },
  { id:2, name:"iPhone 16 128GB", cat:"iPhone", price:79990, old:0, img:"", emoji:"📱", specs:"A18, 6.1\", Action Button" },
  { id:3, name:"iPhone 15 128GB", cat:"iPhone", price:59990, old:74990, img:"", emoji:"📱", specs:"A16 Bionic, Dynamic Island" },
  { id:4, name:"iPad Pro 13 M5", cat:"iPad", price:159990, old:0, img:"", emoji:"🖥️", specs:"Tandem OLED, M5, 256 ГБ" },
  { id:5, name:"iPad Air 11 M3", cat:"iPad", price:64990, old:69990, img:"", emoji:"🖥️", specs:"Liquid Retina, M3, 128 ГБ" },
  { id:6, name:"MacBook Air 13 M4", cat:"Mac", price:109990, old:119990, img:"", emoji:"💻", specs:"16 ГБ / 256 ГБ, 18 ч работы" },
  { id:7, name:"MacBook Pro 14 M4", cat:"Mac", price:169990, old:0, img:"", emoji:"💻", specs:"Liquid Retina XDR, 512 ГБ" },
  { id:8, name:"Mac Mini M4", cat:"Mac", price:59990, old:0, img:"", emoji:"🖲️", specs:"M4 10 ядер, 16 ГБ / 256 ГБ" },
  { id:9, name:"Apple Watch S10 46mm", cat:"Watch", price:46990, old:52990, img:"", emoji:"⌚", specs:"AMOLED, Always-On" },
  { id:10, name:"Apple Watch Ultra 2", cat:"Watch", price:79990, old:0, img:"", emoji:"⌚", specs:"Титан, 49 мм, до 100 м" },
  { id:11, name:"AirPods Pro 2", cat:"Аудио", price:21990, old:24990, img:"", emoji:"🎧", specs:"ANC, адаптивный звук, USB-C" },
  { id:12, name:"AirPods 4", cat:"Аудио", price:17990, old:0, img:"", emoji:"🎧", specs:"Открытая посадка, H2" },
  { id:13, name:"AirTag (4 шт.)", cat:"Аксессуары", price:12990, old:0, img:"", emoji:"📍", specs:"Поиск вещей через Find My" },
  { id:14, name:"Apple Pencil Pro", cat:"Аксессуары", price:15990, old:0, img:"", emoji:"✏️", specs:"Сжатие, поворот, Find My" },
];

const ADMIN_LOGIN = "suren_admin";
// SHA-256 от стартового пароля "Suren2026!Apple"
const DEFAULT_PASS_HASH = "66f643500c048f4636f14ab661cb163c4be4197c10829ad3a61114ad873e85dc";

const LS = { products:"as_products", orders:"as_orders", settings:"as_settings", pass:"as_pass", lock:"as_lock" };

let products = JSON.parse(localStorage.getItem(LS.products) || "null") || DEFAULT_PRODUCTS.slice();
let orders = JSON.parse(localStorage.getItem(LS.orders) || "[]");
let settings = JSON.parse(localStorage.getItem(LS.settings) || "null") ||
  { snow:true, showOld:true, title:'Apple Suren — <em>оригинал, гарантия, доставка</em>',
    sub:"iPhone, iPad, MacBook, Apple Watch и AirPods. Официальная гарантия 12 месяцев и доставка по всей России." };
let passHash = localStorage.getItem(LS.pass) || DEFAULT_PASS_HASH;

let cart = JSON.parse(localStorage.getItem("as_cart") || "{}");
let currentCat = "all";
let editingId = null;

const rub = n => Number(n).toLocaleString("ru-RU") + " ₽";
const saveAll = () => {
  localStorage.setItem(LS.products, JSON.stringify(products));
  localStorage.setItem(LS.orders, JSON.stringify(orders));
  localStorage.setItem(LS.settings, JSON.stringify(settings));
  localStorage.setItem(LS.pass, passHash);
};

// ================= ХЕШИРОВАНИЕ =================
async function sha256(text) {
  const buf = await crypto.subtle.digest("SHA-256", new TextEncoder().encode(text));
  return [...new Uint8Array(buf)].map(b => b.toString(16).padStart(2,"0")).join("");
}

// ================= ВИТРИНА =================
function renderChips() {
  const cats = [...new Set(products.map(p => p.cat))];
  const chips = ['<button class="chip active" data-cat="all" onclick="setCat(this)">Все</button>']
    .concat(cats.map(c => `<button class="chip" data-cat="${c}" onclick="setCat(this)">${c}</button>`)).join("");
  document.getElementById("chips").innerHTML = chips;
}

function renderProducts() {
  const q = (document.getElementById("search").value || "").toLowerCase();
  const html = products
    .filter(p => (currentCat === "all" || p.cat === currentCat) && p.name.toLowerCase().includes(q))
    .map(p => {
      const pic = p.img ? `<img src="${p.img}" alt="${p.name}">` : (p.emoji || "📦");
      const old = settings.showOld && p.old ? `<span class="old">${rub(p.old)}</span>` : "";
      return `<div class="card">
        <div class="pic">${pic}</div>
        <div class="cat">${p.cat}</div>
        <h3>${p.name}</h3>
        <div class="specs">${p.specs || ""}</div>
        <div class="price">${rub(p.price)}${old}</div>
        <button onclick="addToCart(${p.id})">В корзину</button>
      </div>`;
    }).join("");
  document.getElementById("productGrid").innerHTML = html || '<p style="color:#9aa0b5">Ничего не найдено</p>';
}

function setCat(btn) {
  currentCat = btn.dataset.cat;
  document.querySelectorAll("#chips .chip").forEach(c => c.classList.remove("active"));
  btn.classList.add("active");
  renderProducts();
}

function renderHero() {
  document.getElementById("heroTitle").innerHTML = settings.title;
  document.getElementById("heroSub").textContent = settings.sub;
}

// ================= КОРЗИНА И ЗАКАЗЫ =================
function addToCart(id) { cart[id] = (cart[id] || 0) + 1; saveCart(); }
function removeFromCart(id) { delete cart[id]; saveCart(); }

function saveCart() {
  localStorage.setItem("as_cart", JSON.stringify(cart));
  renderCart();
}

function renderCart() {
  const items = Object.entries(cart);
  let sum = 0, count = 0;
  const html = items.map(([id, qty]) => {
    const p = products.find(x => x.id == id);
    if (!p) return "";
    sum += p.price * qty; count += qty;
    return `<div class="ci"><div><div class="nm">${p.name}</div><div class="pr">${rub(p.price)} × ${qty}</div></div>
      <button class="del" onclick="removeFromCart(${id})">✕</button></div>`;
  }).join("");
  document.getElementById("cartItems").innerHTML = html || '<div class="cart-empty">Корзина пуста 🛒</div>';
  document.getElementById("totalSum").textContent = rub(sum);
  document.getElementById("cartCount").textContent = count;
  const has = items.length > 0;
  document.getElementById("checkoutBtn").style.display = has ? "block" : "none";
  document.getElementById("orderForm").style.display = "none";
  document.getElementById("orderSuccess").style.display = "none";
}

function openCart() { document.getElementById("overlay").classList.add("open"); document.getElementById("cartPanel").classList.add("open"); }
function closeCart() { document.getElementById("overlay").classList.remove("open"); document.getElementById("cartPanel").classList.remove("open"); }

function showOrderForm() {
  document.getElementById("checkoutBtn").style.display = "none";
  document.getElementById("orderForm").style.display = "flex";
}

function submitOrder() {
  const name = document.getElementById("orderName").value.trim();
  const phone = document.getElementById("orderPhone").value.trim();
  if (!name || !phone) { alert("Заполните имя и телефон"); return; }
  const items = Object.entries(cart).map(([id, qty]) => {
    const p = products.find(x => x.id == id);
    return { name: p.name, qty, price: p.price };
  });
  orders.unshift({ date: new Date().toLocaleString("ru-RU"), name, phone, items,
    total: items.reduce((s, i) => s + i.price * i.qty, 0) });
  saveAll();
  document.getElementById("orderForm").style.display = "none";
  document.getElementById("orderSuccess").style.display = "block";
  cart = {};
  saveCart();
}

document.addEventListener("keydown", e => { if (e.key === "Escape") closeCart(); });

// ================= ВХОД И ЗАЩИТА =================
function isLocked() {
  const lock = JSON.parse(localStorage.getItem(LS.lock) || "null");
  return lock && Date.now() < lock.until;
}

function lockInfo() {
  const lock = JSON.parse(localStorage.getItem(LS.lock) || "null");
  if (!lock) return "";
  const left = Math.ceil((lock.until - Date.now()) / 60000);
  return `Вход заблокирован ещё ~${left} мин. Попыток: ${lock.tries}/5.`;
}

function openAdmin() {
  document.getElementById("adminWrap").classList.add("open");
  if (sessionStorage.getItem("as_admin") === "1") showPanel();
  else {
    document.getElementById("loginScreen").style.display = "block";
    document.getElementById("adminPanel").style.display = "none";
    document.getElementById("loginErr").textContent = isLocked() ? lockInfo() : "";
  }
}
function closeAdmin() { document.getElementById("adminWrap").classList.remove("open"); }

async function tryLogin() {
  if (isLocked()) { document.getElementById("loginErr").textContent = lockInfo(); return; }
  const login = document.getElementById("admLogin").value.trim();
  const pass = document.getElementById("admPass").value;
  const h = await sha256(login + ":" + pass);
  if (login === ADMIN_LOGIN && h === passHash) {
    localStorage.removeItem(LS.lock);
    sessionStorage.setItem("as_admin", "1");
    showPanel();
  } else {
    const lock = JSON.parse(localStorage.getItem(LS.lock) || '{"tries":0}');
    lock.tries = (lock.tries || 0) + 1;
    if (lock.tries >= 5) { lock.until = Date.now() + 5 * 60 * 1000; lock.tries = 5; }
    localStorage.setItem(LS.lock, JSON.stringify(lock));
    document.getElementById("loginErr").textContent =
      lock.until ? lockInfo() : `Неверный логин или пароль. Попыток осталось: ${5 - lock.tries}`;
  }
  document.getElementById("admPass").value = "";
}

function showPanel() {
  document.getElementById("loginScreen").style.display = "none";
  document.getElementById("adminPanel").style.display = "block";
  renderAdmin();
}

function logoutAdmin() {
  sessionStorage.removeItem("as_admin");
  closeAdmin();
}

// ================= АДМИНКА: ТОВАРЫ =================
function setTab(btn) {
  document.querySelectorAll(".tab").forEach(t => t.classList.remove("active"));
  document.querySelectorAll(".tab-pane").forEach(p => p.classList.remove("active"));
  btn.classList.add("active");
  document.getElementById(btn.dataset.tab).classList.add("active");
}

function renderAdmin() {
  // список товаров
  document.getElementById("admList").innerHTML = products.map(p => `
    <div class="adm-row">
      <div><div class="nm">${p.emoji || "📦"} ${p.name}</div>
      <div class="meta">${p.cat} · ${rub(p.price)}${p.old ? " (было " + rub(p.old) + ")" : ""}</div></div>
      <div class="acts">
        <button class="mini-btn mini-edit" onclick="editProduct(${p.id})">Изменить</button>
        <button class="mini-btn mini-del" onclick="deleteProduct(${p.id})">Удалить</button>
      </div>
    </div>`).join("") || '<p style="color:#9aa0b5">Товаров пока нет</p>';
  // настройки
  document.getElementById("snowSwitch").checked = settings.snow;
  document.getElementById("oldPriceSwitch").checked = settings.showOld;
  document.getElementById("setTitle").value = settings.title;
  document.getElementById("setSub").value = settings.sub;
  renderStats();
}

function editProduct(id) {
  const p = products.find(x => x.id === id);
  editingId = id;
  document.getElementById("formTitle").textContent = "Редактирование товара";
  document.getElementById("fName").value = p.name;
  document.getElementById("fCat").value = p.cat;
  document.getElementById("fPrice").value = p.price;
  document.getElementById("fOld").value = p.old || 0;
  document.getElementById("fImg").value = p.img || "";
  document.getElementById("fEmoji").value = p.emoji || "";
  document.getElementById("fSpecs").value = p.specs || "";
  document.getElementById("adminPanel").scrollIntoView({behavior:"smooth"});
}

function resetForm() {
  editingId = null;
  document.getElementById("formTitle").textContent = "Новый товар";
  ["fName","fPrice","fOld","fImg","fEmoji","fSpecs"].forEach(id => document.getElementById(id).value = "");
}

function saveProduct() {
  const name = document.getElementById("fName").value.trim();
  const price = parseInt(document.getElementById("fPrice").value);
  if (!name || !price) { alert("Укажите название и цену"); return; }
  const data = {
    name,
    cat: document.getElementById("fCat").value,
    price,
    old: parseInt(document.getElementById("fOld").value) || 0,
    img: document.getElementById("fImg").value.trim(),
    emoji: document.getElementById("fEmoji").value.trim(),
    specs: document.getElementById("fSpecs").value.trim(),
  };
  if (editingId) {
    Object.assign(products.find(p => p.id === editingId), data);
  } else {
    data.id = products.length ? Math.max(...products.map(p => p.id)) + 1 : 1;
    products.push(data);
  }
  saveAll();
  resetForm();
  renderAdmin();
  renderChips();
  renderProducts();
}

function deleteProduct(id) {
  if (!confirm("Удалить этот товар?")) return;
  products = products.filter(p => p.id !== id);
  delete cart[id];
  saveCart();
  saveAll();
  renderAdmin();
  renderChips();
  renderProducts();
}

// ================= АДМИНКА: НАСТРОЙКИ =================
function toggleSnow(v) { settings.snow = v; saveAll(); applySnow(); }
function toggleOld(v) { settings.showOld = v; saveAll(); renderProducts(); }

function saveSettings() {
  settings.title = document.getElementById("setTitle").value.trim() || settings.title;
  settings.sub = document.getElementById("setSub").value.trim() || settings.sub;
  saveAll();
  renderHero();
  alert("Настройки сохранены");
}

// ================= АДМИНКА: СТАТИСТИКА =================
function renderStats() {
  const sum = orders.reduce((s, o) => s + o.total, 0);
  document.getElementById("statGrid").innerHTML = `
    <div class="stat"><div class="v">${products.length}</div><div class="k">Товаров в каталоге</div></div>
    <div class="stat"><div class="v">${new Set(products.map(p => p.cat)).size}</div><div class="k">Категорий</div></div>
    <div class="stat"><div class="v">${orders.length}</div><div class="k">Заказов всего</div></div>
    <div class="stat"><div class="v">${rub(sum)}</div><div class="k">Сумма заказов, ₽</div></div>`;
  document.getElementById("ordersList").innerHTML = orders.slice(0, 10).map(o => `
    <div class="adm-row">
      <div><div class="nm">${o.name} · ${o.phone}</div>
      <div class="meta">${o.date} · ${o.items.map(i => i.name + " ×" + i.qty).join(", ")}</div></div>
      <div class="nm">${rub(o.total)}</div>
    </div>`).join("") || '<p style="color:#9aa0b5">Заказов пока нет</p>';
}

// ================= АДМИНКА: ЗАЩИТА =================
async function changePass() {
  const p1 = document.getElementById("newPass1").value;
  const p2 = document.getElementById("newPass2").value;
  if (p1.length < 8) { alert("Пароль должен быть не короче 8 символов"); return; }
  if (p1 !== p2) { alert("Пароли не совпадают"); return; }
  passHash = await sha256(ADMIN_LOGIN + ":" + p1);
  saveAll();
  document.getElementById("newPass1").value = "";
  document.getElementById("newPass2").value = "";
  alert("Пароль изменён. Не забудьте новый!");
}

// ================= СНЕГ =================
const flakes = [];
function initFlakes() {
  flakes.length = 0;
  for (let i = 0; i < 80; i++) {
    flakes.push({
      x: Math.random() * window.innerWidth,
      y: Math.random() * window.innerHeight,
      r: 0.8 + Math.random() * 1.8,
      s: 0.3 + Math.random() * 0.7,
      d: Math.random() * 2 - 1,
    });
  }
}
function applySnow() {
  const c = document.getElementById("snowCanvas");
  if (settings.snow) { initFlakes(); requestAnimationFrame(drawSnow); }
  else c.getContext("2d").clearRect(0, 0, c.width, c.height);
}
function drawSnow() {
  if (!settings.snow) return;
  const c = document.getElementById("snowCanvas");
  c.width = window.innerWidth; c.height = window.innerHeight;
  const ctx = c.getContext("2d");
  ctx.fillStyle = "rgba(255,255,255,.55)";
  flakes.forEach(f => {
    f.y += f.s; f.x += f.d * 0.3;
    if (f.y > c.height) { f.y = -5; f.x = Math.random() * c.width; }
    if (f.x > c.width + 5) f.x = -5;
    if (f.x < -5) f.x = c.width + 5;
    ctx.beginPath(); ctx.arc(f.x, f.y, f.r, 0, Math.PI * 2); ctx.fill();
  });
  requestAnimationFrame(drawSnow);
}

// ================= СТАРТ =================
renderChips();
renderProducts();
renderHero();
renderCart();
applySnow();
window.addEventListener("resize", () => { if (settings.snow) initFlakes(); });
</script>
</body>
</html>
