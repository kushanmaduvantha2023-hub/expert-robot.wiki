<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>XITER TEAM STORE</title>
<style>
* { box-sizing: border-box; }
body { font-family: "Poppins", Arial, sans-serif; background-color: #0a0a0a; color: #fff; margin: 0; padding: 0; }

/* Header */
header { 
  background: linear-gradient(90deg, #007bff, #00ffff); 
  color: white; 
  text-align: center; 
  padding: 25px; 
  font-size: 26px; 
  font-weight: bold; 
  letter-spacing: 1px; 
  text-shadow: 0 0 10px #00ffff; 
  display: flex; 
  justify-content: center; 
  align-items: center; 
  gap: 15px; 
}
header img { 
  width: 60px; 
  height: 60px; 
  object-fit: cover; 
  border-radius: 50%; 
  border: 2px solid #fff; 
  box-shadow: 0 0 10px #00ffff; 
}

/* Nav */
nav { background-color: #111; text-align: center; padding: 10px; }
nav a { color: #00ffff; text-decoration: none; padding: 10px 15px; font-weight: bold; transition: 0.2s; }
nav a:hover { color: #fff; background-color: #00ffff33; border-radius: 5px; }

/* Hero */
.hero { 
  position: relative; 
  background: url("https://i.ibb.co/VQZfGmr/xiterteam-bg.jpg") center/cover no-repeat; 
  height: 250px; 
  display: flex; 
  justify-content: center; 
  align-items: center; 
  text-shadow: 0 0 10px black; 
  flex-direction: column; 
}
.hero-logo { 
  width: 80px; 
  height: 80px; 
  object-fit: cover; 
  border-radius: 50%; 
  border: 2px solid #00ffff; 
  margin-bottom: 10px; 
  box-shadow: 0 0 15px #00ffff; 
}
.hero h2 { 
  font-size: 40px; 
  color: #00ffff; 
  background: rgba(0,0,0,0.6); 
  padding: 15px 30px; 
  border-radius: 10px; 
  text-align: center; 
}

/* Products */
.container { max-width: 1100px; margin: 40px auto; display: flex; flex-wrap: wrap; justify-content: center; gap: 25px; }
.card { 
  background-color: #111; 
  border-radius: 12px; 
  box-shadow: 0 2px 10px rgba(0,0,0,0.5); 
  overflow: hidden; 
  width: 260px; 
  text-align: center; 
  border: 1px solid #00ffff40; 
  transition: transform 0.3s ease, box-shadow 0.3s ease; 
}
.card:hover,
.card:focus-within,
.card.touch-active {
  transform: scale(1.05) translateY(-5px);
  box-shadow: 0 8px 20px rgba(0,255,255,0.5);
  border-color: #00ffff;
}
.card img { 
  width: 100%; 
  height: 180px; 
  object-fit: contain; 
  background-color: #000; 
  transition: transform 0.3s ease;
}
.card:hover img,
.card.touch-active img {
  transform: scale(1.08);
}
.card h3 { color: #00ffff; margin: 10px 0 5px; }
.card p { color: #bbb; font-size: 14px; padding: 0 10px; }
.price { font-size: 16px; font-weight: bold; margin: 5px 0; color: #00ff88; }
.btn { 
  background-color: #00c853; 
  border: none; 
  color: white; 
  padding: 8px 12px; 
  border-radius: 6px; 
  cursor: pointer; 
  margin: 5px 3px; 
  transition: 0.2s; 
  font-size: 14px; 
}
.btn:hover { background-color: #009e47; }

/* Footer */
footer { background-color: #111; text-align: center; color: #aaa; padding: 15px; font-size: 14px; margin-top: 40px; border-top: 1px solid #00ffff33; }

/* Responsive */
@media (max-width: 600px) { 
  .hero h2 { font-size: 28px; padding: 10px 20px; } 
  .card { width: 90%; } 
  header img { width: 45px; height: 45px; } 
  .hero-logo { width: 60px; height: 60px; } 
}
</style>
</head>
<body>

<header>
  <img src="https://i.ibb.co/xSmc5v8W/IMG-20251227-WA0007.jpg" alt="XITER Logo">
  ⚡ XITER TEAM STORE ⚡
</header>

<nav>
  <a href="#">Home</a>
  <a href="#products">Products</a>
  <a href="#" id="contactBtn">Contact Us</a>
</nav>

<section id="products">
  <div class="container" id="productList"></div>
</section>

<footer>© 2026 XITER TEAM STORE | All Rights Reserved</footer>

<script>
const products = [
  {
    id: 1,
    name: "DRIP CLIENT",
    prices: [
      {days: 1, price: "LKR 550"},
      {days: 7, price: "LKR 1400"},
      {days: 15, price: "LKR 2000"},
      {days: 31, price: "LKR 2800"}
    ],
    image: "https://i.ibb.co/67GYqTbX/IMG-20251227-WA0007.jpg",
    description: "Premium cheat client with Aim Assist, ESP, and more."
  },
  {
    id: 2,
    name: "HG CHEATS",
    prices: [
      {days: 10, price: "LKR 1750"},
      {days: 31, price: "LKR 2900"}
    ],
    image: "https://i.ibb.co/4gsZrTmp/IMG-20251228-041553-017.jpg",
    description: "Advanced ESP & Aimbot tools for smooth gameplay."
  },
  {
    id: 3,
    name: "IOS FLORITE",
    prices: [
      {days: 1, price: "LKR 1000"},
      {days: 7, price: "LKR 2550"},
      {days: 31, price: "LKR 4100"}
    ],
    image: "https://i.ibb.co/CKP8x4cc/IMG-20251227-WA0008.jpg",
    description: "Exclusive iOS version – Anti-ban, high performance."
  },
  {
    id: 4,
    name: "PC FORE AIM",
    prices: [
      {days: 31, price: "LKR 3500"},
      {days: 365, price: "LKR 6500"}
    ],
    image: "https://i.ibb.co/hM3cVgx/pcaimbot.jpg",
    description: "Top tier PC-only aimbot and recoil control system."
  }
];

const whatsappNumbers = ["94767593724","94775098664"];
const email = "Xiterteam26@gmail.com";

const container = document.getElementById("productList");
products.forEach(p => {
  const card = document.createElement("div");
  card.className = "card";

  let priceButtons = "";
  p.prices.forEach(option => {
    priceButtons += `<button class="btn" onclick="buyNow(${p.id}, ${option.days})">${option.days} Day - ${option.price}</button>`;
  });

  card.innerHTML = `
    <img src="${p.image}" alt="${p.name}">
    <h3>${p.name}</h3>
    <p>${p.description}</p>
    <div>${priceButtons}</div>
  `;
  container.appendChild(card);
});

// Buy button function
function buyNow(productId, days) {
  const product = products.find(p => p.id === productId);
  const selectedOption = product.prices.find(p => p.days === days);
  const message = `Hello XITER TEAM 👋,%0AI want to buy *${product.name}* for ${selectedOption.price} (${selectedOption.days} Day)%0APlease send me payment details.`;
  // open WhatsApp link
  const url = `https://wa.me/${whatsappNumbers[0]}?text=${message}`;
  window.open(url, "_blank");
}

// Mobile touch animation
const allCards = document.querySelectorAll(".card");
allCards.forEach(card => {
  card.addEventListener("touchstart", () => { card.classList.add("touch-active"); });
  card.addEventListener("touchend", () => { setTimeout(() => { card.classList.remove("touch-active"); }, 500); });
});

// Contact popup
document.getElementById("contactBtn").addEventListener("click", (e) => {
  e.preventDefault();
  let contactMessage = `Contact XITER TEAM:\n\nWhatsApp 1: +94 76 759 3724\nWhatsApp 2: +94 77 509 8664\nEmail: ${email}`;
  alert(contactMessage);
});
</script>
</body>
</html>