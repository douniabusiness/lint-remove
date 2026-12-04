<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>DY SHOP | آلة إزالة الوبر</title>

<style>
*{box-sizing:border-box}
body{
  margin:0;
  font-family:Arial,Tahoma,sans-serif;
  background:#f7f7fb;
  color:#202033;
}
header{
  background:#17172b;
  color:white;
  padding:20px;
  text-align:center;
}
.logo{font-size:28px;font-weight:900;letter-spacing:2px}
header p{margin:8px 0 0;color:#d8d8e8}
.container{max-width:950px;margin:auto;padding:20px}
.hero{
  display:grid;
  grid-template-columns:1fr 1fr;
  gap:25px;
  align-items:center;
  background:white;
  padding:25px;
  border-radius:24px;
  box-shadow:0 10px 35px #17172b12;
}
.product-image{
  min-height:300px;
  border-radius:20px;
  background:linear-gradient(135deg,#e8e7ff,#f8e9f2);
  display:flex;
  align-items:center;
  justify-content:center;
  text-align:center;
  padding:20px;
  font-size:75px;
}
h1{font-size:32px;line-height:1.4;margin:0 0 12px}
.subtitle{color:#666;line-height:1.8}
.price{font-size:30px;color:#6c4ce3;font-weight:bold;margin:15px 0}
.old-price{font-size:17px;color:#999;text-decoration:line-through}
.offer{
  background:#f0edff;
  color:#5b3cc4;
  padding:12px;
  border-radius:12px;
  line-height:1.7;
  margin:15px 0;
}
.features{line-height:2.2;padding-right:20px}
.order{
  background:white;
  margin-top:25px;
  padding:25px;
  border-radius:24px;
  box-shadow:0 10px 35px #17172b12;
}
.order h2{margin-top:0}
.grid{
  display:grid;
  grid-template-columns:1fr 1fr;
  gap:15px;
}
label{display:block;font-weight:bold;margin-bottom:7px}
input,select,textarea{
  width:100%;
  padding:14px;
  border:1px solid #ddd;
  border-radius:12px;
  font-size:16px;
  background:white;
}
textarea{resize:vertical;min-height:90px}
.full{grid-column:1/-1}
.total{
  margin-top:20px;
  padding:18px;
  background:#f3f0ff;
  border-radius:15px;
  display:flex;
  justify-content:space-between;
  font-size:20px;
  font-weight:bold;
}
button{
  width:100%;
  border:0;
  padding:17px;
  border-radius:14px;
  background:#6c4ce3;
  color:white;
  font-size:19px;
  font-weight:bold;
  cursor:pointer;
  margin-top:18px;
}
button:disabled{opacity:.6;cursor:wait}
#message{
  margin-top:15px;
  text-align:center;
  line-height:1.8;
  font-weight:bold;
}
footer{text-align:center;color:#777;padding:25px}
@media(max-width:650px){
  .hero{grid-template-columns:1fr;padding:16px}
  .product-image{min-height:220px}
  h1{font-size:26px}
  .grid{grid-template-columns:1fr}
  .container{padding:12px}
  .order{padding:18px}
}
</style>
</head>

<body>

<header>
  <div class="logo">DY SHOP</div>
  <p>اختيارك الذكي للعناية بالملابس</p>
</header>

<main class="container">

  <section class="hero">
    <div class="product-image">
      <!-- بدلي هاد الرسم بصورة المنتج ديالك -->
      <div>
        <div>🧥</div>
        <div style="font-size:16px">صورة المنتج هنا</div>
      </div>
    </div>

    <div>
      <h1>رجّع ملابسك بحال جديدة!</h1>
      <p class="subtitle">
        آلة إزالة الوبر من الملابس، كتعاونك تحيدي الوبر والزغب
        وتخلي الملابس ديالك بمظهر مرتب ونظيف.
      </p>

      <div class="price">
        150 درهم
        <span class="old-price">مع التوصيل</span>
      </div>

      <div class="offer">
        🎁 عرض خاص: تخفيض 10% ابتداءً من جوج قطع!
        <br>
        ثمن القطعة كيولي 135 درهم.
      </div>

      <ul class="features">
        <li>سهلة الاستعمال</li>
        <li>مناسبة للعناية بالملابس</li>
        <li>الدفع عند الاستلام</li>
        <li>التوصيل داخل الثمن</li>
      </ul>
    </div>
  </section>

  <section class="order" id="order">
    <h2>طلبي دابا</h2>
    <p class="subtitle">عمّري المعلومات ديالك باش نأكدو الطلب.</p>

    <form id="orderForm">
      <div class="grid">

        <div>
          <label for="name">الاسم الكامل</label>
          <input id="name" required autocomplete="name">
        </div>

        <div>
          <label for="phone">رقم الهاتف</label>
          <input id="phone" type="tel" required
                 autocomplete="tel" placeholder="06XXXXXXXX">
        </div>

        <div>
          <label for="city">المدينة</label>
          <input id="city" required>
        </div>

        <div>
          <label for="quantity">الكمية</label>
          <select id="quantity">
            <option value="1">1 قطعة</option>
            <option value="2">2 قطع</option>
            <option value="3">3 قطع</option>
            <option value="4">4 قطع</option>
            <option value="5">5 قطع</option>
          </select>
        </div>

        <div class="full">
          <label for="address">العنوان بالتفصيل</label>
          <textarea id="address" required
            placeholder="الحي، الزنقة، رقم الدار..."></textarea>
        </div>

      </div>

      <div class="total">
        <span>المجموع:</span>
        <span id="total">150 درهم</span>
      </div>

      <button id="submitBtn" type="submit">
        تأكيد الطلب
      </button>

      <div id="message"></div>
    </form>
  </section>

</main>

<footer>
  DY SHOP © جميع الحقوق محفوظة
</footer>

<script>
const SCRIPT_URL =
  "PASTE_YOUR_APPS_SCRIPT_WEB_APP_URL";

const quantityInput = document.getElementById("quantity");
const totalElement = document.getElementById("total");
const form = document.getElementById("orderForm");
const button = document.getElementById("submitBtn");
const message = document.getElementById("message");

function calculateTotal(quantity){
  const price = quantity >= 2 ? 135 : 150;
  return price * quantity;
}

function updateTotal(){
  const quantity = Number(quantityInput.value);
  totalElement.textContent =
    calculateTotal(quantity) + " درهم";
}

quantityInput.addEventListener("change", updateTotal);
updateTotal();

form.addEventListener("submit", async function(event){
  event.preventDefault();

  if(SCRIPT_URL.includes("PASTE_YOUR")){
    message.textContent =
      "خاصك تزيدي رابط Google Apps Script أولاً.";
    return;
  }

  const quantity = Number(quantityInput.value);
  const total_amount = calculateTotal(quantity);

  const order = {
    customer_name: document.getElementById("name").value.trim(),
    customer_phone: document.getElementById("phone").value.trim(),
    city: document.getElementById("city").value.trim(),
    address: document.getElementById("address").value.trim(),
    sku: "mzs",
    variation: "",
    quantity: quantity,
    total_amount: total_amount
  };

  button.disabled = true;
  button.textContent = "جاري إرسال الطلب...";
  message.textContent = "";

  try {
    await fetch(SCRIPT_URL, {
      method: "POST",
      mode: "no-cors",
      headers: {
        "Content-Type": "text/plain;charset=utf-8"
      },
      body: JSON.stringify(order)
    });

    message.textContent =
      "تم إرسال الطلب. غادي يتم التواصل معك لتأكيد المعلومات.";

    form.reset();
    updateTotal();

  } catch(error) {
    message.textContent =
      "وقع مشكل فالإرسال. عاودي المحاولة من فضلك.";
  }

  button.disabled = false;
  button.textContent = "تأكيد الطلب";
});
</script>

</body>
</html>
