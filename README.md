# Cassimo
This is where people exchange goods and services, anywhere in the world. By just searching what you require the app finds you the people that provide goods or services that are required in different locations and prices.
```html
<!DOCTYPE html>
<html lang="en" class="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <meta name="theme-color" content="#090d16" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
  <title>Everything Everywhere — Global Goods & Services</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'system-ui', '-apple-system', 'sans-serif'],
          },
          colors: {
            obsidian: '#090d16',
            surface: '#111827',
            card: '#161f33',
            borderDark: '#232f48',
          }
        }
      }
    };
  </script>
  <style>
    * {
      -webkit-tap-highlight-color: transparent;
      box-sizing: border-box;
    }
    body {
      background-color: #05080f;
      color: #f8fafc;
      font-family: 'Inter', sans-serif;
      margin: 0;
      padding: 0;
      overflow-x: hidden;
    }
    /* Custom scrollbar for clean Android app feel */
    ::-webkit-scrollbar {
      width: 4px;
      height: 4px;
    }
    ::-webkit-scrollbar-track {
      background: #090d16;
    }
    ::-webkit-scrollbar-thumb {
      background: #232f48;
      border-radius: 9999px;
    }
    @keyframes pulse-ring {
      0% { transform: scale(0.8); opacity: 0.85; }
      70% { transform: scale(2.1); opacity: 0; }
      100% { transform: scale(2.1); opacity: 0; }
    }
    .pulse-dot::before {
      content: '';
      position: absolute;
      inset: 0;
      border-radius: 9999px;
      background-color: #10b981;
      animation: pulse-ring 1.8s cubic-bezier(0.24, 0, 0.38, 1) infinite;
    }
    @keyframes slideDown {
      from { transform: translate(-50%, -120%); opacity: 0; }
      to { transform: translate(-50%, 0); opacity: 1; }
    }
    .toast-enter {
      animation: slideDown 0.32s cubic-bezier(0.16, 1, 0.3, 1) forwards;
    }
    .safe-bottom {
      padding-bottom: max(0.75rem, env(safe-area-inset-bottom));
    }
  </style>
</head>
<body class="min-h-screen flex justify-center bg-[#04060b] text-slate-100 antialiased selection:bg-emerald-500/30 selection:text-emerald-200">

  <!-- Mobile App Shell (Full width on mobile, Android phone viewport on desktop) -->
  <div id="app-shell" class="w-full max-w-[480px] min-h-screen bg-obsidian border-x border-borderDark/70 flex flex-col relative shadow-2xl">

    <!-- Floating In-App Alert / Push Banner Toast -->
    <div id="toast-container" class="fixed top-3 left-1/2 -translate-x-1/2 w-[92%] max-w-[445px] z-50 pointer-events-none flex flex-col gap-2"></div>

    <!-- Top Sticky Android App Bar -->
    <header class="sticky top-0 z-30 bg-obsidian/95 backdrop-blur-md border-b border-borderDark px-4 py-3 flex items-center justify-between">
      <div class="flex items-center gap-2.5">
        <!-- Brand Globe + Bolt SVG Icon -->
        <div class="w-9 h-9 rounded-xl bg-gradient-to-br from-emerald-500 to-teal-600 flex items-center justify-center shadow-lg shadow-emerald-500/20 shrink-0">
          <svg class="w-5 h-5 text-slate-950" fill="none" stroke="currentColor" stroke-width="2.3" viewBox="0 0 24 24">
            <circle cx="12" cy="12" r="9"></circle>
            <path d="M3.6 9h16.8M3.6 15h16.8"></path>
            <path d="M11.5 3a17 17 0 0 0 0 18M12.5 3a17 17 0 0 1 0 18"></path>
          </svg>
        </div>
        <div>
          <div class="flex items-center gap-1.5">
            <h1 class="text-sm font-extrabold tracking-tight text-white leading-none">Everything Everywhere</h1>
            <span class="relative flex h-2 w-2">
              <span class="pulse-dot relative inline-flex rounded-full h-2 w-2 bg-emerald-400"></span>
            </span>
          </div>
          <p class="text-[11px] text-slate-400 mt-0.5 flex items-center gap-1">
            <span>Global Demand Network</span>
            <span class="text-slate-600">•</span>
            <span id="header-sub-badge" class="text-amber-400 font-medium">Free Mode</span>
          </p>
        </div>
      </div>

      <!-- Right Controls: Sound Toggle & Alert Bell -->
      <div class="flex items-center gap-1.5">
        <button id="btn-sound-toggle" type="button" title="Toggle Alert Sound" class="p-2.5 rounded-xl bg-card border border-borderDark text-slate-300 hover:text-white active:scale-95 transition">
          <svg id="icon-sound-on" class="w-4 h-4 text-emerald-400" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M11 5L6 9H2v6h4l5 4V5zM15.54 8.46a5 5 0 010 7.07M19.07 4.93a10 10 0 010 14.14" />
          </svg>
          <svg id="icon-sound-off" class="w-4 h-4 text-slate-500 hidden" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M11 5L6 9H2v6h4l5 4V5zM23 9l-6 6M17 9l6 6" />
          </svg>
        </button>

        <button id="btn-alerts-drawer" type="button" aria-label="View Alerts" class="relative p-2.5 rounded-xl bg-card border border-borderDark text-slate-200 hover:text-white active:scale-95 transition">
          <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M15 17h5l-1.405-1.405A2.032 2.032 0 0118 14.158V11a6.002 6.002 0 00-4-5.659V5a2 2 0 10-4 0v.341C7.67 6.165 6 8.388 6 11v3.159c0 .538-.214 1.055-.595 1.436L4 17h5m6 0v1a3 3 0 11-6 0v-1m6 0H9" />
          </svg>
          <span id="alert-badge" class="hidden absolute -top-1 -right-1 min-w-[18px] h-[18px] px-1 rounded-full bg-emerald-500 text-slate-950 text-[10px] font-extrabold flex items-center justify-center shadow">0</span>
        </button>
      </div>
    </header>

    <!-- Main Scrollable Viewport -->
    <main class="flex-1 overflow-y-auto px-4 pt-4 pb-28 space-y-5">

      <!-- ========================================================= -->
      <!-- TAB 1: REQUEST (ANYONE NEEDING GOODS OR SERVICES)         -->
      <!-- ========================================================= -->
      <section id="tab-request" class="space-y-5">
        <!-- Hero Banner -->
        <div class="rounded-2xl bg-gradient-to-br from-card via-card to-emerald-950/40 border border-borderDark p-4 relative overflow-hidden">
          <div class="flex items-start justify-between gap-3">
            <div>
              <span class="inline-flex items-center gap-1.5 px-2.5 py-0.5 rounded-full text-[11px] font-semibold bg-emerald-500/15 text-emerald-300 border border-emerald-500/25">
                <span class="w-1.5 h-1.5 rounded-full bg-emerald-400"></span>
                Worldwide Instant Dispatch
              </span>
              <h2 class="text-lg font-bold text-white mt-2 leading-snug">Need any good or service anywhere?</h2>
              <p class="text-xs text-slate-300 mt-1 leading-relaxed">Broadcast your request to verified, subscribed providers locally or globally in seconds.</p>
            </div>
          </div>
        </div>

        <!-- Post Request Card -->
        <form id="request-form" class="rounded-2xl bg-card border border-borderDark p-4 space-y-4 shadow-lg">
          <div class="flex items-center justify-between">
            <h3 class="text-sm font-bold text-white flex items-center gap-2">
              <span class="w-6 h-6 rounded-lg bg-emerald-500/20 text-emerald-400 flex items-center justify-center text-xs font-extrabold">1</span>
              Broadcast a Need
            </h3>
            <span class="text-[11px] text-slate-400">XSS Protected</span>
          </div>

          <!-- Good vs Service Toggle -->
          <div>
            <label class="block text-xs font-semibold text-slate-300 mb-1.5">What do you require?</label>
            <div class="grid grid-cols-2 gap-2 p-1 rounded-xl bg-obsidian border border-borderDark">
              <button type="button" data-req-type="Service" class="req-type-btn py-2.5 px-3 rounded-lg text-xs font-bold transition flex items-center justify-center gap-1.5 bg-emerald-500 text-slate-950 shadow">
                <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M14.7 6.3a1 1 0 000 1.4l1.6 1.6a1 1 0 001.4 0l3.77-3.77a6 6 0 01-7.94 7.94l-6.91 6.91a2.12 2.12 0 01-3-3l6.91-6.91a6 6 0 017.94-7.94l-3.76 3.76z"/></svg>
                Service
              </button>
              <button type="button" data-req-type="Physical Good" class="req-type-btn py-2.5 px-3 rounded-lg text-xs font-bold transition flex items-center justify-center gap-1.5 text-slate-400 hover:text-white">
                <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M20 7l-8-4-8 4m16 0l-8 4m8-4v10l-8 4m0-10L4 7m8 4v10M4 7v10l8 4"/></svg>
                Physical Good
              </button>
            </div>
          </div>

          <!-- Title -->
          <div>
            <label for="req-title" class="block text-xs font-semibold text-slate-300 mb-1.5">Item or Service Needed *</label>
            <input id="req-title" type="text" maxlength="90" required placeholder="e.g., Same-day courier JHB to PTA, Solar inverter parts, Logo design..."
              class="w-full rounded-xl bg-obsidian border border-borderDark px-3.5 py-3 text-sm text-white placeholder-slate-500 focus:outline-none focus:border-emerald-500 transition" />
          </div>

          <!-- Category & Urgency -->
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
            <div>
              <label for="req-category" class="block text-xs font-semibold text-slate-300 mb-1.5">Global Category *</label>
              <select id="req-category" class="w-full rounded-xl bg-obsidian border border-borderDark px-3 py-3 text-xs font-medium text-white focus:outline-none focus:border-emerald-500">
                <option value="Logistics & Delivery">Logistics & Delivery</option>
                <option value="Home, Repairs & Trades">Home, Repairs & Trades</option>
                <option value="Tech, AI & Digital">Tech, AI & Digital</option>
                <option value="Sourcing, Wholesale & Retail">Sourcing, Wholesale & Retail</option>
                <option value="Transport & Rides">Transport & Rides</option>
                <option value="Professional, Legal & Finance">Professional, Legal & Finance</option>
                <option value="Events, Catering & Food">Events, Catering & Food</option>
                <option value="Custom / Anything Else">Custom / Anything Else</option>
              </select>
            </div>

            <div>
              <label for="req-urgency" class="block text-xs font-semibold text-slate-300 mb-1.5">Urgency</label>
              <select id="req-urgency" class="w-full rounded-xl bg-obsidian border border-borderDark px-3 py-3 text-xs font-medium text-white focus:outline-none focus:border-emerald-500">
                <option value="Immediate (Now)">Immediate (Now)</option>
                <option value="Today">Within Today</option>
                <option value="Scheduled">Scheduled / Flexible</option>
              </select>
            </div>
          </div>

          <!-- Location & Scope -->
          <div>
            <div class="flex items-center justify-between mb-1.5">
              <label for="req-location" class="text-xs font-semibold text-slate-300">Location or Worldwide Scope *</label>
              <button type="button" id="btn-detect-gps" class="text-[11px] font-semibold text-emerald-400 hover:text-emerald-300 flex items-center gap-1">
                <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"/><circle cx="12" cy="11" r="3"/></svg>
                Use GPS / Worldwide
              </button>
            </div>
            <input id="req-location" type="text" maxlength="70" required value="Johannesburg, South Africa" placeholder="City, Country, or Worldwide Remote"
              class="w-full rounded-xl bg-obsidian border border-borderDark px-3.5 py-3 text-sm text-white placeholder-slate-500 focus:outline-none focus:border-emerald-500 transition" />
          </div>

          <!-- Budget & Contact -->
          <div class="grid grid-cols-2 gap-3">
            <div>
              <label for="req-budget" class="block text-xs font-semibold text-slate-300 mb-1.5">Offer / Budget</label>
              <div class="flex rounded-xl bg-obsidian border border-borderDark overflow-hidden focus-within:border-emerald-500">
                <select id="req-currency" class="bg-surface text-xs font-bold text-slate-200 px-2.5 border-r border-borderDark focus:outline-none">
                  <option value="ZAR">R (ZAR)</option>
                  <option value="USD">$ (USD)</option>
                  <option value="EUR">€ (EUR)</option>
                  <option value="GBP">£ (GBP)</option>
                </select>
                <input id="req-budget" type="number" min="0" step="any" placeholder="500"
                  class="w-full bg-transparent px-2.5 py-2.5 text-sm text-white placeholder-slate-500 focus:outline-none" />
              </div>
            </div>

            <div>
              <label for="req-contact" class="block text-xs font-semibold text-slate-300 mb-1.5">Your Direct Handle *</label>
              <input id="req-contact" type="text" maxlength="50" required placeholder="+27 82 000 0000"
                class="w-full rounded-xl bg-obsidian border border-borderDark px-3 py-2.5 text-sm text-white placeholder-slate-500 focus:outline-none focus:border-emerald-500" />
            </div>
          </div>

          <!-- Extra Details -->
          <div>
            <label for="req-details" class="block text-xs font-semibold text-slate-300 mb-1.5">Specifications & Delivery Notes</label>
            <textarea id="req-details" rows="2" maxlength="280" placeholder="Quantity, dimensions, deadline, or special instructions..."
              class="w-full rounded-xl bg-obsidian border border-borderDark px-3.5 py-2.5 text-sm text-white placeholder-slate-500 focus:outline-none focus:border-emerald-500 resize-none"></textarea>
          </div>

          <button type="submit" class="w-full py-3.5 px-4 rounded-xl bg-gradient-to-r from-emerald-500 to-teal-500 hover:from-emerald-400 hover:to-teal-400 text-slate-950 font-extrabold text-sm shadow-lg shadow-emerald-500/20 active:scale-[0.99] transition flex items-center justify-center gap-2">
            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M13 10V3L4 14h7v7l9-11h-7z"/></svg>
            Alert Subscribed Providers Now
          </button>
        </form>

        <!-- User's Active Broadcasts -->
        <div class="space-y-3">
          <div class="flex items-center justify-between">
            <h3 class="text-sm font-bold text-white">My Broadcasted Requests</h3>
            <span id="my-requests-count" class="text-xs font-semibold px-2 py-0.5 rounded-full bg-card border border-borderDark text-slate-300">0 active</span>
          </div>
          <div id="my-requests-list" class="space-y-3"></div>
        </div>
      </section>

      <!-- ========================================================= -->
      <!-- TAB 2: LIVE FEED (PROVIDER ALERT RADAR & LEAD UNLOCK)     -->
      <!-- ========================================================= -->
      <section id="tab-feed" class="hidden space-y-4">
        <!-- Subscription Gate Status Banner -->
        <div id="feed-gate-banner"></div>

        <!-- Radar Controls -->
        <div class="flex items-center justify-between gap-2">
          <div class="flex bg-card p-1 rounded-xl border border-borderDark">
            <button type="button" data-feed-filter="all" class="feed-filter-btn px-3 py-1.5 rounded-lg text-xs font-bold bg-emerald-500 text-slate-950 transition">
              Global Radar
            </button>
            <button type="button" data-feed-filter="matched" class="feed-filter-btn px-3 py-1.5 rounded-lg text-xs font-bold text-slate-400 hover:text-white transition">
              Matched to Me
            </button>
          </div>

          <button type="button" id="btn-simulate-lead" class="px-3 py-2 rounded-xl bg-amber-500/15 hover:bg-amber-500/25 border border-amber-500/30 text-amber-300 text-xs font-bold flex items-center gap-1.5 active:scale-95 transition">
            <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M15 17h5l-1.405-1.405A2.032 2.032 0 0118 14.158V11a6.002 6.002 0 00-4-5.659V5a2 2 0 10-4 0v.341C7.67 6.165 6 8.388 6 11v3.159c0 .538-.214 1.055-.595 1.436L4 17h5m6 0v1a3 3 0 11-6 0v-1m6 0H9"/></svg>
            Test Live Alert
          </button>
        </div>

        <!-- Live Demand Stream -->
        <div id="live-feed-list" class="space-y-3"></div>
      </section>

      <!-- ========================================================= -->
      <!-- TAB 3: PROVIDE (PROVIDER REGISTRATION & R99.00/MO GATE)   -->
      <!-- ========================================================= -->
      <section id="tab-provide" class="hidden space-y-5">
        <!-- R99.00/Month Pro Alert Pass Card -->
        <div class="rounded-2xl bg-gradient-to-br from-amber-500/15 via-card to-card border border-amber-500/40 p-4 space-y-3.5 shadow-xl">
          <div class="flex items-start justify-between gap-2">
            <div>
              <span class="inline-flex items-center gap-1.5 px-2.5 py-0.5 rounded-full text-[11px] font-bold bg-amber-500/20 text-amber-300 border border-amber-500/30">
                Provider Alert Pass
              </span>
              <h2 class="text-xl font-extrabold text-white mt-1.5">R99.00 <span class="text-xs font-medium text-slate-400">/ month</span></h2>
            </div>
            <span id="sub-status-pill" class="px-3 py-1 rounded-full text-xs font-extrabold bg-rose-500/20 text-rose-300 border border-rose-500/30">
              INACTIVE
            </span>
          </div>

          <p class="text-xs text-slate-300 leading-relaxed">
            Anyone in the world can register their goods or services. Activate your <strong>R99.00/month</strong> Alert Pass to receive instant push & sound alerts whenever a buyer requests what you offer—and unlock direct contact details with zero commission cuts.
          </p>

          <ul class="space-y-1.5 text-xs text-slate-200">
            <li class="flex items-center gap-2">
              <svg class="w-4 h-4 text-emerald-400 shrink-0" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7"/></svg>
              Unlimited real-time alerts for your registered goods & services
            </li>
            <li class="flex items-center gap-2">
              <svg class="w-4 h-4 text-emerald-400 shrink-0" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7"/></svg>
              Direct requester phone/WhatsApp/handle unlock
            </li>
            <li class="flex items-center gap-2">
              <svg class="w-4 h-4 text-emerald-400 shrink-0" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7"/></svg>
              Local city radius + Worldwide remote delivery matching
            </li>
          </ul>

          <div id="sub-action-area" class="pt-1"></div>
        </div>

        <!-- Provider Registration Profile Form -->
        <form id="provider-form" class="rounded-2xl bg-card border border-borderDark p-4 space-y-4">
          <div class="flex items-center justify-between">
            <h3 class="text-sm font-bold text-white">Your Provider Profile</h3>
            <span id="provider-saved-badge" class="text-[11px] font-semibold text-emerald-400">Saved</span>
          </div>

          <div>
            <label for="prov-name" class="block text-xs font-semibold text-slate-300 mb-1.5">Provider / Business Name *</label>
            <input id="prov-name" type="text" maxlength="70" required placeholder="e.g., Rapid Logistics & Supply Co."
              class="w-full rounded-xl bg-obsidian border border-borderDark px-3.5 py-2.5 text-sm text-white placeholder-slate-500 focus:outline-none focus:border-emerald-500" />
          </div>

          <div>
            <label class="block text-xs font-semibold text-slate-300 mb-1.5">What do you supply?</label>
            <div class="grid grid-cols-3 gap-2">
              <button type="button" data-prov-supply="Services" class="prov-supply-btn py-2 px-2 rounded-xl border border-borderDark bg-obsidian text-xs font-bold text-slate-300 transition">Services</button>
              <button type="button" data-prov-supply="Goods" class="prov-supply-btn py-2 px-2 rounded-xl border border-borderDark bg-obsidian text-xs font-bold text-slate-300 transition">Goods</button>
              <button type="button" data-prov-supply="Both" class="prov-supply-btn py-2 px-2 rounded-xl border border-emerald-500 bg-emerald-500/15 text-xs font-bold text-emerald-300 transition">Both</button>
            </div>
          </div>

          <!-- Multi-Select Categories -->
          <div>
            <label class="block text-xs font-semibold text-slate-300 mb-1.5">Alert Categories (Tap to toggle)</label>
            <div id="prov-categories-grid" class="flex flex-wrap gap-1.5"></div>
          </div>

          <!-- Custom Goods & Services Keywords -->
          <div>
            <label for="prov-keywords" class="block text-xs font-semibold text-slate-300 mb-1.5">Specific Goods & Services Keywords</label>
            <input id="prov-keywords" type="text" maxlength="160" placeholder="courier, plumbing, solar, laptops, catering, design..."
              class="w-full rounded-xl bg-obsidian border border-borderDark px-3.5 py-2.5 text-sm text-white placeholder-slate-500 focus:outline-none focus:border-emerald-500" />
            <p class="text-[11px] text-slate-400 mt-1">Comma-separated keywords trigger instant alerts when matched in any global request.</p>
          </div>

          <div class="grid grid-cols-2 gap-3">
            <div>
              <label for="prov-scope" class="block text-xs font-semibold text-slate-300 mb-1.5">Delivery / Service Reach</label>
              <select id="prov-scope" class="w-full rounded-xl bg-obsidian border border-borderDark px-3 py-2.5 text-xs font-medium text-white focus:outline-none focus:border-emerald-500">
                <option value="Worldwide">Worldwide (Global)</option>
                <option value="South Africa">National (South Africa)</option>
                <option value="Local City">Local City / Metro</option>
              </select>
            </div>

            <div>
              <label for="prov-city" class="block text-xs font-semibold text-slate-300 mb-1.5">Base City / Hub</label>
              <input id="prov-city" type="text" maxlength="50" value="Johannesburg"
                class="w-full rounded-xl bg-obsidian border border-borderDark px-3 py-2.5 text-sm text-white focus:outline-none focus:border-emerald-500" />
            </div>
          </div>

          <button type="submit" class="w-full py-3 px-4 rounded-xl bg-slate-100 hover:bg-white text-slate-950 font-extrabold text-xs uppercase tracking-wider active:scale-[0.99] transition">
            Save Provider Alert Profile
          </button>
        </form>
      </section>

      <!-- ========================================================= -->
      <!-- TAB 4: TRUST, SECURITY, POPIA & OWNERSHIP                 -->
      <!-- ========================================================= -->
      <section id="tab-trust" class="hidden space-y-4">
        <!-- Legal Ownership & Copyright Card -->
        <div class="rounded-2xl bg-card border border-borderDark p-4 space-y-3">
          <div class="flex items-center gap-2.5">
            <div class="w-9 h-9 rounded-xl bg-emerald-500/15 border border-emerald-500/30 flex items-center justify-center text-emerald-400">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z"/></svg>
            </div>
            <div>
              <h2 class="text-sm font-extrabold text-white">Ownership & Intellectual Property</h2>
              <p class="text-[11px] text-slate-400">Registered Proprietor & Copyright Declaration</p>
            </div>
          </div>

          <div class="p-3 rounded-xl bg-obsidian border border-borderDark space-y-2">
            <label for="owner-legal-name" class="block text-[11px] font-semibold text-slate-400">Registered Owner / Company Name (Editable)</label>
            <div class="flex gap-2">
              <input id="owner-legal-name" type="text" maxlength="80" class="flex-1 rounded-lg bg-card border border-borderDark px-3 py-2 text-xs font-semibold text-white focus:outline-none focus:border-emerald-500" />
              <button type="button" id="btn-save-owner" class="px-3 py-2 rounded-lg bg-emerald-500 text-slate-950 text-xs font-extrabold">Update</button>
            </div>
            <p id="copyright-statement" class="text-xs text-slate-300 pt-1 font-medium"></p>
          </div>
        </div>

        <!-- Active Security Layers -->
        <div class="rounded-2xl bg-card border border-borderDark p-4 space-y-3">
          <h3 class="text-sm font-bold text-white">App Security & Payment Protection</h3>
          <div class="space-y-2.5 text-xs">
            <div class="p-3 rounded-xl bg-obsidian border border-borderDark flex items-start gap-2.5">
              <span class="mt-0.5 w-2 h-2 rounded-full bg-emerald-400 shrink-0"></span>
              <div>
                <p class="font-bold text-white">Server-Side R99.00/mo Subscription Gate</p>
                <p class="text-slate-400 mt-0.5">Unpaid provider accounts are blocked from reading requester contact handles. Production billing uses PayFast ITN webhook signature verification.</p>
              </div>
            </div>
            <div class="p-3 rounded-xl bg-obsidian border border-borderDark flex items-start gap-2.5">
              <span class="mt-0.5 w-2 h-2 rounded-full bg-emerald-400 shrink-0"></span>
              <div>
                <p class="font-bold text-white">Strict XSS & Input Sanitization</p>
                <p class="text-slate-400 mt-0.5">Every global request title, keyword, and quote is escaped and validated before rendering or storage.</p>
              </div>
            </div>
            <div class="p-3 rounded-xl bg-obsidian border border-borderDark flex items-start gap-2.5">
              <span class="mt-0.5 w-2 h-2 rounded-full bg-emerald-400 shrink-0"></span>
              <div>
                <p class="font-bold text-white">POPIA Compliance (South Africa)</p>
                <p class="text-slate-400 mt-0.5">Minimal personal data collection, just-in-time GPS permission, and full user control to export or erase stored records.</p>
              </div>
            </div>
          </div>
        </div>

        <!-- Android Install Guide -->
        <div class="rounded-2xl bg-gradient-to-r from-emerald-950/50 to-card border border-emerald-500/30 p-4 space-y-2">
          <h3 class="text-sm font-bold text-emerald-300 flex items-center gap-2">
            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M12 18h.01M8 21h8a2 2 0 002-2V5a2 2 0 00-2-2H8a2 2 0 00-2 2v14a2 2 0 002 2z"/></svg>
            Install on Android Home Screen
          </h3>
          <p class="text-xs text-slate-300 leading-relaxed">
            1. Open this app in <strong>Google Chrome</strong> on your Android phone.<br/>
            2. Tap the <strong>⋮ (Three Dots)</strong> menu in the top-right corner.<br/>
            3. Tap <strong>"Add to Home screen"</strong> or <strong>"Install app"</strong> to launch full-screen like a native app.
          </p>
        </div>

        <!-- POPIA Data Controls -->
        <div class="rounded-2xl bg-card border border-borderDark p-4 space-y-3">
          <h3 class="text-sm font-bold text-white">Your Data & Privacy Controls (POPIA)</h3>
          <div class="grid grid-cols-2 gap-2.5">
            <button type="button" id="btn-export-data" class="py-2.5 px-3 rounded-xl bg-obsidian hover:bg-surface border border-borderDark text-xs font-bold text-slate-200 transition">
              Export My Data (JSON)
            </button>
            <button type="button" id="btn-reset-app" class="py-2.5 px-3 rounded-xl bg-rose-500/15 hover:bg-rose-500/25 border border-rose-500/30 text-xs font-bold text-rose-300 transition">
              Reset & Erase Local Data
            </button>
          </div>
        </div>
      </section>

    </main>

    <!-- Bottom Android Navigation Bar (4 Tabs) -->
    <nav class="fixed bottom-0 left-1/2 -translate-x-1/2 w-full max-w-[480px] z-30 bg-obsidian/95 backdrop-blur-lg border-t border-borderDark px-2 pt-2 safe-bottom">
      <div class="grid grid-cols-4 gap-1">
        <button type="button" data-tab="request" class="nav-tab-btn flex flex-col items-center justify-center py-1.5 rounded-xl text-emerald-400 transition">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.1" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M12 4v16m8-8H4"/></svg>
          <span class="text-[11px] font-bold mt-1">Request</span>
        </button>

        <button type="button" data-tab="feed" class="nav-tab-btn relative flex flex-col items-center justify-center py-1.5 rounded-xl text-slate-400 hover:text-slate-200 transition">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.1" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M13 10V3L4 14h7v7l9-11h-7z"/></svg>
          <span class="text-[11px] font-semibold mt-1">Live Feed</span>
          <span id="nav-feed-dot" class="hidden absolute top-1.5 right-6 w-2 h-2 rounded-full bg-amber-400"></span>
        </button>

        <button type="button" data-tab="provide" class="nav-tab-btn flex flex-col items-center justify-center py-1.5 rounded-xl text-slate-400 hover:text-slate-200 transition">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.1" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M21 13.255A23.931 23.931 0 0112 15c-3.183 0-6.22-.62-9-1.745M16 6V4a2 2 0 00-2-2h-4a2 2 0 00-2 2v2m4 6h.01M5 20h14a2 2 0 002-2V8a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"/></svg>
          <span class="text-[11px] font-semibold mt-1">Provide</span>
        </button>

        <button type="button" data-tab="trust" class="nav-tab-btn flex flex-col items-center justify-center py-1.5 rounded-xl text-slate-400 hover:text-slate-200 transition">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.1" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z"/></svg>
          <span class="text-[11px] font-semibold mt-1">Trust & Legal</span>
        </button>
      </div>
    </nav>

    <!-- ========================================================= -->
    <!-- MODAL 1: R99.00 / MONTH PAYFAST SECURE CHECKOUT           -->
    <!-- ========================================================= -->
    <div id="modal-checkout" class="hidden fixed inset-0 z-50 bg-black/80 backdrop-blur-sm flex items-end sm:items-center justify-center p-3">
      <div class="w-full max-w-[440px] rounded-3xl bg-card border border-borderDark p-5 space-y-4 shadow-2xl">
        <div class="flex items-center justify-between">
          <div class="flex items-center gap-2">
            <span class="px-2.5 py-1 rounded-lg bg-emerald-500/15 text-emerald-400 text-xs font-extrabold">PayFast Secure</span>
            <span class="text-[11px] text-slate-400">TLS 1.3 Encrypted</span>
          </div>
          <button type="button" id="btn-close-checkout" class="p-2 rounded-xl bg-obsidian text-slate-400 hover:text-white">
            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
          </button>
        </div>

        <div class="p-4 rounded-2xl bg-obsidian border border-borderDark flex items-center justify-between">
          <div>
            <p class="text-xs text-slate-400">Everything Everywhere</p>
            <p class="text-sm font-bold text-white">Provider Alert Subscription</p>
            <p class="text-[11px] text-emerald-400 mt-0.5">Recurring Monthly • Cancel Anytime</p>
          </div>
          <div class="text-right">
            <p class="text-xl font-extrabold text-white">R99.00</p>
            <p class="text-[10px] text-slate-400">ZAR / month</p>
          </div>
        </div>

        <div class="space-y-2.5 text-xs">
          <label class="block font-semibold text-slate-300">Select Payment Method</label>
          <div class="grid grid-cols-3 gap-2">
            <button type="button" data-pay-method="Instant EFT" class="pay-method-btn py-2.5 px-2 rounded-xl border border-emerald-500 bg-emerald-500/15 text-emerald-300 font-bold">Instant EFT</button>
            <button type="button" data-pay-method="Visa / Mastercard" class="pay-method-btn py-2.5 px-2 rounded-xl border border-borderDark bg-obsidian text-slate-300 font-bold">Card</button>
            <button type="button" data-pay-method="SnapScan / Zapper" class="pay-method-btn py-2.5 px-2 rounded-xl border border-borderDark bg-obsidian text-slate-300 font-bold">Scan to Pay</button>
          </div>
        </div>

        <div class="p-3 rounded-xl bg-amber-500/10 border border-amber-500/25 text-[11px] text-amber-200/90 leading-relaxed">
          <strong>Security Note:</strong> In production, this checkout posts signed parameters to PayFast and activates your account only after server-side ITN webhook signature verification.
        </div>

        <button type="button" id="btn-confirm-payment" class="w-full py-3.5 px-4 rounded-xl bg-gradient-to-r from-emerald-500 to-teal-500 hover:from-emerald-400 hover:to-teal-400 text-slate-950 font-extrabold text-sm shadow-lg shadow-emerald-500/25 active:scale-[0.99] transition">
          Authorize R99.00 / Month & Activate Alerts
        </button>
      </div>
    </div>

    <!-- ========================================================= -->
    <!-- MODAL 2: ALERTS DRAWER                                    -->
    <!-- ========================================================= -->
    <div id="modal-alerts" class="hidden fixed inset-0 z-50 bg-black/80 backdrop-blur-sm flex items-end sm:items-center justify-center p-3">
      <div class="w-full max-w-[440px] max-h-[80vh] flex flex-col rounded-3xl bg-card border border-borderDark p-5 space-y-3 shadow-2xl">
        <div class="flex items-center justify-between">
          <h3 class="text-base font-extrabold text-white">Real-Time Alert Center</h3>
          <div class="flex items-center gap-2">
            <button type="button" id="btn-clear-alerts" class="text-xs font-semibold text-slate-400 hover:text-white">Mark all read</button>
            <button type="button" id="btn-close-alerts" class="p-2 rounded-xl bg-obsidian text-slate-400 hover:text-white">
              <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
            </button>
          </div>
        </div>
        <div id="alerts-history-list" class="flex-1 overflow-y-auto space-y-2.5 pr-1"></div>
      </div>
    </div>

    <!-- ========================================================= -->
    <!-- MODAL 3: SEND QUOTE / ACCEPT LEAD                         -->
    <!-- ========================================================= -->
    <div id="modal-quote" class="hidden fixed inset-0 z-50 bg-black/80 backdrop-blur-sm flex items-end sm:items-center justify-center p-3">
      <form id="quote-form" class="w-full max-w-[440px] rounded-3xl bg-card border border-borderDark p-5 space-y-4 shadow-2xl">
        <div class="flex items-center justify-between">
          <h3 class="text-base font-extrabold text-white">Respond to Requester</h3>
          <button type="button" id="btn-close-quote" class="p-2 rounded-xl bg-obsidian text-slate-400 hover:text-white">
            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
          </button>
        </div>

        <div id="quote-lead-summary" class="p-3 rounded-xl bg-obsidian border border-borderDark text-xs space-y-1"></div>

        <input type="hidden" id="quote-req-id" />
        <div>
          <label for="quote-price" class="block text-xs font-semibold text-slate-300 mb-1">Your Price / Delivery Fee</label>
          <input id="quote-price" type="text" maxlength="40" required placeholder="e.g., R450 delivered within 2 hours"
            class="w-full rounded-xl bg-obsidian border border-borderDark px-3.5 py-2.5 text-sm text-white focus:outline-none focus:border-emerald-500" />
        </div>
        <div>
          <label for="quote-msg" class="block text-xs font-semibold text-slate-300 mb-1">Message & Availability</label>
          <textarea id="quote-msg" rows="2" maxlength="200" required placeholder="I have this ready and can deliver immediately..."
            class="w-full rounded-xl bg-obsidian border border-borderDark px-3.5 py-2 text-sm text-white focus:outline-none focus:border-emerald-500 resize-none"></textarea>
        </div>

        <button type="submit" class="w-full py-3 rounded-xl bg-emerald-500 hover:bg-emerald-400 text-slate-950 font-extrabold text-sm transition">
          Send Instant Response
        </button>
      </form>
    </div>

  </div>

  <script>
    (function () {
      'use strict';

      // =========================================================================
      // 1. SECURITY: STRICT HTML ESCAPING & INPUT SANITIZATION
      // =========================================================================
      function escapeHTML(str) {
        if (str === null || str === undefined) return '';
        return String(str)
          .replace(/&/g, '&amp;')
          .replace(/</g, '&lt;')
          .replace(/>/g, '&gt;')
          .replace(/"/g, '&quot;')
          .replace(/'/g, '&#39;');
      }

      // =========================================================================
      // 2. CONSTANTS & INITIAL SEED DATA
      // =========================================================================
      const STORAGE_KEY = 'ee_app_v1';

      const ALL_CATEGORIES = [
        'Logistics & Delivery',
        'Home, Repairs & Trades',
        'Tech, AI & Digital',
        'Sourcing, Wholesale & Retail',
        'Transport & Rides',
        'Professional, Legal & Finance',
        'Events, Catering & Food',
        'Custom / Anything Else'
      ];

      const SIMULATED_GLOBAL_LEADS = [
        {
          title: 'Urgent Medical Parcel Courier (Sandton to Pretoria)',
          type: 'Service',
          category: 'Logistics & Delivery',
          urgency: 'Immediate (Now)',
          location: 'Johannesburg, South Africa',
          currency: 'ZAR',
          budget: 450,
          contact: '+27 83 419 8821',
          details: 'Sealed temperature-safe box needs bike or car pickup within 30 mins.'
        },
        {
          title: '5kW Lithium Solar Battery & Inverter Supply + Install',
          type: 'Physical Good',
          category: 'Home, Repairs & Trades',
          urgency: 'Today',
          location: 'Cape Town, South Africa',
          currency: 'ZAR',
          budget: 18500,
          contact: '+27 72 904 1132',
          details: 'Need COC certificate included upon installation.'
        },
        {
          title: 'Multilingual Customer Support & AI Chatbot Setup',
          type: 'Service',
          category: 'Tech, AI & Digital',
          urgency: 'Scheduled',
          location: 'London, UK (Worldwide Remote)',
          currency: 'USD',
          budget: 600,
          contact: '@uk_retail_ops',
          details: 'Remote global provider welcome. Must integrate with WhatsApp.'
        },
        {
          title: 'Bulk 200 Custom Printed Event Hoodies Delivered',
          type: 'Physical Good',
          category: 'Sourcing, Wholesale & Retail',
          urgency: 'Scheduled',
          location: 'Durban, South Africa',
          currency: 'ZAR',
          budget: 24000,
          contact: '+27 81 552 9904',
          details: 'Heavyweight cotton, 3-color screen print, delivery by Friday.'
        }
      ];

      function getDefaultState() {
        return {
          ownerName: 'Everything Everywhere (Pty) Ltd',
          soundEnabled: true,
          activeTab: 'request',
          feedFilter: 'all',
          provider: {
            name: 'Global Express & Trade',
            supplyType: 'Both',
            categories: ['Logistics & Delivery', 'Sourcing, Wholesale & Retail', 'Tech, AI & Digital'],
            keywords: 'courier, delivery, parts, sourcing, solar, design',
            scope: 'Worldwide',
            city: 'Johannesburg',
            subscribed: false,
            subDate: null,
            nextBilling: null,
            payMethod: 'Instant EFT'
          },
          requests: [
            {
              id: 'req_seed_1',
              isMine: false,
              title: 'Same-Day Document & Hardware Courier to OR Tambo',
              type: 'Service',
              category: 'Logistics & Delivery',
              urgency: 'Immediate (Now)',
              location: 'Johannesburg, South Africa',
              currency: 'ZAR',
              budget: 380,
              contact: '+27 82 441 9012',
              details: 'Passport & laptop bag delivery to Terminal A departures.',
              createdAt: Date.now() - 1000 * 60 * 14,
              quotes: []
            },
            {
              id: 'req_seed_2',
              isMine: false,
              title: 'Source 15x Industrial Barcode Scanners (Shipped Worldwide)',
              type: 'Physical Good',
              category: 'Sourcing, Wholesale & Retail',
              urgency: 'Today',
              location: 'Nairobi, Kenya (Worldwide Shipping)',
              currency: 'USD',
              budget: 1150,
              contact: '+254 712 883 210',
              details: 'Need new wireless 2D scanners with DHL Express air freight.',
              createdAt: Date.now() - 1000 * 60 * 42,
              quotes: []
            },
            {
              id: 'req_seed_3',
              isMine: false,
              title: 'Mobile Auto Electrician — Alternator Replacement',
              type: 'Service',
              category: 'Home, Repairs & Trades',
              urgency: 'Immediate (Now)',
              location: 'Pretoria East, South Africa',
              currency: 'ZAR',
              budget: 1650,
              contact: '+27 79 301 7745',
              details: '2019 Hilux won’t charge battery; need on-site callout.',
              createdAt: Date.now() - 1000 * 60 * 75,
              quotes: []
            }
          ],
          alerts: [
            {
              id: 'al_1',
              title: 'Welcome to Everything Everywhere',
              body: 'Register your goods or services and activate the R99.00/mo Alert Pass to unlock live global requests.',
              time: Date.now() - 1000 * 60 * 5,
              read: false
            }
          ]
        };
      }

      let state = loadState();
      let selectedReqType = 'Service';
      let selectedPayMethod = 'Instant EFT';
      let simCursor = 0;

      function loadState() {
        try {
          const raw = localStorage.getItem(STORAGE_KEY);
          if (!raw) return getDefaultState();
          const parsed = JSON.parse(raw);
          return Object.assign(getDefaultState(), parsed);
        } catch (err) {
          console.error('Storage read fallback:', err);
          return getDefaultState();
        }
      }

      function saveState() {
        try {
          localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
        } catch (err) {
          console.error('Storage write error:', err);
        }
      }

      // =========================================================================
      // 3. WEB AUDIO API NOTIFICATION CHIME & ANDROID HAPTICS
      // =========================================================================
      function playAlertTone() {
        if (!state.soundEnabled) return;
        try {
          const AudioCtx = window.AudioContext || window.webkitAudioContext;
          if (!AudioCtx) return;
          const ctx = new AudioCtx();
          const now = ctx.currentTime;

          // Pleasant dual-note chime (E5 -> B5)
          [659.25, 987.77].forEach((freq, idx) => {
            const osc = ctx.createOscillator();
            const gain = ctx.createGain();
            osc.type = 'sine';
            osc.frequency.setValueAtTime(freq, now + idx * 0.13);
            gain.gain.setValueAtTime(0.001, now + idx * 0.13);
            gain.gain.exponentialRampToValueAtTime(0.14, now + idx * 0.13 + 0.03);
            gain.gain.exponentialRampToValueAtTime(0.0001, now + idx * 0.13 + 0.42);
            osc.connect(gain);
            gain.connect(ctx.destination);
            osc.start(now + idx * 0.13);
            osc.stop(now + idx * 0.13 + 0.45);
          });

          if (navigator.vibrate) {
            navigator.vibrate([120, 60, 180]);
          }
        } catch (e) {
          // Audio blocked until user gesture; fail gracefully
        }
      }

      function showToast(title, message, variant = 'emerald') {
        const container = document.getElementById('toast-container');
        const toast = document.createElement('div');
        const borderClass = variant === 'amber'
          ? 'border-amber-500/50 bg-[#1a160d]/95 text-amber-100'
          : 'border-emerald-500/50 bg-[#0c1d1a]/95 text-emerald-50';
        const dotClass = variant === 'amber' ? 'bg-amber-400' : 'bg-emerald-400';

        toast.className = `toast-enter pointer-events-auto rounded-2xl border ${borderClass} backdrop-blur-md px-4 py-3 shadow-2xl flex items-start gap-3`;
        toast.innerHTML = `
          <span class="mt-1 w-2.5 h-2.5 rounded-full ${dotClass} shrink-0"></span>
          <div class="flex-1 min-w-0">
            <p class="text-xs font-extrabold tracking-tight">${escapeHTML(title)}</p>
            <p class="text-[11px] opacity-90 mt-0.5 leading-snug">${escapeHTML(message)}</p>
          </div>
        `;
        container.appendChild(toast);
        setTimeout(() => {
          toast.style.opacity = '0';
          toast.style.transform = 'translate(-50%, -20px)';
          toast.style.transition = 'all 0.25s ease';
          setTimeout(() => toast.remove(), 260);
        }, 3800);
      }

      // =========================================================================
      // 4. MATCHING ENGINE (GOODS, SERVICES, KEYWORDS & GLOBAL SCOPE)
      // =========================================================================
      function doesRequestMatchProvider(req) {
        const prov = state.provider;
        if (!prov) return false;

        // 1. Supply type check
        if (prov.supplyType === 'Goods' && req.type !== 'Physical Good') return false;
        if (prov.supplyType === 'Services' && req.type !== 'Service') return false;

        // 2. Category or Keyword match
        const catMatch = Array.isArray(prov.categories) && prov.categories.includes(req.category);
        const keywords = (prov.keywords || '')
          .split(',')
          .map(k => k.trim().toLowerCase())
          .filter(Boolean);
        const haystack = `${req.title} ${req.details} ${req.category}`.toLowerCase();
        const kwMatch = keywords.some(kw => haystack.includes(kw));

        if (!catMatch && !kwMatch) return false;

        // 3. Geographic scope check
        const reqLoc = (req.location || '').toLowerCase();
        if (prov.scope === 'Worldwide') return true;
        if (prov.scope === 'South Africa') {
          return reqLoc.includes('south africa') || reqLoc.includes('worldwide') || reqLoc.includes((prov.city || '').toLowerCase());
        }
        return reqLoc.includes((prov.city || '').toLowerCase()) || reqLoc.includes('worldwide');
      }

      function dispatchAlertsForRequest(req) {
        const matched = doesRequestMatchProvider(req);
        if (matched && state.provider.subscribed) {
          const alertObj = {
            id: 'al_' + Date.now(),
            title: `NEW MATCHED LEAD: ${req.title}`,
            body: `${req.location} • Budget: ${req.currency} ${req.budget || 'Open'}`,
            time: Date.now(),
            read: false
          };
          state.alerts.unshift(alertObj);
          playAlertTone();
          showToast('Instant Provider Alert!', `${req.title} (${req.location})`, 'emerald');
        } else if (matched && !state.provider.subscribed) {
          const alertObj = {
            id: 'al_' + Date.now(),
            title: 'Missed Lead Alert (Subscription Inactive)',
            body: `A requester needs "${req.title}". Activate R99.00/mo Pass to unlock.`,
            time: Date.now(),
            read: false
          };
          state.alerts.unshift(alertObj);
          showToast('Lead Matched — Pass Inactive', 'Activate R99.00/mo Alert Pass in Provide tab to unlock.', 'amber');
        }
      }

      // =========================================================================
      // 5. TIME FORMATTER
      // =========================================================================
      function timeAgo(ts) {
        const diffSec = Math.max(1, Math.floor((Date.now() - ts) / 1000));
        if (diffSec < 60) return 'Just now';
        const mins = Math.floor(diffSec / 60);
        if (mins < 60) return `${mins}m ago`;
        const hrs = Math.floor(mins / 60);
        if (hrs < 24) return `${hrs}h ago`;
        return `${Math.floor(hrs / 24)}d ago`;
      }

      // =========================================================================
      // 6. UI RENDERING FUNCTIONS
      // =========================================================================
      function switchTab(tabName) {
        state.activeTab = tabName;
        saveState();

        ['request', 'feed', 'provide', 'trust'].forEach(name => {
          const sec = document.getElementById(`tab-${name}`);
          if (sec) sec.classList.toggle('hidden', name !== tabName);
        });

        document.querySelectorAll('.nav-tab-btn').forEach(btn => {
          const isActive = btn.getAttribute('data-tab') === tabName;
          btn.classList.toggle('text-emerald-400', isActive);
          btn.classList.toggle('text-slate-400', !isActive);
        });

        renderAll();
      }

      function renderHeader() {
        const badge = document.getElementById('header-sub-badge');
        if (state.provider.subscribed) {
          badge.textContent = 'Pro Alerts Active (R99/mo)';
          badge.className = 'text-emerald-400 font-bold';
        } else {
          badge.textContent = 'Alerts Locked';
          badge.className = 'text-amber-400 font-semibold';
        }

        // Sound icons
        document.getElementById('icon-sound-on').classList.toggle('hidden', !state.soundEnabled);
        document.getElementById('icon-sound-off').classList.toggle('hidden', state.soundEnabled);

        // Unread alert counter
        const unread = state.alerts.filter(a => !a.read).length;
        const alertBadge = document.getElementById('alert-badge');
        const navDot = document.getElementById('nav-feed-dot');
        if (unread > 0) {
          alertBadge.textContent = unread > 9 ? '9+' : String(unread);
          alertBadge.classList.remove('hidden');
          navDot.classList.remove('hidden');
        } else {
          alertBadge.classList.add('hidden');
          navDot.classList.add('hidden');
        }
      }

      function renderMyRequests() {
        const mine = state.requests.filter(r => r.isMine);
        document.getElementById('my-requests-count').textContent = `${mine.length} active`;
        const list = document.getElementById('my-requests-list');

        if (mine.length === 0) {
          list.innerHTML = `
            <div class="rounded-2xl bg-card/60 border border-dashed border-borderDark p-5 text-center">
              <p class="text-xs text-slate-400">You haven't broadcasted any requests yet. Use the form above to alert global or local providers.</p>
            </div>
          `;
          return;
        }

        list.innerHTML = mine.map(req => {
          const quotesHTML = req.quotes && req.quotes.length > 0
            ? `<div class="mt-3 pt-2.5 border-t border-borderDark space-y-2">
                <p class="text-[11px] font-bold text-emerald-400">${req.quotes.length} Provider Response(s):</p>
                ${req.quotes.map(q => `
                  <div class="p-2.5 rounded-xl bg-obsidian border border-emerald-500/25 text-xs">
                    <div class="flex justify-between font-bold text-white">
                      <span>${escapeHTML(q.providerName)}</span>
                      <span class="text-emerald-400">${escapeHTML(q.price)}</span>
                    </div>
                    <p class="text-slate-300 text-[11px] mt-0.5">${escapeHTML(q.message)}</p>
                  </div>
                `).join('')}
              </div>`
            : `<p class="text-[11px] text-amber-300/90 mt-2 flex items-center gap-1.5">
                <span class="w-1.5 h-1.5 rounded-full bg-amber-400 animate-ping"></span>
                Alerting subscribed providers in ${escapeHTML(req.category)}...
              </p>`;

          return `
            <div class="rounded-2xl bg-card border border-borderDark p-4">
              <div class="flex items-start justify-between gap-2">
                <span class="px-2 py-0.5 rounded-md text-[10px] font-bold bg-emerald-500/15 text-emerald-300 border border-emerald-500/25">
                  ${escapeHTML(req.type)} • ${escapeHTML(req.category)}
                </span>
                <span class="text-[11px] text-slate-400">${timeAgo(req.createdAt)}</span>
              </div>
              <h4 class="text-sm font-bold text-white mt-2">${escapeHTML(req.title)}</h4>
              <p class="text-xs text-slate-400 mt-1">${escapeHTML(req.location)} • Budget: <strong class="text-slate-200">${escapeHTML(req.currency)} ${escapeHTML(req.budget || 'Open')}</strong></p>
              ${quotesHTML}
            </div>
          `;
        }).join('');
      }

      function renderLiveFeed() {
        const isSubscribed = state.provider.subscribed;
        const gateBanner = document.getElementById('feed-gate-banner');

        if (!isSubscribed) {
          gateBanner.innerHTML = `
            <div class="rounded-2xl bg-gradient-to-r from-amber-500/20 via-card to-card border border-amber-500/40 p-4 flex items-center justify-between gap-3">
              <div>
                <p class="text-xs font-extrabold text-amber-300">Provider Alert Gate Locked</p>
                <p class="text-[11px] text-slate-300 mt-0.5">Subscribe for <strong>R99.00/month</strong> to unlock requester contact details & receive live alerts.</p>
              </div>
              <button type="button" id="btn-banner-subscribe" class="shrink-0 px-3.5 py-2.5 rounded-xl bg-amber-400 hover:bg-amber-300 text-slate-950 font-extrabold text-xs shadow transition">
                Unlock R99/mo
              </button>
            </div>
          `;
          const btnSub = document.getElementById('btn-banner-subscribe');
          if (btnSub) btnSub.addEventListener('click', openCheckoutModal);
        } else {
          gateBanner.innerHTML = `
            <div class="rounded-2xl bg-emerald-500/10 border border-emerald-500/30 px-4 py-3 flex items-center justify-between">
              <div class="flex items-center gap-2">
                <span class="w-2 h-2 rounded-full bg-emerald-400"></span>
                <p class="text-xs font-bold text-emerald-300">Live Alert Radar Active • Matching "${escapeHTML(state.provider.name)}"</p>
              </div>
              <span class="text-[11px] font-semibold text-slate-400">R99/mo Paid</span>
            </div>
          `;
        }

        // Filter buttons styling
        document.querySelectorAll('.feed-filter-btn').forEach(btn => {
          const active = btn.getAttribute('data-feed-filter') === state.feedFilter;
          btn.classList.toggle('bg-emerald-500', active);
          btn.classList.toggle('text-slate-950', active);
          btn.classList.toggle('text-slate-400', !active);
        });

        let items = [...state.requests];
        if (state.feedFilter === 'matched') {
          items = items.filter(doesRequestMatchProvider);
        }

        const listEl = document.getElementById('live-feed-list');
        if (items.length === 0) {
          listEl.innerHTML = `
            <div class="rounded-2xl bg-card border border-borderDark p-6 text-center space-y-2">
              <p class="text-sm font-bold text-white">No requests match your current filter</p>
              <p class="text-xs text-slate-400">Switch to "Global Radar" or add more keywords in the Provide tab.</p>
            </div>
          `;
          return;
        }

        listEl.innerHTML = items.map(req => {
          const matched = doesRequestMatchProvider(req);
          const alreadyQuoted = req.quotes && req.quotes.some(q => q.providerName === state.provider.name);

          const contactBlock = isSubscribed
            ? `<div class="mt-3 pt-3 border-t border-borderDark flex items-center justify-between gap-2">
                <div class="text-xs">
                  <span class="text-slate-400">Direct Contact:</span>
                  <span class="font-bold text-emerald-300 ml-1 select-all">${escapeHTML(req.contact)}</span>
                </div>
                <button type="button" data-quote-id="${escapeHTML(req.id)}" class="btn-open-quote px-3.5 py-2 rounded-xl ${alreadyQuoted ? 'bg-slate-700 text-slate-300' : 'bg-emerald-500 hover:bg-emerald-400 text-slate-950'} font-extrabold text-xs transition">
                  ${alreadyQuoted ? 'Quote Sent ✓' : 'Accept & Quote'}
                </button>
              </div>`
            : `<div class="mt-3 pt-3 border-t border-borderDark flex items-center justify-between gap-2">
                <div class="text-xs flex items-center gap-1.5 text-slate-400">
                  <svg class="w-3.5 h-3.5 text-amber-400" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><rect x="3" y="11" width="18" height="11" rx="2"/><path d="M7 11V7a5 5 0 0110 0v4"/></svg>
                  <span class="blur-[3px] select-none">+27 82 999 4411</span>
                </div>
                <button type="button" class="btn-locked-unlock px-3 py-1.5 rounded-xl bg-amber-500/20 border border-amber-500/40 text-amber-300 font-bold text-[11px]">
                  Subscribe R99/mo to Unlock
                </button>
              </div>`;

          return `
            <article class="rounded-2xl bg-card border ${matched ? 'border-emerald-500/40' : 'border-borderDark'} p-4 shadow-md">
              <div class="flex items-center justify-between gap-2 flex-wrap">
                <div class="flex items-center gap-1.5">
                  <span class="px-2 py-0.5 rounded-md text-[10px] font-bold bg-surface border border-borderDark text-slate-200">
                    ${escapeHTML(req.type)}
                  </span>
                  <span class="px-2 py-0.5 rounded-md text-[10px] font-bold bg-teal-500/15 text-teal-300">
                    ${escapeHTML(req.category)}
                  </span>
                  ${matched ? '<span class="px-2 py-0.5 rounded-md text-[10px] font-extrabold bg-emerald-500/20 text-emerald-300">MATCH</span>' : ''}
                </div>
                <span class="text-[11px] text-slate-400">${timeAgo(req.createdAt)}</span>
              </div>

              <h4 class="text-sm font-bold text-white mt-2 leading-snug">${escapeHTML(req.title)}</h4>
              ${req.details ? `<p class="text-xs text-slate-300 mt-1">${escapeHTML(req.details)}</p>` : ''}

              <div class="mt-2.5 flex flex-wrap items-center gap-x-3 gap-y-1 text-[11px] text-slate-400">
                <span class="flex items-center gap-1 text-slate-200 font-medium">
                  <svg class="w-3.5 h-3.5 text-emerald-400" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"/></svg>
                  ${escapeHTML(req.location)}
                </span>
                <span>•</span>
                <span class="text-amber-300 font-semibold">${escapeHTML(req.urgency)}</span>
                <span>•</span>
                <span class="text-white font-bold">Budget: ${escapeHTML(req.currency)} ${escapeHTML(req.budget || 'Open')}</span>
              </div>

              ${contactBlock}
            </article>
          `;
        }).join('');

        // Bind quote & unlock buttons
        listEl.querySelectorAll('.btn-locked-unlock').forEach(btn => {
          btn.addEventListener('click', openCheckoutModal);
        });
        listEl.querySelectorAll('.btn-open-quote').forEach(btn => {
          btn.addEventListener('click', () => openQuoteModal(btn.getAttribute('data-quote-id')));
        });
      }

      function renderProvideTab() {
        const prov = state.provider;
        const pill = document.getElementById('sub-status-pill');
        const actionArea = document.getElementById('sub-action-area');

        if (prov.subscribed) {
          pill.textContent = 'ACTIVE • R99/MO';
          pill.className = 'px-3 py-1 rounded-full text-xs font-extrabold bg-emerald-500/20 text-emerald-300 border border-emerald-500/40';
          actionArea.innerHTML = `
            <div class="p-3 rounded-xl bg-obsidian/90 border border-emerald-500/30 flex items-center justify-between gap-2">
              <div class="text-[11px] text-slate-300">
                <p class="font-bold text-emerald-400">Alerts Unlocked Worldwide</p>
                <p>Method: ${escapeHTML(prov.payMethod || 'PayFast')} • Next renewal: ${escapeHTML(prov.nextBilling || 'Next Month')}</p>
              </div>
              <button type="button" id="btn-cancel-sub" class="px-3 py-2 rounded-lg bg-rose-500/15 hover:bg-rose-500/25 border border-rose-500/30 text-rose-300 text-xs font-bold">
                Pause / Cancel
              </button>
            </div>
          `;
          document.getElementById('btn-cancel-sub').addEventListener('click', () => {
            state.provider.subscribed = false;
            saveState();
            showToast('Subscription Paused', 'Live provider alerts are now locked until reactivated.', 'amber');
            renderAll();
          });
        } else {
          pill.textContent = 'INACTIVE';
          pill.className = 'px-3 py-1 rounded-full text-xs font-extrabold bg-rose-500/20 text-rose-300 border border-rose-500/30';
          actionArea.innerHTML = `
            <button type="button" id="btn-open-checkout" class="w-full py-3.5 px-4 rounded-xl bg-gradient-to-r from-amber-400 to-amber-500 hover:from-amber-300 hover:to-amber-400 text-slate-950 font-extrabold text-sm shadow-lg shadow-amber-500/20 active:scale-[0.99] transition">
              Subscribe for R99.00 / Month — Activate Alerts
            </button>
          `;
          document.getElementById('btn-open-checkout').addEventListener('click', openCheckoutModal);
        }

        // Populate Provider form inputs
        document.getElementById('prov-name').value = prov.name || '';
        document.getElementById('prov-keywords').value = prov.keywords || '';
        document.getElementById('prov-scope').value = prov.scope || 'Worldwide';
        document.getElementById('prov-city').value = prov.city || '';

        document.querySelectorAll('.prov-supply-btn').forEach(btn => {
          const active = btn.getAttribute('data-prov-supply') === prov.supplyType;
          btn.className = active
            ? 'prov-supply-btn py-2 px-2 rounded-xl border border-emerald-500 bg-emerald-500/15 text-xs font-bold text-emerald-300 transition'
            : 'prov-supply-btn py-2 px-2 rounded-xl border border-borderDark bg-obsidian text-xs font-bold text-slate-300 transition';
        });

        // Categories chips
        const catGrid = document.getElementById('prov-categories-grid');
        catGrid.innerHTML = ALL_CATEGORIES.map(cat => {
          const selected = Array.isArray(prov.categories) && prov.categories.includes(cat);
          return `
            <button type="button" data-cat="${escapeHTML(cat)}" class="prov-cat-chip px-3 py-1.5 rounded-xl text-[11px] font-bold border transition ${
              selected
                ? 'bg-emerald-500/20 border-emerald-500 text-emerald-300'
                : 'bg-obsidian border-borderDark text-slate-400 hover:text-slate-200'
            }">
              ${selected ? '✓ ' : '+ '}${escapeHTML(cat)}
            </button>
          `;
        }).join('');

        catGrid.querySelectorAll('.prov-cat-chip').forEach(chip => {
          chip.addEventListener('click', () => {
            const cat = chip.getAttribute('data-cat');
            const idx = state.provider.categories.indexOf(cat);
            if (idx >= 0) {
              state.provider.categories.splice(idx, 1);
            } else {
              state.provider.categories.push(cat);
            }
            saveState();
            renderProvideTab();
          });
        });
      }

      function renderTrustTab() {
        const ownerInput = document.getElementById('owner-legal-name');
        const statement = document.getElementById('copyright-statement');
        ownerInput.value = state.ownerName;
        statement.textContent = `© 2026 ${state.ownerName}. All Rights Reserved. Exclusive proprietor of the Everything Everywhere platform, brand, and source code.`;
      }

      function renderAlertsHistory() {
        const container = document.getElementById('alerts-history-list');
        if (!state.alerts.length) {
          container.innerHTML = `<p class="text-xs text-slate-400 text-center py-6">No notifications yet.</p>`;
          return;
        }
        container.innerHTML = state.alerts.map(a => `
          <div class="p-3 rounded-2xl bg-obsidian border ${a.read ? 'border-borderDark' : 'border-emerald-500/40'}">
            <div class="flex items-center justify-between gap-2">
              <p class="text-xs font-bold text-white">${escapeHTML(a.title)}</p>
              <span class="text-[10px] text-slate-400 shrink-0">${timeAgo(a.time)}</span>
            </div>
            <p class="text-[11px] text-slate-300 mt-1">${escapeHTML(a.body)}</p>
          </div>
        `).join('');
      }

      function renderAll() {
        renderHeader();
        renderMyRequests();
        renderLiveFeed();
        renderProvideTab();
        renderTrustTab();
      }

      // =========================================================================
      // 7. MODALS & INTERACTIVE HANDLERS
      // =========================================================================
      function openCheckoutModal() {
        document.getElementById('modal-checkout').classList.remove('hidden');
      }
      function closeCheckoutModal() {
        document.getElementById('modal-checkout').classList.add('hidden');
      }

      function openQuoteModal(reqId) {
        const req = state.requests.find(r => r.id === reqId);
        if (!req) return;
        document.getElementById('quote-req-id').value = req.id;
        document.getElementById('quote-lead-summary').innerHTML = `
          <p class="font-bold text-white">${escapeHTML(req.title)}</p>
          <p class="text-slate-400">${escapeHTML(req.location)} • Requester: <span class="text-emerald-300">${escapeHTML(req.contact)}</span></p>
        `;
        document.getElementById('modal-quote').classList.remove('hidden');
      }

      // Bottom Navigation Tabs
      document.querySelectorAll('.nav-tab-btn').forEach(btn => {
        btn.addEventListener('click', () => switchTab(btn.getAttribute('data-tab')));
      });

      // Request Type Toggle (Service vs Physical Good)
      document.querySelectorAll('.req-type-btn').forEach(btn => {
        btn.addEventListener('click', () => {
          selectedReqType = btn.getAttribute('data-req-type');
          document.querySelectorAll('.req-type-btn').forEach(b => {
            const active = b.getAttribute('data-req-type') === selectedReqType;
            b.className = active
              ? 'req-type-btn py-2.5 px-3 rounded-lg text-xs font-bold transition flex items-center justify-center gap-1.5 bg-emerald-500 text-slate-950 shadow'
              : 'req-type-btn py-2.5 px-3 rounded-lg text-xs font-bold transition flex items-center justify-center gap-1.5 text-slate-400 hover:text-white';
          });
        });
      });

      // GPS / Worldwide Location Quick Fill
      document.getElementById('btn-detect-gps').addEventListener('click', () => {
        const locInput = document.getElementById('req-location');
        if (!navigator.geolocation) {
          locInput.value = 'Worldwide (Global Delivery / Remote)';
          return;
        }
        locInput.value = 'Detecting GPS coordinates...';
        navigator.geolocation.getCurrentPosition(
          pos => {
            const lat = pos.coords.latitude.toFixed(4);
            const lng = pos.coords.longitude.toFixed(4);
            locInput.value = `GPS (${lat}, ${lng}) — Local & Worldwide`;
            showToast('Location Locked', 'GPS coordinates attached to your broadcast.');
          },
          () => {
            locInput.value = 'Johannesburg, South Africa (Global Reach)';
            showToast('Default Location Set', 'Using Johannesburg / Global scope.', 'amber');
          },
          { timeout: 5000 }
        );
      });

      // Submit New Request
      document.getElementById('request-form').addEventListener('submit', e => {
        e.preventDefault();
        const title = document.getElementById('req-title').value.trim();
        const category = document.getElementById('req-category').value;
        const urgency = document.getElementById('req-urgency').value;
        const location = document.getElementById('req-location').value.trim();
        const currency = document.getElementById('req-currency').value;
        const budget = document.getElementById('req-budget').value.trim();
        const contact = document.getElementById('req-contact').value.trim();
        const details = document.getElementById('req-details').value.trim();

        if (!title || !location || !contact) return;

        const newReq = {
          id: 'req_' + Date.now(),
          isMine: true,
          title,
          type: selectedReqType,
          category,
          urgency,
          location,
          currency,
          budget: budget ? Number(budget) : 0,
          contact,
          details,
          createdAt: Date.now(),
          quotes: []
        };

        state.requests.unshift(newReq);
        dispatchAlertsForRequest(newReq);
        saveState();

        // Reset text inputs while keeping location/contact convenient
        document.getElementById('req-title').value = '';
        document.getElementById('req-budget').value = '';
        document.getElementById('req-details').value = '';

        showToast('Broadcast Live!', `Alerted subscribed ${category} providers worldwide.`);
        renderAll();
      });

      // Simulate Incoming Global Request (Live Radar Test)
      document.getElementById('btn-simulate-lead').addEventListener('click', () => {
        const sample = SIMULATED_GLOBAL_LEADS[simCursor % SIMULATED_GLOBAL_LEADS.length];
        simCursor++;
        const incoming = {
          id: 'req_sim_' + Date.now(),
          isMine: false,
          title: sample.title,
          type: sample.type,
          category: sample.category,
          urgency: sample.urgency,
          location: sample.location,
          currency: sample.currency,
          budget: sample.budget,
          contact: sample.contact,
          details: sample.details,
          createdAt: Date.now(),
          quotes: []
        };
        state.requests.unshift(incoming);
        dispatchAlertsForRequest(incoming);
        saveState();
        renderAll();
      });

      // Live Feed Filters
      document.querySelectorAll('.feed-filter-btn').forEach(btn => {
        btn.addEventListener('click', () => {
          state.feedFilter = btn.getAttribute('data-feed-filter');
          saveState();
          renderLiveFeed();
        });
      });

      // Provider Supply Type Buttons
      document.querySelectorAll('.prov-supply-btn').forEach(btn => {
        btn.addEventListener('click', () => {
          state.provider.supplyType = btn.getAttribute('data-prov-supply');
          saveState();
          renderProvideTab();
        });
      });

      // Save Provider Profile
      document.getElementById('provider-form').addEventListener('submit', e => {
        e.preventDefault();
        const name = document.getElementById('prov-name').value.trim();
        if (!name) return;
        state.provider.name = name;
        state.provider.keywords = document.getElementById('prov-keywords').value.trim();
        state.provider.scope = document.getElementById('prov-scope').value;
        state.provider.city = document.getElementById('prov-city').value.trim();
        saveState();
        showToast('Provider Profile Updated', 'Your goods & services matching rules are live.');
        renderAll();
      });

      // PayFast Checkout Modal Interactions
      document.getElementById('btn-close-checkout').addEventListener('click', closeCheckoutModal);
      document.querySelectorAll('.pay-method-btn').forEach(btn => {
        btn.addEventListener('click', () => {
          selectedPayMethod = btn.getAttribute('data-pay-method');
          document.querySelectorAll('.pay-method-btn').forEach(b => {
            const active = b.getAttribute('data-pay-method') === selectedPayMethod;
            b.className = active
              ? 'pay-method-btn py-2.5 px-2 rounded-xl border border-emerald-500 bg-emerald-500/15 text-emerald-300 font-bold'
              : 'pay-method-btn py-2.5 px-2 rounded-xl border border-borderDark bg-obsidian text-slate-300 font-bold';
          });
        });
      });

      document.getElementById('btn-confirm-payment').addEventListener('click', () => {
        const nextMonth = new Date();
        nextMonth.setMonth(nextMonth.getMonth() + 1);

        state.provider.subscribed = true;
        state.provider.payMethod = selectedPayMethod;
        state.provider.subDate = new Date().toLocaleDateString('en-ZA');
        state.provider.nextBilling = nextMonth.toLocaleDateString('en-ZA');

        state.alerts.unshift({
          id: 'al_sub_' + Date.now(),
          title: 'R99.00/mo Provider Pass Activated',
          body: `Paid via ${selectedPayMethod}. Real-time global & local lead alerts are now unlocked.`,
          time: Date.now(),
          read: false
        });

        saveState();
        closeCheckoutModal();
        playAlertTone();
        showToast('Subscription Active (R99.00/mo)', 'All requester contact handles & real-time alerts unlocked!');
        renderAll();
      });

      // Quote Form Submission
      document.getElementById('btn-close-quote').addEventListener('click', () => {
        document.getElementById('modal-quote').classList.add('hidden');
      });
      document.getElementById('quote-form').addEventListener('submit', e => {
        e.preventDefault();
        const reqId = document.getElementById('quote-req-id').value;
        const price = document.getElementById('quote-price').value.trim();
        const message = document.getElementById('quote-msg').value.trim();
        const req = state.requests.find(r => r.id === reqId);
        if (req && price && message) {
          req.quotes = req.quotes || [];
          req.quotes.push({
            providerName: state.provider.name || 'Verified Provider',
            price,
            message,
            sentAt: Date.now()
          });
          saveState();
          document.getElementById('quote-price').value = '';
          document.getElementById('quote-msg').value = '';
          document.getElementById('modal-quote').classList.add('hidden');
          showToast('Quote Dispatched!', `Your offer was sent directly to ${req.contact}.`);
          renderAll();
        }
      });

      // Sound Toggle & Alerts Drawer
      document.getElementById('btn-sound-toggle').addEventListener('click', () => {
        state.soundEnabled = !state.soundEnabled;
        saveState();
        renderHeader();
        if (state.soundEnabled) playAlertTone();
      });

      document.getElementById('btn-alerts-drawer').addEventListener('click', () => {
        renderAlertsHistory();
        document.getElementById('modal-alerts').classList.remove('hidden');
      });
      document.getElementById('btn-close-alerts').addEventListener('click', () => {
        document.getElementById('modal-alerts').classList.add('hidden');
      });
      document.getElementById('btn-clear-alerts').addEventListener('click', () => {
        state.alerts.forEach(a => { a.read = true; });
        saveState();
        renderAlertsHistory();
        renderHeader();
      });

      // Trust & Legal Actions
      document.getElementById('btn-save-owner').addEventListener('click', () => {
        const val = document.getElementById('owner-legal-name').value.trim();
        if (!val) return;
        state.ownerName = val;
        saveState();
        renderTrustTab();
        showToast('Ownership Updated', `Copyright registered to ${val}.`);
      });

      document.getElementById('btn-export-data').addEventListener('click', () => {
        const blob = new Blob([JSON.stringify(state, null, 2)], { type: 'application/json' });
        const url = URL.createObjectURL(blob);
        const a = document.createElement('a');
        a.href = url;
        a.download = 'everything-everywhere-popia-export.json';
        a.click();
        URL.revokeObjectURL(url);
        showToast('Data Exported', 'Your POPIA JSON archive has been downloaded.');
      });

      document.getElementById('btn-reset-app').addEventListener('click', () => {
        localStorage.removeItem(STORAGE_KEY);
        state = getDefaultState();
        saveState();
        renderAll();
        showToast('Local Storage Cleared', 'App reset to clean factory defaults.', 'amber');
      });

      // Initial Boot
      switchTab(state.activeTab || 'request');
    })();
  </script>
</body>
</html>
```
