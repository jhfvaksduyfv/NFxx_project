<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>UltimateFlange | Global Industrial RFQ Hub</title>

<script src="https://cdn.tailwindcss.com"></script>
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">

<style>
:root {
  --primary: #0f172a;
  --accent: #3b82f6;
  --glass: rgba(255, 255, 255, 0.9);
}

body {
  background-color: #f8fafc;
  font-family: 'Inter', -apple-system, sans-serif;
  color: #1e293b;
  scroll-behavior: smooth;
}

header {
  backdrop-filter: blur(12px);
  -webkit-backdrop-filter: blur(12px);
  background: var(--glass);
  border-bottom: 1px solid rgba(226, 232, 240, 0.8);
}

.hero-gradient {
  background: linear-gradient(135deg, #0f172a 0%, #1e293b 100%);
}

.product-card {
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
  border: 1px solid #e2e8f0;
}

.product-card:hover {
  transform: translateY(-8px);
  box-shadow: 0 20px 25px -5px rgb(0 0 0 / 0.1);
  border-color: var(--accent);
}

#toast {
  transition: all 0.4s ease;
  transform: translateY(100px);
  opacity: 0;
}

#toast.show {
  transform: translateY(0);
  opacity: 1;
}

.suggestion-bubble {
    transition: all 0.3s ease;
    border: 1px solid #e2e8f0;
    white-space: nowrap;
}

.suggestion-bubble:hover {
    background-color: var(--accent);
    color: white;
    transform: translateY(-2px);
    box-shadow: 0 4px 12px rgba(59, 130, 246, 0.2);
}

.value-card {
    background: white;
    padding: 2rem;
    border-radius: 1.5rem;
    border: 1px solid #f1f5f9;
    transition: all 0.3s ease;
}

.value-card:hover {
    border-color: var(--accent);
    box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.05);
}
</style>
</head>

<body class="overflow-x-hidden">

<!-- Access Choice Modal -->
<div id="authModal" class="fixed inset-0 z-[200] hidden bg-slate-900/60 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="bg-white rounded-[2.5rem] w-full max-w-md shadow-2xl overflow-hidden animate-in fade-in zoom-in duration-300">
        <div class="p-8 text-center border-b border-slate-50">
            <div class="w-16 h-16 bg-blue-100 text-blue-600 rounded-2xl flex items-center justify-center text-2xl mx-auto mb-4">
                <i class="fa-solid fa-user-shield"></i>
            </div>
            <h2 class="text-2xl font-black text-slate-900">Access Portal</h2>
            <p class="text-slate-500 text-sm">Sign in to request technical quotations</p>
        </div>
        <div class="p-8 space-y-4">
            <input id="userNameInput" type="text" placeholder="Enter Name or Company" 
                class="w-full bg-slate-50 border border-slate-200 rounded-xl py-4 px-5 outline-none focus:ring-2 focus:ring-blue-500 font-medium">
            
            <button onclick="login('member')" class="w-full py-4 bg-slate-900 text-white rounded-xl font-bold hover:bg-slate-800 transition-all">
                Sign In as Member
            </button>
            <button onclick="login('visitor')" class="w-full py-4 bg-blue-600 text-white rounded-xl font-bold hover:bg-blue-700 transition-all">
                Continue as Visitor
            </button>
        </div>
    </div>
</div>

<!-- Notification Toast -->
<div id="toast" class="fixed bottom-8 right-8 z-[1000] px-6 py-4 rounded-xl shadow-2xl flex items-center gap-3 text-white font-medium">
    <i id="toastIcon" class="fa-solid"></i>
    <span id="toastMsg"></span>
</div>

<!-- Navigation -->
<header class="sticky top-0 z-50">
    <div class="max-w-7xl mx-auto px-4 h-20 flex items-center justify-between gap-8">
        <div class="flex items-center gap-2 cursor-pointer" onclick="resetView()">
            <div class="w-10 h-10 bg-slate-900 rounded-lg flex items-center justify-center text-white">
                <i class="fa-solid fa-gears"></i>
            </div>
            <span class="text-2xl font-black tracking-tight text-slate-900">Ultimate<span class="text-blue-600">Flange</span></span>
        </div>

        <div class="flex-1 max-w-xl hidden md:flex">
            <div class="relative w-full">
                <input id="searchInput" type="text" placeholder="Search catalog for components..." 
                    class="w-full bg-slate-100 border-none rounded-xl py-3 pl-12 pr-4 focus:ring-2 focus:ring-blue-500 outline-none">
                <i class="fa-solid fa-search absolute left-4 top-1/2 -translate-y-1/2 text-slate-400"></i>
            </div>
        </div>

        <div id="headerActions" class="flex items-center gap-4">
            <button onclick="showAuthModal()" class="bg-blue-600 text-white px-6 py-2.5 rounded-xl font-bold shadow-lg hover:bg-blue-700 transition-all">
                Get Started
            </button>
        </div>
    </div>
</header>

<main>
    <!-- Hero Section -->
    <section class="hero-gradient py-24 px-4">
        <div class="max-w-7xl mx-auto text-center text-white">
            <h1 class="text-5xl lg:text-7xl font-black mb-6 tracking-tight">The Precision Flange <br><span class="text-blue-500">Marketplace</span></h1>
            <p class="text-slate-400 text-lg max-w-2xl mx-auto mb-10 leading-relaxed">Connect with high-capacity fabrication workshops. Streamlined Request for Quotation (RFQ) system for critical pipeline infrastructure.</p>
            <div class="flex justify-center gap-4">
                <button onclick="scrollToProducts()" class="bg-blue-600 px-10 py-4 rounded-xl font-bold hover:scale-105 transition-transform">Browse Components</button>
                <button onclick="document.getElementById('commitment').scrollIntoView()" class="bg-white/10 border border-white/20 backdrop-blur px-10 py-4 rounded-xl font-bold">Why Choose Us</button>
            </div>
        </div>
    </section>

    <!-- Core Commitments / Website Details -->
    <section id="commitment" class="max-w-7xl mx-auto py-24 px-4">
        <div class="text-center mb-16">
            <h2 class="text-3xl md:text-4xl font-black text-slate-900 mb-4">Why UltimateFlange?</h2>
            <div class="w-20 h-1.5 bg-blue-600 mx-auto rounded-full"></div>
        </div>
        <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="value-card">
                <div class="w-14 h-14 bg-blue-50 text-blue-600 rounded-2xl flex items-center justify-center text-2xl mb-6">
                    <i class="fa-solid fa-medal"></i>
                </div>
                <h4 class="text-xl font-black text-slate-900 mb-3">Top-Tier Workshops</h4>
                <p class="text-slate-500 text-sm leading-relaxed">We only partner with ISO-certified workshops that pass our rigorous 50-point quality fabrication assessment.</p>
            </div>
            <div class="value-card">
                <div class="w-14 h-14 bg-green-50 text-green-600 rounded-2xl flex items-center justify-center text-2xl mb-6">
                    <i class="fa-solid fa-clock-rotate-left"></i>
                </div>
                <h4 class="text-xl font-black text-slate-900 mb-3">On-Time Delivery</h4>
                <p class="text-slate-500 text-sm leading-relaxed">Our smart logistics tracking ensures that 98% of all quotations result in projects delivered within the agreed timeline.</p>
            </div>
            <div class="value-card">
                <div class="w-14 h-14 bg-purple-50 text-purple-600 rounded-2xl flex items-center justify-center text-2xl mb-6">
                    <i class="fa-solid fa-microscope"></i>
                </div>
                <h4 class="text-xl font-black text-slate-900 mb-3">Precision Engineered</h4>
                <p class="text-slate-500 text-sm leading-relaxed">Advanced CAD-driven fabrication ensures every flange meets exact ASME and international standard tolerances.</p>
            </div>
        </div>
    </section>

    <!-- Catalog Section -->
    <section class="bg-slate-50 py-24 px-4" id="productSection">
        <div class="max-w-7xl mx-auto">
            <div class="mb-12">
                <h2 class="text-3xl font-black text-slate-900 mb-2">Technical Catalog</h2>
                <p class="text-slate-500 mb-8 font-medium">Verified components available for immediate RFQ</p>
                
                <div class="flex flex-wrap items-center gap-3">
                    <button onclick="applySuggestion('Weld Neck')" class="suggestion-bubble px-6 py-3 bg-white rounded-full text-sm font-bold text-slate-700 shadow-sm">Weld Neck</button>
                    <button onclick="applySuggestion('Slip-On')" class="suggestion-bubble px-6 py-3 bg-white rounded-full text-sm font-bold text-slate-700 shadow-sm">Slip-On</button>
                    <button onclick="applySuggestion('Blind')" class="suggestion-bubble px-6 py-3 bg-white rounded-full text-sm font-bold text-slate-700 shadow-sm">Blind Flange</button>
                </div>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8" id="products">
                <!-- Weld Neck -->
                <div class="product-card bg-white rounded-3xl overflow-hidden cursor-pointer" onclick="openProduct(0)">
                    <div class="h-56 bg-slate-100 overflow-hidden">
                        <img src="https://hardhatengineer.com/wp-content/uploads/2018/01/orifice-flange.png" class="w-full h-full object-cover">
                    </div>
                    <div class="p-8">
                        <h3 class="text-xl font-black text-slate-900 mb-2">Weld Neck Flange</h3>
                        <p class="text-slate-500 text-sm mb-6">Optimized for high-pressure & temperature fluctuations.</p>
                        <span class="text-blue-600 font-bold text-[10px] uppercase bg-blue-50 px-3 py-1.5 rounded-lg">RFQ Available</span>
                    </div>
                </div>

                <!-- Slip-On -->
                <div class="product-card bg-white rounded-3xl overflow-hidden cursor-pointer" onclick="openProduct(1)">
                    <div class="h-56 bg-slate-100 overflow-hidden">
                        <img src="https://themetalsfactory.com/wp-content/uploads/2018/11/Stainless-Steel-Slip-on-Flanges-Manufacturers-Suppliers-Exporters.jpg" class="w-full h-full object-cover">
                    </div>
                    <div class="p-8">
                        <h3 class="text-xl font-black text-slate-900 mb-2">Slip-On Flange</h3>
                        <p class="text-slate-500 text-sm mb-6">Ideal for low-pressure applications and space constraints.</p>
                        <span class="text-blue-600 font-bold text-[10px] uppercase bg-blue-50 px-3 py-1.5 rounded-lg">RFQ Available</span>
                    </div>
                </div>

                <!-- Blind -->
                <div class="product-card bg-white rounded-3xl overflow-hidden cursor-pointer" onclick="openProduct(2)">
                    <div class="h-56 bg-slate-100 overflow-hidden">
                        <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRtIdpVA1f4EovRdzQ7U6uA-5iHp0ZI2x0vJA&s" class="w-full h-full object-cover">
                    </div>
                    <div class="p-8">
                        <h3 class="text-xl font-black text-slate-900 mb-2">Blind Flange</h3>
                        <p class="text-slate-500 text-sm mb-6">Standard isolation solution for system maintenance.</p>
                        <span class="text-blue-600 font-bold text-[10px] uppercase bg-blue-50 px-3 py-1.5 rounded-lg">RFQ Available</span>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Expanded Knowledge Hub -->
    <section class="bg-slate-900 py-24 px-4 text-white">
        <div class="max-w-7xl mx-auto">
            <h2 class="text-3xl font-black mb-16 text-center">Industrial Knowledge Hub</h2>
            <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-8">
                <div class="p-6 border border-slate-800 rounded-3xl">
                    <h4 class="text-blue-400 font-bold mb-3">Pressure Ratings</h4>
                    <p class="text-slate-400 text-xs leading-relaxed">Ratings range from Class 150 to 2500. Choosing the correct rating ensures safety under specific PSI/Bar conditions.</p>
                </div>
                <div class="p-6 border border-slate-800 rounded-3xl">
                    <h4 class="text-blue-400 font-bold mb-3">Face Types</h4>
                    <p class="text-slate-400 text-xs leading-relaxed">Common faces include Flat Face (FF), Raised Face (RF), and Ring Type Joint (RTJ) for heavy duty sealing.</p>
                </div>
                <div class="p-6 border border-slate-800 rounded-3xl">
                    <h4 class="text-blue-400 font-bold mb-3">Forging Standards</h4>
                    <p class="text-slate-400 text-xs leading-relaxed">Forged flanges provide better grain structure and durability compared to cast or plate-cut alternatives.</p>
                </div>
                <div class="p-6 border border-slate-800 rounded-3xl">
                    <h4 class="text-blue-400 font-bold mb-3">Coating & Protection</h4>
                    <p class="text-slate-400 text-xs leading-relaxed">Anti-rust oil, yellow paint, or galvanization (hot-dip) are standard for preventing oxidative corrosion.</p>
                </div>
            </div>
            
            <!-- More Details "Know About More" -->
            <div class="mt-16 bg-slate-800/50 p-10 rounded-[2.5rem] border border-slate-800">
                <h3 class="text-2xl font-black mb-6">Detailed Technical Insights</h3>
                <div class="grid md:grid-cols-2 gap-8 text-sm">
                    <div>
                        <h5 class="font-bold text-white mb-2">Why Weld Neck over Slip-On?</h5>
                        <p class="text-slate-400 mb-4">Weld neck flanges have a long tapered hub and are used for high pressure, sub-zero or elevated temperatures. They are butt-welded to the pipe, providing an exceptionally strong joint resistant to shock.</p>
                        <h5 class="font-bold text-white mb-2">Materials & Metallurgy</h5>
                        <p class="text-slate-400">Carbon Steel (ASTM A105) is the industry standard for general high-temperature service. For acidic environments, Stainless Steel (304L/316L) is essential to prevent pitting and corrosion.</p>
                    </div>
                    <div>
                        <h5 class="font-bold text-white mb-2">Tolerance & Compliance</h5>
                        <p class="text-slate-400 mb-4">UltimateFlange verifies that all workshop outputs comply with ASME B16.5, DIN, or JIS standards. Dimensional accuracy is checked for bolt-hole alignment and face finish smoothness (measured in AARH).</p>
                        <h5 class="font-bold text-white mb-2">Global Logistics</h5>
                        <p class="text-slate-400">Our platform manages international shipping certifications (Origin certificates, Mill Test Reports) ensuring seamless border clearance for bulk orders.</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Verified Partners Section (Bottom) -->
    <section class="py-24 px-4 bg-white">
        <div class="max-w-7xl mx-auto">
            <h2 class="text-3xl font-black text-center mb-16 text-slate-900">Our Platinum Workshops</h2>
            <div class="flex justify-center">
                <div class="max-w-3xl w-full bg-slate-50 p-10 rounded-[3rem] border border-slate-200 flex flex-col md:flex-row items-center gap-10">
                    <div class="w-32 h-32 bg-slate-900 rounded-full flex-shrink-0 flex items-center justify-center text-white text-4xl font-black">
                        SS
                    </div>
                    <div>
                        <div class="flex items-center gap-3 mb-2">
                            <h3 class="text-2xl font-black text-slate-900">S.S. Enterprise</h3>
                            <span class="bg-blue-600 text-white text-[10px] px-2 py-1 rounded-full font-bold">VETTED</span>
                        </div>
                        <p class="text-slate-500 mb-6 leading-relaxed italic">
                            A premier workshop specializing in the precision fabrication of heavy-duty industrial flanges. With a focus on S.S. (Stainless Steel) and Carbon alloys, they provide high-volume production for oil & gas, pharmaceutical, and chemical sectors.
                        </p>
                        <div class="flex flex-wrap gap-3">
                            <span class="px-4 py-2 bg-white rounded-xl text-xs font-bold border border-slate-200">ISO 9001:2015</span>
                            <span class="px-4 py-2 bg-white rounded-xl text-xs font-bold border border-slate-200">ASME Certified</span>
                            <span class="px-4 py-2 bg-white rounded-xl text-xs font-bold border border-slate-200">Rapid Prototyping</span>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>
</main>

<!-- RFQ Modal -->
<div id="rfqModal" class="fixed inset-0 z-[110] hidden bg-slate-900/80 backdrop-blur-md items-center justify-center p-4">
    <div class="bg-white rounded-[2.5rem] w-full max-w-6xl shadow-2xl relative overflow-hidden flex flex-col md:flex-row max-h-[95vh] animate-in slide-in-from-bottom-8 duration-500">
        
        <!-- Left: Details -->
        <div class="w-full md:w-1/2 bg-slate-50 p-8 md:p-12 overflow-y-auto">
            <button onclick="closeModal()" class="md:hidden absolute top-4 right-4 text-slate-400"><i class="fa-solid fa-xmark text-xl"></i></button>
            <img id="modalImg" src="" class="w-full h-72 object-cover rounded-3xl mb-8 shadow-xl">
            <h3 id="modalTitle" class="text-3xl font-black text-slate-900 mb-4">Product Name</h3>
            <p id="modalDesc" class="text-slate-500 mb-8 leading-relaxed">Detailed technical description.</p>
            
            <div class="grid grid-cols-2 gap-4">
                <div class="p-4 bg-white rounded-2xl border border-slate-100">
                    <span class="text-[10px] font-black uppercase text-slate-400 block mb-1">Standard</span>
                    <span class="font-bold text-slate-900">ASME B16.5</span>
                </div>
                <div class="p-4 bg-white rounded-2xl border border-slate-100">
                    <span class="text-[10px] font-black uppercase text-slate-400 block mb-1">Workshop</span>
                    <span class="font-bold text-blue-600">S.S. Enterprise</span>
                </div>
            </div>
        </div>

        <!-- Right: Form -->
        <div class="w-full md:w-1/2 p-8 md:p-12 overflow-y-auto relative border-l border-slate-100">
            <button onclick="closeModal()" class="hidden md:block absolute top-8 right-8 text-slate-400 hover:text-slate-900"><i class="fa-solid fa-xmark text-2xl"></i></button>
            
            <h4 class="text-2xl font-black text-slate-900 mb-8">Request for Quotation</h4>
            
            <div class="space-y-6">
                <div>
                    <label class="text-xs font-black uppercase text-slate-400 mb-2 block">Allocated Supplier</label>
                    <div class="p-4 bg-blue-50 border-2 border-blue-500 rounded-2xl flex items-center justify-between">
                        <div class="flex items-center gap-4">
                            <div class="w-10 h-10 bg-slate-900 rounded-full flex items-center justify-center text-white text-xs font-bold">SS</div>
                            <span class="font-bold text-slate-900">S.S. Enterprise Workshop</span>
                        </div>
                        <i class="fa-solid fa-check-circle text-blue-600"></i>
                    </div>
                </div>

                <div class="grid grid-cols-2 gap-4">
                    <div>
                        <label class="text-xs font-black uppercase text-slate-400 mb-2 block">Quantity (Units)</label>
                        <input type="number" id="qty" value="10" class="w-full p-4 bg-slate-50 rounded-xl outline-none ring-1 ring-slate-200 focus:ring-2 focus:ring-blue-500 font-bold">
                    </div>
                    <div>
                        <label class="text-xs font-black uppercase text-slate-400 mb-2 block">Grade Selection</label>
                        <select class="w-full p-4 bg-slate-50 rounded-xl outline-none ring-1 ring-slate-200 font-bold">
                            <option>Carbon Steel A105</option>
                            <option>Stainless Steel 304L</option>
                            <option>Stainless Steel 316L</option>
                        </select>
                    </div>
                </div>

                <div>
                    <label class="text-xs font-black uppercase text-slate-400 mb-2 block">Technical Notes</label>
                    <textarea placeholder="Specify pressure class, face finish, or custom dimensions..." class="w-full p-4 bg-slate-50 rounded-xl outline-none ring-1 ring-slate-200 h-28 focus:ring-2 focus:ring-blue-500"></textarea>
                </div>

                <button onclick="sendRFQ()" class="w-full py-5 bg-blue-600 text-white rounded-2xl font-black text-lg shadow-xl shadow-blue-200 hover:bg-blue-700 transition-all">
                    SEND QUOTATION REQUEST
                </button>
            </div>
        </div>
    </div>
</div>

<script>
let authData = { name: null, mode: null };

const products = [
    { name: "Weld Neck Flange", desc: "Forged high-pressure tapered hub design for severe service conditions in heavy industry pipelines.", img: "https://hardhatengineer.com/wp-content/uploads/2018/01/orifice-flange.png" },
    { name: "Slip-On Flange", desc: "Easily aligned and welded sliding-fit flange, best for low-to-medium pressure non-critical lines.", img: "https://themetalsfactory.com/wp-content/uploads/2018/11/Stainless-Steel-Slip-on-Flanges-Manufacturers-Suppliers-Exporters.jpg" },
    { name: "Blind Flange", desc: "Solid forged isolation disk used for blanking off pipeline ends during maintenance and pressure tests.", img: "https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRtIdpVA1f4EovRdzQ7U6uA-5iHp0ZI2x0vJA&s" }
];

function showToast(msg, type = 'success') {
    const toast = document.getElementById('toast');
    document.getElementById('toastMsg').innerText = msg;
    toast.style.backgroundColor = type === 'error' ? '#ef4444' : '#10b981';
    toast.classList.add('show');
    setTimeout(() => toast.classList.remove('show'), 3000);
}

function showAuthModal() {
    document.getElementById('authModal').style.display = 'flex';
}

function login(mode) {
    const nameInput = document.getElementById('userNameInput').value.trim();
    if (mode === 'member' && !nameInput) {
        showToast("Company name is required for member sign-in", 'error');
        return;
    }

    authData.mode = mode;
    authData.name = mode === 'visitor' ? "Guest Viewer" : nameInput;
    
    document.getElementById('authModal').style.display = 'none';
    document.getElementById('headerActions').innerHTML = `
        <div class="flex items-center gap-3 bg-white border border-slate-200 px-4 py-2 rounded-xl shadow-sm">
            <div class="w-8 h-8 bg-slate-900 rounded-lg flex items-center justify-center text-white text-xs">
                <i class="fa-solid ${mode === 'visitor' ? 'fa-user-secret' : 'fa-user-check'}"></i>
            </div>
            <div class="text-left">
                <p class="text-[9px] font-black text-slate-400 uppercase leading-none mb-1">${mode}</p>
                <p class="text-xs font-black text-slate-900 leading-none">${authData.name}</p>
            </div>
            <button onclick="location.reload()" class="ml-2 text-slate-300 hover:text-red-500 transition-colors"><i class="fa-solid fa-power-off"></i></button>
        </div>
    `;
    showToast(`Access granted as ${authData.name}`);
}

function openProduct(idx) {
    if (!authData.name) {
        showAuthModal();
        return;
    }
    const p = products[idx];
    document.getElementById('modalImg').src = p.img;
    document.getElementById('modalTitle').innerText = p.name;
    document.getElementById('modalDesc').innerText = p.desc;
    document.getElementById('rfqModal').style.display = 'flex';
}

function closeModal() {
    document.getElementById('rfqModal').style.display = 'none';
}

function sendRFQ() {
    const qty = document.getElementById('qty').value;
    showToast(`Quotation request for ${qty} units sent to S.S. Enterprise!`, 'success');
    closeModal();
}

function applySuggestion(term) {
    document.getElementById('searchInput').value = term;
    search();
}

function search() {
    const q = document.getElementById('searchInput').value.toLowerCase();
    document.querySelectorAll('.product-card').forEach(card => {
        const matches = card.innerText.toLowerCase().includes(q);
        card.style.display = matches ? 'block' : 'none';
    });
}

document.getElementById('searchInput').addEventListener('input', search);

function scrollToProducts() {
    document.getElementById('productSection').scrollIntoView({ behavior: 'smooth' });
}

function resetView() {
    document.getElementById('searchInput').value = '';
    search();
}
</script>

</body>
</html>
