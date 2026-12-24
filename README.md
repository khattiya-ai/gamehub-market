<!DOCTYPE html>
<html lang="th">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>GAMEHUB MARKET</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#0b1020;color:white;font-family:Arial,sans-serif}
header{background:#151d33;padding:18px 5%;display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:12px}
.logo{font-size:22px;font-weight:bold;color:#43d9ff}
button{background:#7655ff;color:white;border:0;padding:12px 18px;border-radius:9px;font-weight:bold;cursor:pointer}
main{max-width:1050px;margin:auto;padding:22px}
.hero{padding:45px 20px;background:linear-gradient(120deg,#30245f,#16445a);border-radius:18px;text-align:center}
.hero h1{font-size:30px}
.hero p{color:#d1d9ed}
.games,.products{display:grid;grid-template-columns:repeat(auto-fit,minmax(145px,1fr));gap:12px;margin-top:18px}
.game,.product{background:#17223a;padding:18px;border-radius:13px;border:1px solid #293653}
.game{text-align:center;cursor:pointer}
.game b{display:block;margin-top:8px}
input,select,textarea{width:100%;padding:13px;margin:7px 0;background:#17223a;color:white;border:1px solid #35415e;border-radius:9px}
textarea{min-height:80px}
.title{margin-top:32px}
.product small{color:#43d9ff}
.product p{color:#aab6d0;font-size:13px}
.price{color:#48e0a4;font-size:19px;font-weight:bold}
.formbox{display:none;background:#151d33;padding:20px;border-radius:15px;margin-top:20px}
.notice{background:#392e1a;color:#f8dfa7;padding:15px;border-radius:12px;margin-top:30px;font-size:13px}
footer{text-align:center;color:#8794b1;padding:25px}
</style>
</head>
<body>

<header>
<div class="logo">🎮 GAMEHUB MARKET</div>
<button onclick="openForm()">+ ลงประกาศขาย</button>
</header>

<main>
<section class="hero">
<h1>ตลาดกลางซื้อขายเกมออนไลน์</h1>
<p>ค้นหาเกมที่คุณชอบ เลือกดูประกาศ และลงขายได้ง่าย ๆ</p>
<button onclick="document.getElementById('market').scrollIntoView()">เลือกดูประกาศ</button>
</section>

<h2 class="title">🎯 หมวดหมู่เกม</h2>
<div class="games">
<div class="game" onclick="filterGame('Free Fire')">🔥<b>Free Fire</b></div>
<div class="game" onclick="filterGame('Honkai: Star Rail')">🚄<b>Honkai: Star Rail</b></div>
<div class="game" onclick="filterGame('Delta Force')">🎯<b>Delta Force</b></div>
<div class="game" onclick="filterGame('ROV')">⚔️<b>ROV</b></div>
<div class="game" onclick="filterGame('Genshin Impact')">✨<b>Genshin Impact</b></div>
</div>

<section class="formbox" id="formbox">
<h2>📝 ลงประกาศขาย</h2>
<form id="sellForm">
<label>เลือกเกม</label>
<select id="game" required>
<option value="">เลือกเกม</option>
<option>Free Fire</option>
<option>Honkai: Star Rail</option>
<option>Delta Force</option>
<option>ROV</option>
<option>Genshin Impact</option>
</select>
<label>ชื่อประกาศ</label>
<input id="name" placeholder="เช่น ไอดีตัวละครพร้อมเล่น" required>
<label>ราคา (บาท)</label>
<input id="price" type="number" min="1" placeholder="ระบุราคา" required>
<label>รายละเอียด</label>
<textarea id="detail" placeholder="รายละเอียดสินค้า"></textarea>
<label>ช่องทางติดต่อ</label>
<input id="contact" placeholder="เช่น LINE ID" required>
<button type="submit">บันทึกประกาศ</button>
<button type="button" onclick="closeForm()">ยกเลิก</button>
</form>
</section>

<h2 class="title" id="market">🛒 ประกาศซื้อขาย</h2>
<input id="search" placeholder="ค้นหาชื่อเกมหรือประกาศ..." oninput="showProducts()">
<select id="filter" onchange="showProducts()">
<option value="">ทุกเกม</option>
<option>Free Fire</option>
<option>Honkai: Star Rail</option>
<option>Delta Force</option>
<option>ROV</option>
<option>Genshin Impact</option>
</select>
<div class="products" id="products"></div>

<div class="notice">
⚠️ เว็บไซต์นี้เป็นต้นแบบสำหรับทดลอง ยังไม่มีระบบชำระเงินหรือระบบตัวกลาง ข้อมูลประกาศที่เพิ่มจะถูกเก็บไว้ในเบราว์เซอร์ของอุปกรณ์นี้เท่านั้น ไม่ได้เผยแพร่ให้ผู้ใช้อื่นเห็น ควรตรวจสอบข้อกำหนดของผู้พัฒนาเกมก่อนซื้อขายบัญชี
</div>
</main>

<footer>GAMEHUB MARKET © 2026</footer>

<script>
const sample=[
{game:"Free Fire",name:"ตัวอย่างประกาศ Free Fire",price:"ตัวอย่าง",detail:"ประกาศตัวอย่าง"},
{game:"Honkai: Star Rail",name:"ตัวอย่างประกาศ Honkai",price:"ตัวอย่าง",detail:"ประกาศตัวอย่าง"},
{game:"Delta Force",name:"ตัวอย่างประกาศ Delta Force",price:"ตัวอย่าง",detail:"ประกาศตัวอย่าง"},
{game:"ROV",name:"ตัวอย่างประกาศ ROV",price:"ตัวอย่าง",detail:"ประกาศตัวอย่าง"},
{game:"Genshin Impact",name:"ตัวอย่างประกาศ Genshin",price:"ตัวอย่าง",detail:"ประกาศตัวอย่าง"}
];

let listings=[];
try{
 listings=JSON.parse(localStorage.getItem("gamehubListings")||"[]");
 if(!Array.isArray(listings)) listings=[];
}catch(e){listings=[];}

function openForm(){
 document.getElementById("formbox").style.display="block";
}
function closeForm(){
 document.getElementById("formbox").style.display="none";
}
function filterGame(g){
 document.getElementById("filter").value=g;
 showProducts();
 document.getElementById("market").scrollIntoView();
}
function showProducts(){
 const q=document.getElementById("search").value.toLowerCase();
 const g=document.getElementById("filter").value;
 const data=[...listings,...sample].filter(x=>
 (!g||x.game===g)&&
 (x.name.toLowerCase().includes(q)||x.game.toLowerCase().includes(q))
 );
 const area=document.getElementById("products");
 area.replaceChildren();
 if(!data.length){
  area.textContent="ไม่พบประกาศ";
  return;
 }
 data.forEach(x=>{
  const card=document.createElement("div");
  card.className="product";
  const game=document.createElement("small");
  game.textContent=x.game;
  const name=document.createElement("h3");
  name.textContent=x.name;
  const detail=document.createElement("p");
  detail.textContent=x.detail||"ไม่มีรายละเอียด";
  const price=document.createElement("div");
  price.className="price";
  price.textContent=typeof x.price==="number"?"฿"+x.price.toLocaleString("th-TH") : x.price;
  card.append(game,name,detail,price);
  if(x.contact){
   const contact=document.createElement("p");
   contact.textContent="ติดต่อ: "+x.contact;
   card.append(contact);
  }
  area.append(card);
 });
}
document.getElementById("sellForm").addEventListener("submit",function(e){
 e.preventDefault();
 const item={
 game:document.getElementById("game").value,
 name:document.getElementById("name").value.trim(),
 price:Number(document.getElementById("price").value),
 detail:document.getElementById("detail").value.trim(),
 contact:document.getElementById("contact").value.trim()
 };
 if(!item.game||!item.name||!item.price||item.price<1||!item.contact)return;
 listings.unshift(item);
 try{
  localStorage.setItem("gamehubListings",JSON.stringify(listings));
 }catch(err){
  alert("พื้นที่จัดเก็บเต็ม ไม่สามารถบันทึกได้");
  listings.shift();
  return;
 }
 this.reset();
 closeForm();
 showProducts();
 alert("บันทึกประกาศในอุปกรณ์นี้แล้ว");
});
showProducts();
</script>
</body>
</html>
