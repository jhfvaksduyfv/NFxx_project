<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>UltimateFlange – Metallic Marketplace</title>

<style>
:root{
  --primary:#8fa3ad;        /* steel blue */
  --secondary:#5f6b73;      /* gunmetal */
  --accent:#cfd8dc;         /* brushed silver */
  --dark:#2b2f33;
  --bg:linear-gradient(180deg,#e6eaee,#cfd8dc);
  --card:linear-gradient(145deg,#f4f6f8,#c1c9cf);
}

*{margin:0;padding:0;box-sizing:border-box;font-family:Segoe UI,Arial}
body{background:var(--bg);color:#1e2226}

/* ===== METALLIC ANIMATION ===== */
.fade-up{animation:fadeUp .8s ease both}
@keyframes fadeUp{
  from{opacity:0;transform:translateY(25px)}
  to{opacity:1;transform:none}
}

/* ===== HEADER ===== */
header{
  position:sticky;top:0;z-index:100;
  background:linear-gradient(90deg,#f5f7f9,#d0d7dd);
  border-bottom:1px solid #aaa;
  box-shadow:0 4px 12px rgba(0,0,0,.15);
}
.topbar{display:flex;align-items:center;gap:20px;padding:14px 30px}
.logo{font-size:26px;font-weight:900;letter-spacing:1px;color:var(--secondary)}

.search{flex:1;display:flex;border-radius:10px;overflow:hidden;background:#fff}
.search input{flex:1;padding:12px;border:none;outline:none}
.search button{
  padding:12px 22px;border:none;
  background:linear-gradient(135deg,#7f8c8d,#b0bec5);
  color:#111;font-weight:700;cursor:pointer
}

.nav a{margin-left:18px;text-decoration:none;font-weight:600;color:#2b2f33}

/* ===== HERO ===== */
.hero{display:grid;grid-template-columns:260px 1fr;gap:20px;padding:30px}
.sidebar{
  background:var(--card);
  border-radius:14px;
  padding:16px;
  box-shadow:inset 0 0 10px rgba(255,255,255,.6),0 6px 14px rgba(0,0,0,.2)
}
.sidebar h3{margin-bottom:10px;color:#2b2f33}
.sidebar li{
  list-style:none;padding:10px;border-radius:8px;cursor:pointer;
  background:linear-gradient(145deg,#e0e5e8,#b8c1c7);
  margin-bottom:6px;font-weight:600
}
.sidebar li:hover{filter:brightness(1.1)}

.hero-main{
  border-radius:18px;padding:40px;color:#111;
  background:linear-gradient(135deg,#cfd8dc,#eceff1);
  box-shadow:inset 0 0 20px rgba(255,255,255,.7),0 10px 25px rgba(0,0,0,.25)
}
.hero-main h1{font-size:38px;color:#2b2f33}
.hero-main p{margin:12px 0 20px;color:#444}
.hero-main button{
  padding:12px 28px;border:none;border-radius:30px;
  background:linear-gradient(135deg,#616e77,#aeb8bf);
  color:#fff;font-weight:700;cursor:pointer
}

/* ===== PRODUCTS ===== */
.section{padding:40px 30px}
.section h2{margin-bottom:20px;color:#2b2f33}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:20px}
.card{
  background:var(--card);
  border-radius:16px;overflow:hidden;
  box-shadow:inset 0 0 8px rgba(255,255,255,.7),0 8px 18px rgba(0,0,0,.25);
  transition:.3s
}
.card:hover{transform:translateY(-6px) scale(1.02)}
.card img{width:100%;height:160px;object-fit:cover;filter:grayscale(20%)}
.card h4{padding:10px;color:#2b2f33}
.card button{
  width:100%;padding:12px;border:none;
  background:linear-gradient(135deg,#6d7c86,#b0bec5);
  color:#fff;font-weight:700;cursor:pointer
}

/* ===== RFQ ===== */
.rfq{
  margin:30px;background:var(--card);
  padding:25px;border-radius:16px;
  box-shadow:inset 0 0 10px rgba(255,255,255,.6),0 8px 18px rgba(0,0,0,.25)
}
.rfq input,.rfq textarea{
  width:100%;padding:12px;margin:8px 0;
  border-radius:8px;border:1px solid #999
}
.rfq button{
  padding:12px 26px;border:none;border-radius:30px;
  background:linear-gradient(135deg,#5f6b73,#9eaab2);
  color:#fff;font-weight:800
}

/* ===== FOOTER ===== */
footer{
  background:linear-gradient(90deg,#2b2f33,#42484d);
  color:#dfe5ea;text-align:center;padding:30px;margin-top:40px
}

/* ===== MODAL ===== */
#modal,#loginModal{display:none;position:fixed;inset:0;background:rgba(0,0,0,.6);align-items:center;justify-content:center}
.modal-box{
  background:var(--card);padding:20px;border-radius:16px;width:90%;max-width:380px;
  box-shadow:0 10px 30px rgba(0,0,0,.4)
}
.modal-box input,.modal-box textarea{width:100%;padding:10px;margin:6px 0}

@media(max-width:900px){.hero{grid-template-columns:1fr}}
</style>
</head>

<body>
<header class="fade-up">
<div class="topbar">
  <div class="logo">UltimateFlange</div>
  <div class="search">
    <input id="searchInput" placeholder="Search products">
    <button onclick="searchProduct()">Search</button>
  </div>
  <div class="nav">
    <a onclick="openLogin()">Sign In</a>
    <a onclick="guest()">Guest</a>
  </div>
</div>
</header>

<section class="hero fade-up">
<aside class="sidebar">
  <h3>Flange Types</h3>
  <li onclick="filter('weldneck')">Weld Neck Flange</li>
  <li onclick="filter('slipon')">Slip-On Flange</li>
  <li onclick="filter('lapjoint')">Lap Joint Flange</li>
  <li onclick="filter('blind')">Blind Flange</li>
  <li onclick="filter('socket')">Socket Weld Flange</li>
  <li onclick="filter('threaded')">Threaded Flange</li>

  <h3 style="margin-top:16px">Sizes (NPS)</h3>
  <li>1/2" – 2" N</li>
  <li>3" – 6" N</li>
  <li>8" – 12" N</li>
  <li>14" – 24" N</li>
  <li>26" – 48" N</li>
  <li>50" – 72" N</li>

  <h3 style="margin-top:16px">Material Types</h3>
  <li>Carbon Steel</li>
  <li>ASTM A105</li>
  <li>IS 2062</li>
  <li>GI (Galvanized Iron)</li>
  <li>Stainless Steel 304</li>
  <li>Stainless Steel 316</li>
</aside>

<div class="hero-main">
  <h1>Metallic B2B Trade Hub</h1>
  <p>Precision • Strength • Global Supply</p>
  <button>Get Started</button>
</div>
</section>

<section class="section fade-up">
<h2>Top Deals</h2>
<div class="grid" id="products">

  <div class="card" data-cat="weldneck">
    <img src="https://images.unsplash.com/photo-1581093588401-22d4b0b3a3d1">
    <h4>Weld Neck Flange</h4>
    <p style="padding:0 10px;font-size:14px;line-height:1.5">
      A weld neck flange (also known as a high‑hub or tapered hub flange) is designed for high‑pressure and high‑temperature applications. It is manufactured from a forged circular fitting with a long tapered hub and is butt‑welded to the pipe. This design allows stresses to be transferred evenly from the flange to the pipe, making it ideal for hostile environments and critical services. Weld neck flanges have been successfully used in systems with pressures up to 5,000 PSI.<br><br>
      <b>Sizes:</b> 1/2" – 72" N<br>
      <b>Materials:</b> Carbon Steel, ASTM A105, IS 2062
    </p>
    <button onclick="openModal('Weld Neck Flange')">Contact Supplier</button>
  </div>

  <div class="card" data-cat="slipon">
    <img src="https://images.unsplash.com/photo-1616628182509-8b0d6f2fa14a">
    <h4>Slip‑On Flange</h4>
    <p style="padding:0 10px;font-size:14px;line-height:1.5">
      A slip‑on flange slides over the pipe and is secured with fillet welds on both the inside and outside. It allows easy alignment during installation and provides a strong, leak‑proof seal for low‑to‑medium pressure piping systems such as water, oil, and gas lines. Slip‑on flanges are economical, simple to install, and available in a wide range of sizes and pressure ratings.<br><br>
      <b>Sizes:</b> 1/2" – 72" N<br>
      <b>Materials:</b> Carbon Steel, ASTM A105, GI
    </p>
    <button onclick="openModal('Slip‑On Flange')">Contact Supplier</button>
  </div>

  <div class="card" data-cat="lapjoint">
    <img src="https://images.unsplash.com/photo-1609750398216-1c2ef3c8d1d6">
    <h4>Lap Joint Flange</h4>
    <p style="padding:0 10px;font-size:14px;line-height:1.5">
      A lap joint flange consists of two components: a stub end welded to the pipe and a loose backing flange that rotates freely. This design allows easy bolt alignment and frequent dismantling, making it ideal for systems requiring regular maintenance. Lap joint flanges are cost‑effective for expensive alloys and are commonly used in low‑to‑moderate pressure applications.<br><br>
      <b>Sizes:</b> 1/2" – 72" N<br>
      <b>Materials:</b> Carbon Steel, SS 304, SS 316
    </p>
    <button onclick="openModal('Lap Joint Flange')">Contact Supplier</button>
  </div>

  <div class="card" data-cat="blind">
    <img src="https://images.unsplash.com/photo-1602526216034-bb2fa7c79c62">
    <h4>Blind Flange</h4>
    <p style="padding:0 10px;font-size:14px;line-height:1.5">
      A blind flange, also known as a closure plate flange, is used to terminate the end of a piping system. It has no bore, preventing flow through the pipe, and is commonly used for isolation, inspection, and future expansion of pipelines, valves, and pressure vessels. Blind flanges are suitable for high‑pressure applications and provide a secure sealing solution.<br><br>
      <b>Sizes:</b> 1/2" – 72" N<br>
      <b>Materials:</b> Carbon Steel, ASTM A105, IS 2062
    </p>
    <button onclick="openModal('Blind Flange')">Contact Supplier</button>
  </div>

  <div class="card" data-cat="socket">
    <img src="https://images.unsplash.com/photo-1584270354949-1f2a3b2c5d1e">
    <h4>Socket Weld Flange</h4>
    <p style="padding:0 10px;font-size:14px;line-height:1.5">
      Socket weld flanges are used to connect small‑diameter, high‑pressure pipelines. The pipe is inserted into the flange socket and secured with a fillet weld, providing excellent strength and leak resistance. These flanges allow easy access for inspection, cleaning, and modification, and are commonly used in steam, hydraulic, and chemical services.<br><br>
      <b>Sizes:</b> 1/2" – 4" N<br>
      <b>Materials:</b> Carbon Steel, ASTM A105
    </p>
    <button onclick="openModal('Socket Weld Flange')">Contact Supplier</button>
  </div>

  <div class="card" data-cat="threaded">
    <img src="https://images.unsplash.com/photo-1601597111441-2d1b9e3a5a7f">
    <h4>Threaded Flange</h4>
    <p style="padding:0 10px;font-size:14px;line-height:1.5">
      A threaded flange connects to a pipe using tapered threads, eliminating the need for welding. It is especially useful in explosive or highly flammable environments where welding is not feasible. For additional sealing, a seal weld may be applied. Threaded flanges are generally used for small‑diameter, low‑pressure piping systems.<br><br>
      <b>Sizes:</b> 1/2" – 4" N<br>
      <b>Materials:</b> Carbon Steel, GI
    </p>
    <button onclick="openModal('Threaded Flange')">Contact Supplier</button>
  </div>

</div>
</section>

<section class="rfq fade-up">
<h2>Request For Quotation</h2>
<input placeholder="Product name">
<textarea placeholder="Quantity & details"></textarea>
<button>Submit RFQ</button>
</section>

<footer>© 2025 UltimateFlange • Metallic B2B Marketplace</footer>

<!-- LOGIN MODAL -->
<div id="loginModal" onclick="closeLogin(event)">
  <div class="modal-box">
    <h3>Login</h3>
    <input id="loginEmail" placeholder="Email">
    <input id="loginPass" type="password" placeholder="Password">
    <button onclick="doLogin()" style="margin-top:10px;width:100%">Login</button>
  </div>
</div>

<!-- CONTACT MODAL -->
<div id="modal" onclick="closeModal(event)">
<div class="modal-box">
<h3 id="modalTitle"></h3>
<input placeholder="Your Name">
<input placeholder="Email">
<textarea placeholder="Requirement"></textarea>
<button onclick="sendInquiry()" style="margin-top:10px;width:100%">Send</button>
</div>
</div>

<script>
let logged=false;
const supplierHTML = `
  <div class="card" style="grid-column:1/-1">
    <h4 style="padding:10px">Supplier: Eternal Engineers</h4>
    <p style="padding:0 10px 10px;font-size:14px;line-height:1.5">
      <b>Company:</b> Eternal Engineers<br>
      <b>Specialization:</b> Industrial Flanges (Weld Neck, Slip-On, Blind, Lap Joint, Socket Weld, Threaded)<br>
      <b>Materials:</b> Carbon Steel, ASTM A105, IS 2062, Stainless Steel<br>
      <b>Website:</b> <a href="https://eternalengineers.com/" target="_blank">https://eternalengineers.com/</a>
    </p>
    <button onclick="openModal('Eternal Engineers – Flange Supplier')">Contact Supplier</button>
  </div>`;

function openLogin(){document.getElementById('loginModal').style.display='flex'}
function doLogin(){
  const email=document.getElementById('loginEmail').value;
  const pass=document.getElementById('loginPass').value;
  if(email && pass){logged=true;alert('Login successful');document.getElementById('loginModal').style.display='none'}
  else{alert('Enter email and password')}
}
function closeLogin(e){if(e.target.id==='loginModal')e.target.style.display='none'}
function login(){logged=true;alert("Signed in")}
function guest(){logged=true;alert("Guest mode enabled")}

function searchProduct(){
  if(!logged){alert("Login or Guest first");return}
  let val = searchInput.value.toLowerCase().trim();
  let found = false;
  document.querySelectorAll('.card').forEach(c=>{
    if(c.innerText.toLowerCase().includes(val) && val!==""){
      c.style.display="block";
      found = true;
    }else{
      c.style.display="none";
    }
  });

  const grid = document.getElementById('products');
  document.getElementById('supplierResult')?.remove();

  if(found){
    const div = document.createElement('div');
    div.id = 'supplierResult';
    div.innerHTML = supplierHTML;
    grid.appendChild(div);
  }else{
    alert("Product not available");
  }
}

function filter(cat){
  document.querySelectorAll('.card').forEach(c=>{
    c.style.display=c.dataset.cat===cat?"block":"none";
  })
}
function openModal(p){modal.style.display="flex";modalTitle.innerText=p}
function closeModal(e){if(e.target.id==="modal") modal.style.display="none"}
function sendInquiry(){alert("Inquiry sent successfully");modal.style.display="none"}
</script>
</body>
</html>
