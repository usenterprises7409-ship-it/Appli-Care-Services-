<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Appli Care Services - <title>AppliCare Services | Washing Machine, Fridge, Microwave & Dishwasher Repair in Delhi NCR</title>
<meta name="description" content="Doorstep IFB, LG, Bosch, Samsung & Whirlpool Washing Machine Repair, Fridge Repair, Microwave Repair, Dishwasher Repair & Washing Machine Cleaning in Delhi, Noida, Gurugram, Greater Noida, Noida Extension & Ghaziabad.">
<meta name="keywords" content="IFB washing machine repair, LG washing machine repair, Bosch washing machine repair, Samsung washing machine repair, Whirlpool washing repair, washing machine cleaning, Samsung fridge repair, LG fridge repair, Bosch fridge repair, Samsung microwave repair, LG microwave repair, dishwasher repair IFB Bosch Samsung LG, appliance repair Delhi Noida Gurugram Ghaziabad Greater Noida Extension">
</title>
  <style>
    :root {
      --navy: #0b172a;
      --navy-2: #132645;
      --blue: #2563eb;
      --teal: #0d9488;
      --whatsapp: #16a34a;
      --bg: #f8fafc;
      --card: #ffffff;
      --text: #0f172a;
      --muted: #475569;
      --border: #e2e8f0;
    }
    * { box-sizing: border-box; margin: 0; padding: 0; }
    html { scroll-behavior: smooth; }
    body {
      font-family: system-ui, -apple-system, Segoe UI, Roboto, Arial, sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.55;
    }
    a { color: inherit; text-decoration: none; }
    .container { max-width: 1180px; margin: 0 auto; padding: 0 18px; }

    /* Navbar */
    header {
      position: sticky; top: 0; z-index: 40;
      background: rgba(11, 23, 42, 0.94);
      backdrop-filter: blur(10px);
      color: #fff;
      border-bottom: 1px solid rgba(255,255,255,0.1);
    }
    .nav {
      display: flex; align-items: center; justify-content: space-between;
      gap: 12px; padding: 14px 0; flex-wrap: wrap;
    }
    .brand { font-weight: 800; font-size: 1.15rem; letter-spacing: 0.2px; }
    .brand span { color: #38bdf8; }
    .nav-links { display: flex; gap: 18px; font-size: 0.92rem; color: #cbd5e1; }
    .nav-links a:hover { color: #fff; }
    .nav-actions { display: flex; gap: 8px; flex-wrap: wrap; }

    /* Buttons */
    .btn {
      display: inline-flex; align-items: center; justify-content: center; gap: 6px;
      padding: 10px 15px; border-radius: 10px; border: 0; cursor: pointer;
      font-weight: 600; font-size: 0.92rem; transition: transform 0.15s ease, opacity 0.15s ease;
    }
    .btn:active { transform: scale(0.98); }
    .btn-call { background: var(--blue); color: #fff; }
    .btn-wa { background: var(--whatsapp); color: #fff; }
    .btn-sms { background: var(--teal); color: #fff; }
    .btn-outline { background: #fff; color: var(--navy); border: 1px solid var(--border); }
    .btn-sm { padding: 8px 11px; font-size: 0.84rem; border-radius: 8px; }

    /* Hero */
    .hero {
      background: radial-gradient(circle at top right, #1d4ed8 0%, var(--navy) 55%);
      color: #fff; padding: 64px 0;
    }
    .hero-grid { display: grid; grid-template-columns: 1.25fr 0.85fr; gap: 28px; align-items: center; }
    .badge {
      display: inline-block; padding: 6px 12px; border-radius: 999px;
      background: rgba(255,255,255,0.12); font-size: 0.85rem; margin-bottom: 14px;
    }
    h1 { font-size: clamp(2rem, 4vw, 3rem); line-height: 1.15; margin-bottom: 14px; }
    .hero p { color: #cbd5e1; font-size: 1.03rem; margin-bottom: 22px; max-width: 600px; }
    .hero-cta { display: flex; gap: 10px; flex-wrap: wrap; }
    .hero-card {
      background: rgba(255,255,255,0.08); border: 1px solid rgba(255,255,255,0.16);
      border-radius: 18px; padding: 22px;
    }
    .hero-card h3 { font-size: 1.1rem; margin-bottom: 10px; }
    .hero-card ul { list-style: none; display: grid; gap: 9px; color: #e2e8f0; font-size: 0.94rem; }

    /* Sections */
    section { padding: 56px 0; }
    .sec-head { text-align: center; margin-bottom: 32px; }
    .sec-head h2 { font-size: clamp(1.55rem, 3vw, 2.2rem); margin-bottom: 8px; }
    .sec-head p { color: var(--muted); }

    /* Services */
    .grid { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 20px; }
    .card {
      background: var(--card); border: 1px solid var(--border); border-radius: 16px;
      overflow: hidden; display: flex; flex-direction: column;
      box-shadow: 0 6px 20px rgba(15, 23, 42, 0.05);
    }
    .thumb-wrap {
      position: relative; height: 185px; background: linear-gradient(135deg, #dbeafe, #e0f2fe);
      display: flex; align-items: center; justify-content: center; overflow: hidden;
    }
    .thumb-wrap img { width: 100%; height: 100%; object-fit: cover; display: block; }
    .thumb-fallback {
      display: none; font-weight: 700; color: var(--navy-2); padding: 16px; text-align: center;
    }
    .card-body { padding: 16px; display: flex; flex-direction: column; gap: 10px; flex: 1; }
    .card-body h3 { font-size: 1.06rem; }
    .card-body p { color: var(--muted); font-size: 0.92rem; flex: 1; }
    .card-actions { display: flex; gap: 8px; flex-wrap: wrap; }

    /* Info & Reviews */
    .info-grid { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 18px; }
    .box {
      background: var(--card); border: 1px solid var(--border); border-radius: 14px; padding: 20px;
    }
    .box h3 { margin-bottom: 6px; font-size: 1.05rem; }
    .box p { color: var(--muted); font-size: 0.93rem; }

    /* Booking Section (Bottom) */
    .booking-section { background: var(--navy); color: #fff; }
    .booking-box {
      max-width: 780px; margin: 0 auto; background: #fff; color: var(--text);
      border-radius: 18px; padding: 26px; box-shadow: 0 20px 45px rgba(0,0,0,0.25);
    }
    .form-grid { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 14px; margin-bottom: 16px; }
    label { display: block; font-size: 0.86rem; font-weight: 600; margin-bottom: 5px; color: #334155; }
    input, select {
      width: 100%; padding: 11px 12px; border-radius: 10px; border: 1px solid #cbd5e1;
      font-size: 0.95rem; background: #fff;
    }
    .form-actions { display: flex; gap: 10px; flex-wrap: wrap; }

    /* Footer */
    footer { background: #060d18; color: #94a3b8; padding: 28px 0; text-align: center; font-size: 0.9rem; }

    /* Floating buttons */
    .float-bar {
      position: fixed; right: 16px; bottom: 16px; z-index: 45;
      display: flex; flex-direction: column; gap: 10px;
    }

    /* Toast & Modal */
    .toast {
      position: fixed; left: 50%; bottom: 22px; transform: translateX(-50%) translateY(90px);
      background: #0f172a; color: #fff; padding: 11px 18px; border-radius: 999px;
      font-size: 0.9rem; z-index: 70; opacity: 0; transition: all 0.25s ease;
    }
    .toast.show { transform: translateX(-50%) translateY(0); opacity: 1; }
    .modal-backdrop {
      position: fixed; inset: 0; background: rgba(2, 6, 23, 0.65);
      display: none; align-items: center; justify-content: center; padding: 16px; z-index: 60;
    }
    .modal-backdrop.open { display: flex; }
    .modal {
      background: #fff; color: var(--text); width: 100%; max-width: 420px;
      border-radius: 16px; padding: 22px;
    }
    .modal h3 { margin-bottom: 8px; }
    .modal p { color: var(--muted); font-size: 0.93rem; margin-bottom: 14px; }
    .modal-actions { display: flex; flex-direction: column; gap: 9px; }

    @media (max-width: 900px) {
      .hero-grid, .grid, .info-grid { grid-template-columns: 1fr; }
      .nav-links { display: none; }
    }
    @media (max-width: 600px) {
      .form-grid { grid-template-columns: 1fr; }
    }
  </style>
</head>
<body>
  <header>
    <div class="container nav">
      <a class="brand" href="#home">Appli Care <span>Services</span></a>
      <nav class="nav-links">
        <a href="#services">Services</a>
        <a href="#why-us">Why Us</a>
        <a href="#areas">Areas</a>
        <a href="#quick-booking">Quick Booking</a>
      </nav>
      <div class="nav-actions">
        <button class="btn btn-call btn-sm" type="button" onclick="handleCall()">Call</button>
        <button class="btn btn-wa btn-sm" type="button" onclick="handleWhatsApp()">WhatsApp</button>
      </div>
    </div>
  </header>

  <section id="home" class="hero">
    <div class="container hero-grid">
      <div>
        <div class="badge">Delhi • Noida • Gurugram</div>
        <h1>Fast Doorstep Home Appliance Repair</h1>
        <p>Same-day repair and installation for washing machines, microwaves, dishwashers, hobs, chimneys, and ACs. Call, SMS, or WhatsApp <strong>09654077108</strong>.</p>
        <div class="hero-cta">
          <button class="btn btn-call" type="button" onclick="handleCall()">Call 09654077108</button>
          <button class="btn btn-wa" type="button" onclick="handleWhatsApp()">Book on WhatsApp</button>
          <button class="btn btn-sms" type="button" onclick="handleSMS()">Book via SMS</button>
        </div>
      </div>
      <div class="hero-card">
        <h3>Service Highlights</h3>
        <ul>
          <li>Verified technicians across NCR</li>
          <li>Transparent inspection &amp; upfront quotes</li>
          <li>Genuine spare parts &amp; clean work</li>
          <li>Direct booking via Call, SMS &amp; WhatsApp</li>
        </ul>
      </div>
    </div>
  </section>

  <section id="services">
    <div class="container">
      <div class="sec-head">
        <h2>Our Repair &amp; Installation Services</h2>
        <p>Select any appliance to book directly or contact us on 09654077108</p>
      </div>
      <div class="grid" id="servicesGrid"></div>
    </div>
  </section>

  <section id="why-us">
    <div class="container">
      <div class="sec-head">
        <h2>Why Choose Appli Care Services</h2>
        <p>Built for reliability across homes, apartments, and offices</p>
      </div>
      <div class="info-grid">
        <div class="box">
          <h3>Same-Day Doorstep Visit</h3>
          <p>Quick technician dispatch across Delhi, Noida, and Gurugram with flexible time slots.</p>
        </div>
        <div class="box">
          <h3>Honest Pricing</h3>
          <p>Clear diagnosis before any major part replacement, with no hidden surprises.</p>
        </div>
        <div class="box">
          <h3>All Major Brands</h3>
          <p>Support for front load, top load, semi-automatic washers, ACs, chimneys, hobs, and more.</p>
        </div>
      </div>
    </div>
  </section>

  <section id="areas">
    <div class="container">
      <div class="sec-head">
        <h2>Service Areas</h2>
        <p>Daily doorstep coverage across NCR</p>
      </div>
      <div class="info-grid">
        <div class="box"><h3>Delhi</h3><p>South Delhi, West Delhi, East Delhi, North Delhi, Dwarka, Rohini &amp; nearby sectors.</p></div>
        <div class="box"><h3>Noida</h3><p>Sector 1–168, Noida Extension (Greater Noida West), Indirapuram &amp; adjoining areas.</p></div>
        <div class="box"><h3>Gurugram</h3><p>DLF Phases, Sohna Road, Golf Course Road, MG Road &amp; New Gurugram sectors.</p></div>
      </div>
    </div>
  </section>

  <section id="quick-booking" class="booking-section">
    <div class="container">
      <div class="sec-head">
        <h2 style="color:#fff;">Quick Service Booking</h2>
        <p style="color:#cbd5e1;">Confirm your request via WhatsApp, SMS, or direct call</p>
      </div>
      <div class="booking-box">
        <form id="bookingForm" onsubmit="return false;">
          <div class="form-grid">
            <div>
              <label for="applianceSelect">Appliance Service</label>
              <select id="applianceSelect"></select>
            </div>
            <div>
              <label for="citySelect">City</label>
              <select id="citySelect">
                <option value="Delhi">Delhi</option>
                <option value="Noida">Noida</option>
                <option value="Gurugram">Gurugram</option>
              </select>
            </div>
            <div>
              <label for="customerName">Your Name</label>
              <input id="customerName" type="text" placeholder="Enter your name" />
            </div>
            <div>
              <label for="customerPhone">Mobile Number</label>
              <input id="customerPhone" type="tel" placeholder="Enter 10-digit mobile number" />
            </div>
          </div>
          <div class="form-actions">
            <button class="btn btn-wa" type="button" onclick="handleWhatsApp(buildBookingText())">Book via WhatsApp</button>
            <button class="btn btn-sms" type="button" onclick="handleSMS(buildBookingText())">Book via SMS</button>
            <button class="btn btn-call" type="button" onclick="handleCall()">Call Now (09654077108)</button>
          </div>
        </form>
      </div>
    </div>
  </section>

  <footer>
    <div class="container">
      <p><strong>Appli Care Services</strong> • Delhi, Noida &amp; Gurugram • Phone/SMS/WhatsApp: 09654077108</p>
    </div>
  </footer>

  <div class="float-bar">
    <button class="btn btn-call" type="button" onclick="handleCall()">Call</button>
    <button class="btn btn-wa" type="button" onclick="handleWhatsApp()">WhatsApp</button>
  </div>

  <div id="toast" class="toast" role="status" aria-live="polite"></div>

  <div id="contactModal" class="modal-backdrop" onclick="closeModal(event)">
    <div class="modal">
      <h3 id="modalTitle">Contact Appli Care Services</h3>
      <p id="modalDesc">Number 09654077108 copied to clipboard.</p>
      <div class="modal-actions">
        <a id="modalActionLink" class="btn btn-call" href="tel:+919654077108" target="_top">Open App</a>
        <button class="btn btn-wa" type="button" onclick="handleWhatsApp(buildBookingText())">Open WhatsApp</button>
        <button class="btn btn-outline" type="button" onclick="hideModal()">Close</button>
      </div>
    </div>
  </div>

  <script>
    const PHONE_DISPLAY = "09654077108";
    const PHONE_E164 = "+919654077108";
    const WA_NUMBER = "919654077108";

    const SERVICES = [
      {
        title: "Front Load Washing Machine Repair Service",
        desc: "Drum noise, drainage blockage, door lock faults, PCB issues, and vibration repair.",
        img: "https://images.unsplash.com/photo-1626806787461-102c1bfaaea1?auto=format&fit=crop&w=800&q=80"
      },
      {
        title: "Top Load Washing Machine Repair Service",
        desc: "Spin motor repair, water inlet valve replacement, agitator faults, and sensor checks.",
        img: "https://images.unsplash.com/photo-1582735689369-4fe89db7114c?auto=format&fit=crop&w=800&q=80"
      },
      {
        title: "Semi-Automatic Washing Machine Repair",
        desc: "Wash timer, twin-tub motor rewinding, belt replacement, and drain switch service.",
        img: "https://images.unsplash.com/photo-1604335399105-a0c585fd81a1?auto=format&fit=crop&w=800&q=80"
      },
      {
        title: "Microwave Oven Repair Service",
        desc: "Heating faults, magnetron checks, turntable repair, keypad issues, and spark fixes.",
        img: "https://images.unsplash.com/photo-1574269909862-7e1d70bb8078?auto=format&fit=crop&w=800&q=80"
      },
      {
        title: "Dishwasher Repair Service",
        desc: "Spray arm cleaning, pump drainage, heating element checks, and leak resolution.",
        img: "https://images.unsplash.com/photo-1581622558663-b2e33377dfb2?auto=format&fit=crop&w=800&q=80"
      },
      {
        title: "Gas Hob & Stove Repair Service",
        desc: "Auto-ignition repair, burner cleaning, gas leakage check, and knob replacement.",
        img: "https://images.unsplash.com/photo-1556911220-e15b29be8c8f?auto=format&fit=crop&w=800&q=80"
      },
      {
        title: "Kitchen Chimney Service & Repair",
        desc: "Deep degreasing, baffle/filter cleaning, suction motor service, and ducting fixes.",
        img: "https://images.unsplash.com/photo-1556909114-f6e7ad7d3136?auto=format&fit=crop&w=800&q=80"
      },
      {
        title: "AC Installation & Repair Service",
        desc: "Split & window AC installation, uninstallation, gas refilling, jet servicing, and PCB repair.",
        img: "https://images.unsplash.com/photo-1631545806609-410444c5989a?auto=format&fit=crop&w=800&q=80"
      },
      {
        title: "All Appliances Repair & Installation",
        desc: "Complete doorstep troubleshooting and setup for refrigerators, geysers, and home appliances.",
        img: "https://images.unsplash.com/photo-1584622650111-993a426fbf0a?auto=format&fit=crop&w=800&q=80"
      }
    ];

    const grid = document.getElementById("servicesGrid");
    const select = document.getElementById("applianceSelect");

    SERVICES.forEach((s) => {
      const opt = document.createElement("option");
      opt.value = s.title;
      opt.textContent = s.title;
      select.appendChild(opt);

      const card = document.createElement("article");
      card.className = "card";
      card.innerHTML = `
        <div class="thumb-wrap">
          <img src="${s.img}" alt="${s.title}" loading="lazy" onerror="this.style.display='none';this.nextElementSibling.style.display='block';" />
          <div class="thumb-fallback">${s.title}</div>
        </div>
        <div class="card-body">
          <h3>${s.title}</h3>
          <p>${s.desc}</p>
          <div class="card-actions">
            <button class="btn btn-outline btn-sm" type="button" onclick="bookService('${s.title.replace(/'/g, "\\'")}')">Book Now</button>
            <button class="btn btn-call btn-sm" type="button" onclick="handleCall()">Call</button>
            <button class="btn btn-wa btn-sm" type="button" onclick="handleWhatsApp('Hello Appli Care Services, I need ${encodeURIComponent(s.title)}.')">WhatsApp</button>
          </div>
        </div>
      `;
      grid.appendChild(card);
    });

    function bookService(serviceName) {
      select.value = serviceName;
      document.getElementById("quick-booking").scrollIntoView({ behavior: "smooth" });
      showToast("Selected: " + serviceName);
    }

    function buildBookingText() {
      const service = select.value || "Home Appliance Repair";
      const city = document.getElementById("citySelect").value;
      const name = document.getElementById("customerName").value.trim();
      const phone = document.getElementById("customerPhone").value.trim();
      return `Hello Appli Care Services, I want to book: ${service} in ${city}.${name ? " Name: " + name + "." : ""}${phone ? " Phone: " + phone + "." : ""}`;
    }

    function copyText(text) {
      if (navigator.clipboard && navigator.clipboard.writeText) {
        navigator.clipboard.writeText(text).catch(() => {});
      }
    }

    function showToast(msg) {
      const el = document.getElementById("toast");
      el.textContent = msg;
      el.classList.add("show");
      clearTimeout(window.__toastTimer);
      window.__toastTimer = setTimeout(() => el.classList.remove("show"), 2600);
    }

    function openModal(title, desc, href, btnClass, btnText) {
      document.getElementById("modalTitle").textContent = title;
      document.getElementById("modalDesc").textContent = desc;
      const link = document.getElementById("modalActionLink");
      link.href = href;
      link.className = "btn " + btnClass;
      link.textContent = btnText;
      document.getElementById("contactModal").classList.add("open");
    }

    function hideModal() {
      document.getElementById("contactModal").classList.remove("open");
    }

    function closeModal(e) {
      if (e.target.id === "contactModal") hideModal();
    }

    function handleCall() {
      copyText(PHONE_DISPLAY);
      showToast("Copied " + PHONE_DISPLAY);
      openModal(
        "Call Appli Care Services",
        "Number " + PHONE_DISPLAY + " copied. Tap below to open your phone dialer.",
        "tel:" + PHONE_E164,
        "btn-call",
        "Open Phone Dialer"
      );
    }

    function handleSMS(customText) {
      const text = decodeURIComponent(customText || buildBookingText());
      copyText(text);
      showToast("SMS booking text copied");
      const href = "sms:" + PHONE_E164 + "?body=" + encodeURIComponent(text);
      openModal(
        "Book via SMS",
        "Booking message copied for " + PHONE_DISPLAY + ". Tap below to open SMS.",
        href,
        "btn-sms",
        "Open SMS App"
      );
    }

    function handleWhatsApp(customText) {
      const text = decodeURIComponent(customText || buildBookingText());
      const url = "https://wa.me/" + WA_NUMBER + "?text=" + encodeURIComponent(text);
      window.open(url, "_blank", "noopener,noreferre
<title>AppliCare Services | Washing Machine, Fridge, Microwave & Dishwasher Repair in Delhi NCR</title>
<meta name="description" content="Doorstep IFB, LG, Bosch, Samsung & Whirlpool Washing Machine Repair, Fridge Repair, Microwave Repair, Dishwasher Repair & Washing Machine Cleaning in Delhi, Noida, Gurugram, Greater Noida, Noida Extension & Ghaziabad.">
<meta name="keywords" content="IFB washing machine repair, LG washing machine repair, Bosch washing machine repair, Samsung washing machine repair, Whirlpool washing repair, washing machine cleaning, Samsung fridge repair, LG fridge repair, Bosch fridge repair, Samsung microwave repair, LG microwave repair, dishwasher repair IFB Bosch Samsung LG, appliance repair Delhi Noida Gurugram Ghaziabad Greater Noida Extension">
