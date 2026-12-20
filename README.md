# -*- coding: utf-8 -*-
import os
from flask import Flask, render_template_string, request, jsonify, send_from_directory

app = Flask(__name__)

PHONE = "+79003215720"
WHATSAPP_NUMBER = "79003215720"

MENU = [
    {"id": 1, "name": "بيتزا مارجريتا", "price": 80, "cat": "بيتزا", "emoji": "🍕", "desc": "صلصة طماطم وجبنة موزاريلا طازجة"},
    {"id": 2, "name": "بيتزا بيبروني", "price": 110, "cat": "بيتزا", "emoji": "🍕", "desc": "شرائح بيبروني حارة وجبنة غنية"},
    {"id": 3, "name": "بيتزا خضروات", "price": 95, "cat": "بيتزا", "emoji": "🍕", "desc": "فلفل، زيتون، مشروم، بصل وطماطم"},
    {"id": 4, "name": "بيتزا دجاج رانش", "price": 125, "cat": "بيتزا", "emoji": "🍕", "desc": "دجاج مشوي مع صوص الرانش المميز"},
    {"id": 5, "name": "بيتزا سوبر سوبريم", "price": 140, "cat": "بيتزا", "emoji": "🍕", "desc": "لحوم مشكلة وخضروات فاخرة"},
    {"id": 6, "name": "بطاطس مقلية", "price": 30, "cat": "مقبلات", "emoji": "🍟", "desc": "مقرمشة ومملحة بشكل مثالي"},
    {"id": 7, "name": "أجنحة دجاج", "price": 60, "cat": "مقبلات", "emoji": "🍗", "desc": "أجنحة متبلة ومشوية"},
    {"id": 8, "name": "سلطة خضراء", "price": 25, "cat": "مقبلات", "emoji": "🥗", "desc": "خضروات طازجة يومياً"},
    {"id": 9, "name": "كولا", "price": 20, "cat": "مشروب", "emoji": "🥤", "desc": "مشروب غازي بارد"},
    {"id": 10, "name": "عصير برتقال", "price": 25, "cat": "مشروب", "emoji": "🍊", "desc": "طبيعي 100%"},
]

SIZES = {"صغير": 0, "وسط": 20, "كبير": 40}

HTML = r"""
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>🍕 مطعم البيتزا الأصلي | {{ phone }}</title>
<link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;900&display=swap" rel="stylesheet">
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
<style>
  * { margin:0; padding:0; box-sizing:border-box; font-family:'Cairo', sans-serif; }
  body { background:#11111b; color:#cdd6f4; line-height:1.6; }
  header {
    background:linear-gradient(135deg,#181825 0%,#1e1e2e 100%);
    border-bottom:3px solid #f9e2af;
    padding:15px 5%;
    display:flex; align-items:center; justify-content:space-between;
    flex-wrap:wrap; gap:15px;
    position:sticky; top:0; z-index:100;
  }
  .brand { display:flex; align-items:center; gap:15px; }
  .brand img {
    width:70px; height:70px; border-radius:50%;
    object-fit:cover; border:3px solid #f9e2af;
    box-shadow:0 0 15px rgba(249,226,175,0.4);
  }
  .brand-text h1 { color:#f9e2af; font-size:1.5rem; font-weight:900; }
  .brand-text p { font-size:0.9rem; color:#a6adc8; }
  .header-contact {
    display:flex; align-items:center; gap:10px;
    background:#313244; padding:10px 18px; border-radius:50px;
    border:1px solid #a6e3a1;
  }
  .header-contact a { color:#a6e3a1; text-decoration:none; font-weight:700; direction:ltr; }
  .hero { text-align:center; padding:35px 20px; background:radial-gradient(circle at center, #1e1e2e, #11111b); }
  .hero h2 { font-size:2rem; color:#f9e2af; margin-bottom:10px; }
  .hero p { color:#bac2de; max-width:600px; margin:auto; }
  .container { max-width:1250px; margin:20px auto; padding:0 20px; display:grid; grid-template-columns:2fr 1fr; gap:25px; }
  @media (max-width:900px) { .container { grid-template-columns:1fr; } }
  .cats { display:flex; gap:10px; margin-bottom:20px; flex-wrap:wrap; }
  .cat-btn { padding:8px 20px; border-radius:50px; border:1px solid #45475a; background:#181825; color:#cdd6f4; cursor:pointer; font-weight:600; transition:0.3s; }
  .cat-btn.active, .cat-btn:hover { background:#f9e2af; color:#11111b; border-color:#f9e2af; }
  .menu-grid { display:grid; grid-template-columns:repeat(auto-fill,minmax(240px,1fr)); gap:18px; }
  .card { background:#181825; border:1px solid #313244; border-radius:16px; padding:18px; transition:0.3s; }
  .card:hover { transform:translateY(-5px); border-color:#f9e2af; }
  .card-emoji { font-size:3rem; text-align:center; margin-bottom:8px; }
  .card h3 { color:#f9e2af; font-size:1.1rem; margin-bottom:5px; }
  .card .desc { font-size:0.82rem; color:#9399b2; margin-bottom:12px; min-height:36px; }
  .card .price { color:#a6e3a1; font-weight:700; font-size:1.1rem; margin-bottom:10px; }
  .card .add-btn { width:100%; padding:9px; border:none; border-radius:10px; background:#f9e2af; color:#11111b; font-weight:700; cursor:pointer; }
  .size-select { width:100%; padding:7px; margin-bottom:8px; border-radius:8px; border:1px solid #45475a; background:#313244; color:#cdd6f4; }
  .cart-box { background:#181825; border:2px solid #f9e2af; border-radius:16px; padding:20px; position:sticky; top:115px; height:fit-content; }
  .cart-box h3 { color:#f9e2af; margin-bottom:15px; text-align:center; border-bottom:1px solid #313244; padding-bottom:10px; }
  .cart-item { display:flex; justify-content:space-between; align-items:center; padding:8px 0; border-bottom:1px dashed #313244; font-size:0.9rem; }
  .cart-item button { background:#f38ba8; color:#11111b; border:none; border-radius:6px; padding:2px 8px; cursor:pointer; }
  .summary { margin-top:15px; font-size:0.95rem; }
  .summary .row { display:flex; justify-content:space-between; margin:5px 0; }
  .summary .total { color:#a6e3a1; font-weight:900; font-size:1.2rem; border-top:2px solid #45475a; padding-top:10px; margin-top:10px; }
  .checkout-btn { width:100%; margin-top:15px; padding:12px; border:none; border-radius:10px; background:#a6e3a1; color:#11111b; font-weight:900; cursor:pointer; }
  .wa-btn { width:100%; margin-top:8px; padding:10px; border:none; border-radius:10px; background:#25D366; color:white; font-weight:700; display:flex; align-items:center; justify-content:center; gap:8px; text-decoration:none; }
  .empty-cart { text-align:center; color:#6c7086; padding:20px 0; }
  footer { background:#181825; border-top:2px solid #f9e2af; text-align:center; padding:20px; margin-top:40px; color:#9399b2; }
  footer a { color:#a6e3a1; text-decoration:none; font-weight:700; direction:ltr; }
</style>
</head>
<body>
<header>
  <div class="brand">
    <img src="/my_photo.jpg" onerror="this.src='https://via.placeholder.com/70/f9e2af/11111b?text=🍕'">
    <div class="brand-text">
      <h1>🍕 مطعم البيتزا الأصلي</h1>
      <p>أشهى البيتزا الطازجة بلمسة فاخرة</p>
    </div>
  </div>
  <div class="header-contact">
    <i class="fa-solid fa-phone" style="color:#a6e3a1;"></i>
    <a href="tel:{{ phone }}">{{ phone }}</a>
  </div>
</header>
<section class="hero">
  <h2>اطلب بيتزاك المفضلة الآن! 🍕</h2>
  <p>عجينة طازجة، مكونات مختارة، وتوصيل سريع حتى باب منزلك.</p>
</section>
<div class="container">
  <div>
    <div class="cats">
      <button class="cat-btn active" onclick="filterCat('الكل', this)">الكل</button>
      <button class="cat-btn" onclick="filterCat('بيتزا', this)">🍕 بيتزا</button>
      <button class="cat-btn" onclick="filterCat('مقبلات', this)">🍟 مقبلات</button>
      <button class="cat-btn" onclick="filterCat('مشروب', this)">🥤 مشروبات</button>
    </div>
    <div class="menu-grid" id="menuGrid"></div>
  </div>
  <div class="cart-box">
    <h3><i class="fa-solid fa-cart-shopping"></i> سلة الطلبات</h3>
    <div id="cartItems"><div class="empty-cart">السلة فارغة حالياً</div></div>
    <div class="summary">
      <div class="row"><span>المجموع الفرعي:</span><span id="sub">0.00 ج.م</span></div>
      <div class="row"><span id="discLabel">الخصم:</span><span id="disc">0.00 ج.م</span></div>
      <div class="row"><span>الضريبة (14%):</span><span id="tax">0.00 ج.م</span></div>
      <div class="row total"><span>الإجمالي:</span><span id="grand">0.00 ج.م</span></div>
    </div>
    <button class="checkout-btn" onclick="checkout()">🧾 إتمام الطلب</button>
    <a id="waLink" class="wa-btn" target="_blank"><i class="fa-brands fa-whatsapp"></i> إرسال الطلب عبر واتساب</a>
  </div>
</div>
<footer>
  <p>📍 شارع البيتزا الرئيسي &nbsp;|&nbsp; 📞 للطلب: <a href="tel:{{ phone }}">{{ phone }}</a></p>
</footer>
<script>
const MENU = {{ menu | tojson }};
const SIZES = {{ sizes | tojson }};
const PHONE = "{{ phone }}";
const WA_NUMBER = "{{ wa_number }}";
let cart = [];
let currentCat = 'الكل';
function renderMenu() {
  const grid = document.getElementById('menuGrid');
  grid.innerHTML = '';
  MENU.filter(m => currentCat === 'الكل' || m.cat === currentCat).forEach(item => {
    const sizeHtml = item.cat === 'بيتزا' ? `<select class="size-select" id="size-${item.id}">${Object.keys(SIZES).map(s => `<option value="${s}">${s} ${SIZES[s]>0 ? '(+'+SIZES[s]+' ج.م)' : ''}</option>`).join('')}</select>` : '';
    grid.innerHTML += `<div class="card"><div class="card-emoji">${item.emoji}</div><h3>${item.name}</h3><div class="desc">${item.desc}</div><div class="price">${item.price} ج.م</div>${sizeHtml}<button class="add-btn" onclick="addToCart(${item.id})">➕ إضافة للطلب</button></div>`;
  });
}
function filterCat(cat, btn) {
  currentCat = cat;
  document.querySelectorAll('.cat-btn').forEach(b => b.classList.remove('active'));
  btn.classList.add('active');
  renderMenu();
}
function addToCart(id) {
  const item = MENU.find(m => m.id === id);
  const sizeEl = document.getElementById('size-' + id);
  const size = sizeEl ? sizeEl.value : 'عادي';
  const unit = item.price + (SIZES[size] || 0);
  const existing = cart.find(c => c.id === id && c.size === size);
  if (existing) existing.qty += 1; else cart.push({ id, name: item.name, size, unit, qty: 1 });
  updateCart();
}
function removeFromCart(idx) { cart.splice(idx, 1); updateCart(); }
function calc() {
  const sub = cart.reduce((s, c) => s + c.unit * c.qty, 0);
  let pct = sub >= 500 ? 15 : sub >= 300 ? 10 : sub >= 150 ? 5 : 0;
  const discVal = sub * pct / 100, after = sub - discVal, tax = after * 0.14;
  return { sub, pct, discVal, tax, grand: after + tax };
}
function updateCart() {
  const box = document.getElementById('cartItems');
  box.innerHTML = cart.length ? cart.map((c, i) => `<div class="cart-item"><span>${c.name} (${c.size}) × ${c.qty}</span><span>${(c.unit*c.qty)} ج.م <button onclick="removeFromCart(${i})">✕</button></span></div>`).join('') : '<div class="empty-cart">السلة فارغة حالياً</div>';
  const { sub, pct, discVal, tax, grand } = calc();
  document.getElementById('sub').innerText = sub.toFixed(2) + ' ج.م';
  document.getElementById('discLabel').innerText = `الخصم (${pct}%):`;
  document.getElementById('disc').innerText = '-' + discVal.toFixed(2) + ' ج.م';
  document.getElementById('tax').innerText = tax.toFixed(2) + ' ج.م';
  document.getElementById('grand').innerText = grand.toFixed(2) + ' ج.م';
  const orderText = cart.length ? cart.map(c => `• ${c.name} (${c.size}) × ${c.qty} = ${c.unit*c.qty} ج.م`).join('\n') + `\n\n💰 الإجمالي: ${grand.toFixed(2)} ج.م` : 'مرحباً، أريد الطلب';
  document.getElementById('waLink').href = `https://wa.me/${WA_NUMBER}?text=${encodeURIComponent(orderText)}`;
}
async function checkout() {
  if (!cart.length) { alert('السلة فارغة!'); return; }
  const res = await fetch('/api/checkout', { method: 'POST', headers: {'Content-Type': 'application/json'}, body: JSON.stringify({ cart }) });
  const data = await res.json();
  alert(`🧾 فاتورة مطعم البيتزا\n------------------------\nالمجموع الفرعي: ${data.subtotal.toFixed(2)} ج.م\nالخصم (${data.discount_pct}%): ${data.discount_val.toFixed(2)} ج.م\nالضريبة (14%): ${data.tax.toFixed(2)} ج.م\n------------------------\n💰 الإجمالي المستحق: ${data.grand_total.toFixed(2)} ج.م\n\n📞 للتواصل: ${PHONE}`);
  cart = []; updateCart();
}
renderMenu(); updateCart();
</script>
</body>
</html>
"""

@app.route("/")
def index():
    return render_template_string(HTML, phone=PHONE, wa_number=WHATSAPP_NUMBER, menu=MENU, sizes=SIZES)

@app.route("/my_photo.jpg")
def photo():
    return send_from_directory(".", "my_photo.jpg")

@app.route("/api/checkout", methods=["POST"])
def api_checkout():
    cart = request.get_json().get("cart", [])
    subtotal = sum(item["unit"] * item["qty"] for item in cart)
    pct = 15 if subtotal >= 500 else 10 if subtotal >= 300 else 5 if subtotal >= 150 else 0
    disc = subtotal * pct / 100
    tax = (subtotal - disc) * 0.14
    return jsonify({"subtotal": subtotal, "discount_pct": pct, "discount_val": disc, "tax": tax, "grand_total": subtotal - disc + tax})

if __name__ == "__main__":
    port = int(os.environ.get("PORT", 5000))
    app.run(host="0.0.0.0", port=port)
