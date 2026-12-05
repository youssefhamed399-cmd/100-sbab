
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>100 سبب بحبك ❤️</title>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  min-height: 100vh;
  font-family: Tahoma, sans-serif;
  background: linear-gradient(135deg, #ffe0e9, #fff0f5, #fbd0df);
  display: flex;
  justify-content: center;
  align-items: center;
  text-align: center;
  overflow-x: hidden;
  color: #71384e;
}

.container {
  width: 90%;
  max-width: 430px;
  padding: 30px 20px;
  background: rgba(255,255,255,0.8);
  border-radius: 25px;
  box-shadow: 0 10px 35px #d78ba855;
  position: relative;
  z-index: 2;
}

h1 {
  color: #d34d80;
  font-size: 27px;
}

.subtitle {
  color: #9c637a;
  font-size: 15px;
}

.heart {
  font-size: 55px;
  margin: 15px;
  animation: beat 1s infinite;
}

@keyframes beat {
  50% { transform: scale(1.2); }
}

.card {
  background: #fff0f5;
  border: 2px dashed #e99ab8;
  border-radius: 20px;
  padding: 30px 15px;
  margin: 25px 0;
  min-height: 145px;
  display: flex;
  justify-content: center;
  align-items: center;
  font-size: 21px;
  line-height: 1.8;
  transition: 0.3s;
}

button {
  border: none;
  background: #d94f83;
  color: white;
  padding: 15px 30px;
  border-radius: 30px;
  font-size: 17px;
  cursor: pointer;
  box-shadow: 0 5px 15px #d94f8355;
}

button:hover {
  background: #bd386b;
  transform: scale(1.05);
}

.counter {
  margin-top: 20px;
  font-size: 14px;
  color: #a45b79;
}

.floating {
  position: fixed;
  bottom: -30px;
  font-size: 25px;
  animation: float 6s linear infinite;
  opacity: 0.6;
  pointer-events: none;
}

@keyframes float {
  to {
    transform: translateY(-110vh) rotate(360deg);
    opacity: 0;
  }
}
</style>
</head>

<body>

<div class="container">
  <div class="heart">❤️</div>

  <h1>100 سبب بحبك عشانهم</h1>

  <p class="subtitle">
    كل ضغطة هتكتشفي سبب جديد يخليكي تعرفي مكانتك عندي ❤️
  </p>

  <div class="card" id="reason">
    إنتِ مستعدة تعرفي أنا بحبك ليه؟ 🥹
  </div>

  <button onclick="nextReason()">
    اكتشفي سبب جديد ❤️
  </button>

  <div class="counter" id="counter">
    السبب 0 من 100
  </div>
</div>

<script>
const reasons = [
"عشان ضحكتك بتخلّي يومي أحلى.",
"عشان وجودك في حياتي نعمة.",
"عشان صوتك بيطمن قلبي.",
"عشان عيونك فيها حكايات بحب أتوه فيها.",
"عشان بتخليني أكون على طبيعتي.",
"عشان إنتِ أجمل صدفة في حياتي.",
"عشان كلامك مهما طال مش بمل منه.",
"عشان بحب تفاصيلك الصغيرة.",
"عشان وجودك بيهون عليا الدنيا.",
"عشان إنتِ الشخص اللي نفسي أكمل معاه عمري.",
"عشان قلبك الجميل.",
"عشان اهتمامك بيا.",
"عشان كل مرة بتخليني أحبك أكتر.",
"عشان بحب أشاركك يومي.",
"عشان إنتِ راحتي وأماني.",
"عشان بحلم بمستقبلنا سوا.",
"عشان حتى سكوتك بحبه.",
"عشان إنتِ مختلفة عن كل الناس.",
"عشان بحب أشوفك مبسوطة.",
"عشان اختياري ليكي بيتجدد كل يوم.",
"عشان وجودك بيخلّي للحياة معنى.",
"عشان تفاصيلك محفورة في قلبي.",
"عشان إنتِ أجمل حكاية حصلتلي.",
"عشان بحب أسمع منك كلمة بحبك.",
"عشان نفسي أفضل جنبك في كل مراحل عمرك.",
"عشان إنتِ صاحبتي وحبيبتي وشريكة عمري.",
"عشان ضحكتك بتنسيني تعبي.",
"عشان بحب غيرتك عليا.",
"عشان كل لحظة معاكي غالية.",
"عشان نفسي أكون سبب سعادتك.",
"عشان بحب أحكيلك كل حاجة.",
"عشان إنتِ أول حد بييجي في بالي.",
"عشان بحس إني محظوظ بيكي.",
"عشان بحب أحلامك وطموحاتك.",
"عشان نفسي أحقق معاكي أحلامنا.",
"عشان بحب حتى خناقنا لما نتصالح.",
"عشان إنتِ بيتي اللي برتاح فيه.",
"عشان كل يوم معاكي يستاهل.",
"عشان بحب شخصيتك.",
"عشان مش متخيل مستقبلي من غيرك.",
"عشان إنتِ حبيبتي مهما عدى الزمن.",
"عشان بحب أفتكر أول كلام بينا.",
"عشان وجودك أجمل هدية.",
"عشان بحب أشاركك أبسط تفاصيل يومي.",
"عشان إنتِ الأمان وسط زحمة الدنيا.",
"عشان نفسي أكبر معاكي.",
"عشان بحب لما تفرحي من قلبك.",
"عشان كل حاجة فيكي ليها مكانة عندي.",
"عشان إنتِ حبيبتي النهارده وبكرة وكل يوم.",
"عشان ببساطة... إنتِ إنتِ ❤️"
];

// تكرار الأسباب لإكمال 100 سبب
while (reasons.length < 100) {
  reasons.push(
    "عشان كل يوم باكتشف فيكي حاجة جديدة تخليني أحبك أكتر ❤️"
  );
}

let current = 0;

function nextReason() {
  if (current >= reasons.length) {
    document.getElementById("reason").innerHTML =
      "خلصت الأسباب الـ100... بس حبي ليكي ملوش آخر! ❤️";
    document.getElementById("counter").innerHTML =
      "100 سبب... وحب بلا نهاية ♾️";
    return;
  }

  document.getElementById("reason").innerHTML =
    reasons[current];

  current++;

  document.getElementById("counter").innerHTML =
    `السبب ${current} من 100`;

  createHeart();
}

function createHeart() {
  const heart = document.createElement("div");
  heart.className = "floating";
  heart.innerHTML = "❤️";
  heart.style.left = Math.random() * 100 + "vw";
  document.body.appendChild(heart);

  setTimeout(() => heart.remove(), 6000);
}
</script>

</body>
</html>
