<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Electronics Solution | Expert Repair</title>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700;900&display=swap" rel="stylesheet">
    <script src="https://kit.fontawesome.com/a076d05399.js" crossorigin="anonymous"></script>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        body { font-family: 'Inter', sans-serif; scroll-behavior: smooth; }
        .gradient-bg { background: linear-gradient(135deg, #1e293b 0%, #0f172a 100%); }
        .glass-card { background: rgba(255,255,255,0.05); backdrop-filter: blur(10px); border: 1px solid rgba(255,255,255,0.1); }
    </style>
</head>
<body class="bg-slate-50">

    <header class="gradient-bg text-white py-20 px-6 text-center">
        <h1 class="text-5xl font-black mb-4 tracking-tight">PRECISION ELECTRONIC REPAIR</h1>
        <p class="text-xl text-slate-300 mb-8">Amplifier, Power Supply, PCB aur Industrial Electronics ki expert repair.</p>
        <div class="flex justify-center gap-4">
            <a href="#estimator" class="bg-blue-600 px-8 py-3 rounded-full font-bold hover:bg-blue-700 transition">Get Estimate</a>
            <a href="#book" class="bg-white text-slate-900 px-8 py-3 rounded-full font-bold hover:bg-slate-200 transition">Book Now</a>
        </div>
    </header>

    <section class="max-w-6xl mx-auto py-20 px-6 grid md:grid-cols-3 gap-8">
        <div class="bg-white p-8 rounded-3xl shadow-sm border border-slate-100">
            <div class="text-blue-600 text-3xl mb-4">⚙️</div>
            <h4 class="text-xl font-bold mb-2">PCB & Microcontroller</h4>
            <p class="text-slate-600 text-sm">Arduino, ESP8266, IC-level diagnostics & repair.</p>
        </div>
        <div class="bg-white p-8 rounded-3xl shadow-sm border border-slate-100">
            <div class="text-green-600 text-3xl mb-4">⚡</div>
            <h4 class="text-xl font-bold mb-2">Power Supply</h4>
            <p class="text-slate-600 text-sm">SMPS, DC-DC converters, and industrial PSU repair.</p>
        </div>
        <div class="bg-white p-8 rounded-3xl shadow-sm border border-slate-100">
            <div class="text-purple-600 text-3xl mb-4">🔊</div>
            <h4 class="text-xl font-bold mb-2">Amplifier & Audio</h4>
            <p class="text-slate-600 text-sm">Ahuja, DJ amplifiers, mixers, and PA systems.</p>
        </div>
    </section>

    <section id="estimator" class="max-w-4xl mx-auto my-10 bg-white rounded-3xl shadow-xl overflow-hidden flex flex-col md:flex-row">
        <div class="gradient-bg p-10 text-white md:w-1/2 flex flex-col justify-center items-center">
            <h3 class="text-2xl font-bold mb-6">Fare Estimator</h3>
            <div id="priceDisplay" class="text-6xl font-black text-blue-400">₹0</div>
            <p class="text-sm text-slate-400 mt-2 text-center">Estimated Repair Cost (Subject to Inspection)</p>
        </div>
        <div class="p-10 space-y-6 md:w-1/2">
            <label class="block text-sm font-semibold text-slate-700">Select Device</label>
            <select id="deviceType" onchange="calculateFare()" class="w-full p-4 rounded-xl border bg-slate-50">
                <option value="0">Select Device</option>
                <option value="500">Audio Amplifier</option>
                <option value="800">PCB Repair</option>
                <option value="1200">Industrial Power Supply</option>
                <option value="1500">Automotive Electronics</option>
            </select>
            <label class="block text-sm font-semibold text-slate-700">Repair Complexity</label>
            <select id="complexity" onchange="calculateFare()" class="w-full p-4 rounded-xl border bg-slate-50">
                <option value="1">Basic (Parts not included)</option>
                <option value="1.5">Component Level</option>
                <option value="2">Critical / Micro-Soldering</option>
            </select>
        </div>
    </section>

    <section id="book" class="max-w-2xl mx-auto py-20 px-6">
        <div class="bg-slate-900 text-white p-10 rounded-3xl shadow-2xl">
            <h3 class="text-3xl font-bold mb-6">Book via WhatsApp</h3>
            <input id="name" placeholder="Your Name" class="w-full p-4 rounded-xl mb-4 bg-slate-800 border border-slate-700 outline-none focus:border-blue-500" />
            <input id="phone" placeholder="Mobile Number" class="w-full p-4 rounded-xl mb-4 bg-slate-800 border border-slate-700 outline-none focus:border-blue-500" />
            <textarea id="problem" placeholder="Describe the problem (e.g. Amplifier not powering on)" class="w-full p-4 rounded-xl mb-6 bg-slate-800 border border-slate-700 outline-none focus:border-blue-500"></textarea>
            <button onclick="sendWhatsApp()" class="w-full bg-green-600 hover:bg-green-700 text-white py-4 rounded-xl font-bold transition flex justify-center items-center gap-2">
                Send on WhatsApp
            </button>
        </div>
    </section>

    <footer class="text-center py-10 text-slate-400 text-sm">
        © 2025 Electronics Solution — Repair with Precision
    </footer>

    <script>
        function calculateFare(){
            const d = parseFloat(document.getElementById('deviceType').value);
            const c = parseFloat(document.getElementById('complexity').value);
            if(!d){
                document.getElementById('priceDisplay').innerText='₹0';
                return;
            }
            document.getElementById('priceDisplay').innerText='₹'+Math.round(d*c);
        }

        function generateToken(){
            return 'ES-'+Math.floor(1000+Math.random()*9000);
        }

        function sendWhatsApp(){
            const name = document.getElementById('name').value;
            const phone = document.getElementById('phone').value;
            const prob = document.getElementById('problem').value;
            const price = document.getElementById('priceDisplay').innerText;
            const token = generateToken();
            
            if(!name || !phone) {
                alert("Please enter name and phone number");
                return;
            }

            const msg = `*Repair Token: ${token}*%0A*Name:* ${name}%0A*Phone:* ${phone}%0A*Problem:* ${prob}%0A*Estimate:* ${price}`;
            window.open(`https://wa.me/917291065893?text=${msg}`,'_blank');
        }
    </script>
</body>
</html>
