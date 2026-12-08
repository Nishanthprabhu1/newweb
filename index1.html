<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Storefront Setup Wizard</title>
  <style>
    :root {
      --bg-deep: #1a0704;
      --maroon-dark: #811A0E;
      --rust-deep: #AF2E0F;
      --terracotta: #C33D16;
      --burnt-orange: #DD5117;
      --clay-soft: #CD7457;
      --border: rgba(205, 116, 87, 0.35);
      --text-main: #fff6f3;
      --text-muted: #e3b8aa;
      --transition: all 0.3s cubic-bezier(0.25, 0.8, 0.25, 1);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Inter, sans-serif;
    }

    body {
      min-height: 100vh;
      background: radial-gradient(circle at top right, var(--maroon-dark), var(--bg-deep) 65%);
      color: var(--text-main);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      padding: 24px 16px;
    }

    .wizard-wrapper {
      width: 100%;
      max-width: 820px;
      background: linear-gradient(160deg, rgba(129, 26, 14, 0.42), rgba(26, 7, 4, 0.92));
      border: 1px solid var(--border);
      border-radius: 24px;
      padding: 36px 32px;
      box-shadow: 0 24px 60px rgba(0, 0, 0, 0.65);
      backdrop-filter: blur(14px);
    }

    /* Progress Bar */
    .progress-header {
      margin-bottom: 32px;
    }

    .step-meta {
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-size: 0.85rem;
      color: var(--clay-soft);
      text-transform: uppercase;
      letter-spacing: 1.2px;
      margin-bottom: 10px;
      font-weight: 600;
    }

    .progress-track {
      width: 100%;
      height: 6px;
      background: rgba(205, 116, 87, 0.18);
      border-radius: 99px;
      overflow: hidden;
    }

    .progress-fill {
      height: 100%;
      width: 20%;
      background: linear-gradient(90deg, var(--terracotta), var(--burnt-orange), var(--clay-soft));
      border-radius: 99px;
      transition: width 0.4s ease;
    }

    /* Step Containers */
    .step {
      display: none;
      animation: fadeSlide 0.35s ease forwards;
    }

    .step.active {
      display: block;
    }

    @keyframes fadeSlide {
      from { opacity: 0; transform: translateY(12px); }
      to { opacity: 1; transform: translateY(0); }
    }

    h1 {
      font-size: 1.75rem;
      font-weight: 700;
      margin-bottom: 8px;
      letter-spacing: -0.4px;
    }

    p.subtitle {
      color: var(--text-muted);
      font-size: 0.95rem;
      margin-bottom: 28px;
      line-height: 1.5;
    }

    /* Inputs & Forms */
    .form-group {
      margin-bottom: 20px;
    }

    label {
      display: block;
      font-size: 0.85rem;
      font-weight: 600;
      color: var(--clay-soft);
      margin-bottom: 8px;
      letter-spacing: 0.4px;
    }

    input[type="text"],
    input[type="tel"],
    input[type="email"],
    input[type="password"] {
      width: 100%;
      padding: 14px 16px;
      border-radius: 12px;
      border: 1px solid var(--border);
      background: rgba(20, 5, 3, 0.65);
      color: var(--text-main);
      font-size: 1rem;
      outline: none;
      transition: var(--transition);
    }

    input:focus {
      border-color: var(--burnt-orange);
      box-shadow: 0 0 0 3px rgba(221, 81, 23, 0.25);
    }

    .phone-row {
      display: flex;
      gap: 10px;
    }

    .country-code {
      padding: 14px 14px;
      border-radius: 12px;
      border: 1px solid var(--border);
      background: rgba(20, 5, 3, 0.65);
      color: var(--text-main);
      font-weight: 600;
      font-size: 0.95rem;
      display: flex;
      align-items: center;
    }

    /* Buttons */
    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      padding: 14px 26px;
      border-radius: 12px;
      border: none;
      font-size: 0.98rem;
      font-weight: 600;
      cursor: pointer;
      transition: var(--transition);
    }

    .btn:disabled {
      opacity: 0.6;
      cursor: not-allowed;
      transform: none !important;
    }

    .btn-primary {
      background: linear-gradient(135deg, var(--terracotta), var(--burnt-orange));
      color: #fff;
      box-shadow: 0 8px 20px rgba(195, 61, 22, 0.35);
    }

    .btn-primary:hover:not(:disabled) {
      transform: translateY(-1px);
      box-shadow: 0 12px 26px rgba(221, 81, 23, 0.5);
    }

    .btn-secondary {
      background: rgba(205, 116, 87, 0.14);
      color: var(--text-main);
      border: 1px solid var(--border);
    }

    .btn-secondary:hover {
      background: rgba(205, 116, 87, 0.25);
      border-color: var(--clay-soft);
    }

    .actions-bar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-top: 28px;
      gap: 12px;
    }

    .hint-key {
      font-size: 0.8rem;
      color: var(--clay-soft);
    }

    kbd {
      background: rgba(205, 116, 87, 0.2);
      border: 1px solid var(--border);
      border-radius: 5px;
      padding: 2px 6px;
      font-size: 0.75rem;
      font-family: monospace;
    }

    /* Step 2: Category Grid */
    .category-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(210px, 1fr));
      gap: 12px;
    }

    .category-card {
      background: rgba(25, 7, 4, 0.6);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 14px 16px;
      display: flex;
      align-items: center;
      gap: 12px;
      cursor: pointer;
      transition: var(--transition);
      user-select: none;
    }

    .category-card:hover {
      border-color: var(--clay-soft);
      background: rgba(175, 46, 15, 0.25);
    }

    .category-card.selected {
      background: linear-gradient(135deg, var(--rust-deep), var(--burnt-orange));
      border-color: #fff;
      box-shadow: 0 8px 20px rgba(221, 81, 23, 0.4);
    }

    .cat-icon {
      width: 34px;
      height: 34px;
      border-radius: 9px;
      background: rgba(205, 116, 87, 0.2);
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 1.05rem;
      flex-shrink: 0;
    }

    .category-card.selected .cat-icon {
      background: rgba(255, 255, 255, 0.2);
    }

    .cat-name {
      font-size: 0.85rem;
      font-weight: 700;
      letter-spacing: 0.4px;
    }

    /* Step 3: Gmail Box */
    .gmail-launcher {
      background: rgba(175, 46, 15, 0.22);
      border: 1px dashed var(--clay-soft);
      border-radius: 14px;
      padding: 18px;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 14px;
      margin-bottom: 24px;
    }

    .gmail-launcher-text strong {
      display: block;
      font-size: 0.98rem;
      margin-bottom: 4px;
    }

    .gmail-launcher-text span {
      font-size: 0.83rem;
      color: var(--text-muted);
    }

    .password-wrap {
      position: relative;
    }

    .toggle-pass {
      position: absolute;
      right: 14px;
      top: 50%;
      transform: translateY(-50%);
      background: none;
      border: none;
      color: var(--clay-soft);
      cursor: pointer;
      font-size: 0.82rem;
      font-weight: 600;
    }

    /* Step 4: Product Repeater */
    .product-input-row {
      display: flex;
      gap: 10px;
    }

    .btn-plus {
      width: 52px;
      height: 50px;
      border-radius: 12px;
      border: none;
      background: linear-gradient(135deg, var(--terracotta), var(--burnt-orange));
      color: #fff;
      font-size: 1.6rem;
      font-weight: 600;
      cursor: pointer;
      flex-shrink: 0;
      transition: var(--transition);
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .btn-plus:hover {
      transform: scale(1.04);
    }

    .product-list {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      margin-top: 18px;
      min-height: 44px;
    }

    .product-chip {
      display: inline-flex;
      align-items: center;
      gap: 10px;
      background: rgba(175, 46, 15, 0.35);
      border: 1px solid var(--clay-soft);
      padding: 8px 14px;
      border-radius: 99px;
      font-size: 0.9rem;
      font-weight: 500;
      animation: fadeSlide 0.2s ease;
    }

    .product-chip button {
      background: none;
      border: none;
      color: var(--clay-soft);
      cursor: pointer;
      font-size: 1.1rem;
      line-height: 1;
    }

    .product-chip button:hover {
      color: #fff;
    }

    /* Step 5: Website Template Carousel */
    .carousel-container {
      position: relative;
      display: flex;
      align-items: center;
      gap: 14px;
    }

    .nav-arrow {
      width: 46px;
      height: 46px;
      border-radius: 50%;
      border: 1px solid var(--clay-soft);
      background: var(--rust-deep);
      color: #fff;
      font-size: 1.25rem;
      cursor: pointer;
      display: flex;
      align-items: center;
      justify-content: center;
      flex-shrink: 0;
      transition: var(--transition);
      box-shadow: 0 6px 16px rgba(0, 0, 0, 0.4);
    }

    .nav-arrow:hover {
      background: var(--burnt-orange);
      transform: scale(1.08);
    }

    .template-viewport {
      flex: 1;
      border-radius: 18px;
      border: 1px solid var(--border);
      background: #140503;
      overflow: hidden;
    }

    .mock-browser-bar {
      background: #2b0b07;
      padding: 10px 14px;
      display: flex;
      align-items: center;
      gap: 8px;
      border-bottom: 1px solid var(--border);
    }

    .dot {
      width: 10px;
      height: 10px;
      border-radius: 50%;
      background: var(--clay-soft);
      opacity: 0.6;
    }

    .mock-url {
      margin-left: 8px;
      font-size: 0.78rem;
      color: var(--text-muted);
      background: rgba(0, 0, 0, 0.35);
      padding: 4px 12px;
      border-radius: 6px;
      flex: 1;
    }

    .template-preview-body {
      padding: 28px 24px;
      min-height: 270px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      transition: background 0.35s ease;
    }

    .tpl-badge {
      display: inline-block;
      padding: 4px 12px;
      border-radius: 99px;
      font-size: 0.75rem;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 1px;
      background: rgba(255, 255, 255, 0.16);
      width: fit-content;
      margin-bottom: 12px;
    }

    .tpl-title {
      font-size: 1.5rem;
      font-weight: 800;
      margin-bottom: 6px;
    }

    .tpl-desc {
      font-size: 0.9rem;
      opacity: 0.88;
      max-width: 480px;
      margin-bottom: 18px;
    }

    .tpl-products-preview {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
    }

    .tpl-product-pill {
      background: rgba(0, 0, 0, 0.35);
      border: 1px solid rgba(255, 255, 255, 0.22);
      padding: 6px 12px;
      border-radius: 8px;
      font-size: 0.8rem;
    }

    .carousel-dots {
      display: flex;
      justify-content: center;
      gap: 8px;
      margin-top: 14px;
    }

    .c-dot {
      width: 8px;
      height: 8px;
      border-radius: 50%;
      background: rgba(205, 116, 87, 0.3);
      transition: var(--transition);
    }

    .c-dot.active {
      width: 22px;
      border-radius: 99px;
      background: var(--burnt-orange);
    }

    .error-msg {
      color: #ff9c85;
      font-size: 0.85rem;
      margin-top: 10px;
      min-height: 20px;
      font-weight: 500;
    }

    .summary-box {
      background: rgba(20, 5, 3, 0.65);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 20px;
      display: grid;
      gap: 12px;
      font-size: 0.92rem;
    }

    .summary-row {
      display: flex;
      justify-content: space-between;
      border-bottom: 1px solid rgba(205, 116, 87, 0.15);
      padding-bottom: 8px;
      gap: 16px;
    }

    .summary-row span:first-child {
      color: var(--clay-soft);
      font-weight: 600;
      flex-shrink: 0;
    }

    .sync-badge {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      font-size: 0.78rem;
      color: #a8f0c6;
      background: rgba(34, 139, 87, 0.22);
      border: 1px solid rgba(168, 240, 198, 0.3);
      padding: 4px 10px;
      border-radius: 99px;
      margin-bottom: 16px;
    }

    @media (max-width: 600px) {
      .wizard-wrapper { padding: 24px 18px; }
      .carousel-container { gap: 8px; }
      .nav-arrow { width: 38px; height: 38px; }
    }
  </style>
</head>
<body>

  <div class="wizard-wrapper">
    <div class="progress-header" id="progressHeader">
      <div class="step-meta">
        <span id="stepLabel">Step 1 of 5 — Contact Info</span>
        <span id="stepPercent">20%</span>
      </div>
      <div class="progress-track">
        <div class="progress-fill" id="progressFill"></div>
      </div>
    </div>

    <!-- STEP 1: Name & WhatsApp Number -->
    <section class="step active" id="step-1">
      <h1>Welcome! Let’s Get Started</h1>
      <p class="subtitle">Enter your name and WhatsApp number to begin setting up your storefront.</p>

      <div class="form-group">
        <label for="customerName">Customer Name</label>
        <input type="text" id="customerName" placeholder="e.g., Arjun Kumar" autocomplete="name" autofocus />
      </div>

      <div class="form-group">
        <label for="whatsappNumber">WhatsApp Number</label>
        <div class="phone-row">
          <div class="country-code">+91</div>
          <input type="tel" id="whatsappNumber" placeholder="98765 43210" maxlength="15" />
        </div>
      </div>

      <div class="error-msg" id="err-1"></div>

      <div class="actions-bar">
        <span class="hint-key">Press <kbd>Enter</kbd> to continue</span>
        <button class="btn btn-primary" onclick="validateStep1()">Continue →</button>
      </div>
    </section>

    <!-- STEP 2: Pick Your Category -->
    <section class="step" id="step-2">
      <h1>Pick Your Category</h1>
      <p class="subtitle">Select the business category that best describes your products.</p>

      <div class="category-grid" id="categoryGrid"></div>

      <div class="error-msg" id="err-2"></div>

      <div class="actions-bar">
        <button class="btn btn-secondary" onclick="goToStep(1)">← Back</button>
        <span class="hint-key">Press <kbd>Enter</kbd> after picking</span>
        <button class="btn btn-primary" onclick="validateStep2()">Continue →</button>
      </div>
    </section>

    <!-- STEP 3: Create New Gmail ID -->
    <section class="step" id="step-3">
      <h1>Create & Link a New Gmail ID</h1>
      <p class="subtitle">Open the Gmail sign-up window, create your store email, then enter the credentials below.</p>

      <div class="gmail-launcher">
        <div class="gmail-launcher-text">
          <strong>Need a fresh Gmail account?</strong>
          <span>Opens Google Account Sign-Up right alongside this page.</span>
        </div>
        <button class="btn btn-primary" type="button" onclick="openGmailSignup()">
          Create a New Gmail ID ↗
        </button>
      </div>

      <div class="form-group">
        <label for="gmailId">New Gmail ID</label>
        <input type="email" id="gmailId" placeholder="yourstorename@gmail.com" />
      </div>

      <div class="form-group">
        <label for="gmailPass">Password</label>
        <div class="password-wrap">
          <input type="password" id="gmailPass" placeholder="Enter your Gmail password" />
          <button type="button" class="toggle-pass" onclick="togglePassword()">Show</button>
        </div>
      </div>

      <div class="error-msg" id="err-3"></div>

      <div class="actions-bar">
        <button class="btn btn-secondary" onclick="goToStep(2)">← Back</button>
        <span class="hint-key">Press <kbd>Enter</kbd> to continue</span>
        <button class="btn btn-primary" onclick="validateStep3()">Continue →</button>
      </div>
    </section>

    <!-- STEP 4: Add Products -->
    <section class="step" id="step-4">
      <h1>Add Your Products</h1>
      <p class="subtitle">Type a product name and click <strong>+</strong> (or press <kbd>Enter</kbd>) to keep adding items.</p>

      <div class="form-group">
        <label for="productInput">Product Name</label>
        <div class="product-input-row">
          <input type="text" id="productInput" placeholder="e.g., Belgian Dark Truffle Box" />
          <button type="button" class="btn-plus" title="Add Product" onclick="addProduct()">+</button>
        </div>
      </div>

      <div class="product-list" id="productList"></div>

      <div class="error-msg" id="err-4"></div>

      <div class="actions-bar">
        <button class="btn btn-secondary" onclick="goToStep(3)">← Back</button>
        <span class="hint-key">Press <kbd>Enter</kbd> on empty field when done</span>
        <button class="btn btn-primary" onclick="validateStep4()">Next: Templates →</button>
      </div>
    </section>

    <!-- STEP 5: Website Templates Carousel -->
    <section class="step" id="step-5">
      <h1>Choose Your Website Template</h1>
      <p class="subtitle">Use the arrows (or <kbd>←</kbd> / <kbd>→</kbd> keys) to browse templates tailored to your category.</p>

      <div class="carousel-container">
        <button type="button" class="nav-arrow" onclick="changeTemplate(-1)" aria-label="Previous Template">←</button>

        <div class="template-viewport">
          <div class="mock-browser-bar">
            <span class="dot"></span>
            <span class="dot"></span>
            <span class="dot"></span>
            <div class="mock-url" id="tplUrl">https://yourstore.shop/template-1</div>
          </div>
          <div class="template-preview-body" id="tplPreviewBody">
            <div>
              <span class="tpl-badge" id="tplBadge">Template 1 of 4</span>
              <div class="tpl-title" id="tplTitle">Terracotta Atelier</div>
              <div class="tpl-desc" id="tplDesc">Warm editorial storefront with WhatsApp quick-order buttons.</div>
            </div>
            <div class="tpl-products-preview" id="tplProductsPreview"></div>
          </div>
        </div>

        <button type="button" class="nav-arrow" onclick="changeTemplate(1)" aria-label="Next Template">→</button>
      </div>

      <div class="carousel-dots" id="carouselDots"></div>

      <div class="actions-bar">
        <button class="btn btn-secondary" onclick="goToStep(4)">← Back</button>
        <button class="btn btn-primary" id="finishBtn" onclick="finishSetup()">Select Template & Finish ✓</button>
      </div>
    </section>

    <!-- FINAL CONFIRMATION SCREEN -->
    <section class="step" id="step-6">
      <div class="sync-badge" id="syncStatusBadge">● Saved to Google Sheets</div>
      <h1>Setup Complete!</h1>
      <p class="subtitle">Your details have been recorded. Our team will set up your storefront shortly.</p>

      <div class="summary-box" id="summaryBox"></div>

      <div class="actions-bar">
        <button class="btn btn-secondary" onclick="location.reload()">Start Over</button>
      </div>
    </section>
  </div>

  <script>
    const SCRIPT_URL = "https://script.google.com/macros/s/AKfycbz6EpS1DeV-OO1QTjLpY0UJZ-dEkaE0zpioxPCuYRRj31HKn3t_6IqyyhNfnCkmkRvb/exec";

    const state = {
      leadId: "LEAD-" + Date.now(),
      currentStep: 1,
      customerName: "",
      whatsappNumber: "",
      category: "",
      gmailId: "",
      gmailPassword: "",
      products: [],
      templateIndex: 0
    };

    const CATEGORIES = [
      { name: "HOME APPLIANCES", icon: "🔌" },
      { name: "BEAUTY SALOON", icon: "💇‍♀️" },
      { name: "CHOCOLATES", icon: "🍫" },
      { name: "CUSTOMISED GIFTS", icon: "🎁" },
      { name: "EYEWEAR", icon: "🕶️" },
      { name: "FOOTWEAR", icon: "👟" },
      { name: "FURNITURE", icon: "🛋️" },
      { name: "KIDS COLLECTIONS", icon: "🧸" },
      { name: "LEATHER GOODS", icon: "👜" },
      { name: "MENS COLLECTIONS", icon: "👔" },
      { name: "SAREE", icon: "🥻" }
    ];

    const TEMPLATES = [
      {
        name: "Terracotta Atelier",
        tagline: "Warm luxury showcase with instant WhatsApp checkout & sticky catalog bar.",
        gradient: "linear-gradient(135deg, #811A0E 0%, #C33D16 100%)"
      },
      {
        name: "Ember Minimal Grid",
        tagline: "Clean, high-contrast product cards built for fast mobile browsing.",
        gradient: "linear-gradient(135deg, #2b0b07 0%, #AF2E0F 100%)"
      },
      {
        name: "Rust & Clay Editorial",
        tagline: "Story-driven lookbook layout with full-bleed hero banners and featured drops.",
        gradient: "linear-gradient(135deg, #AF2E0F 0%, #DD5117 100%)"
      },
      {
        name: "Warm Clay Express",
        tagline: "One-page quick-order menu optimized for repeat WhatsApp buyers.",
        gradient: "linear-gradient(135deg, #811A0E 0%, #CD7457 100%)"
      }
    ];

    const STEP_TITLES = {
      1: "Step 1 of 5 — Contact Info",
      2: "Step 2 of 5 — Business Category",
      3: "Step 3 of 5 — Gmail Setup",
      4: "Step 4 of 5 — Product Catalog",
      5: "Step 5 of 5 — Website Template"
    };

    async function syncToGoogleSheets(isComplete = false) {
      const payload = {
        ...state,
        selectedTemplate: TEMPLATES[state.templateIndex].name,
        isComplete: isComplete
      };

      try {
        await fetch(SCRIPT_URL, {
          method: "POST",
          mode: "no-cors",
          headers: { "Content-Type": "text/plain;charset=utf-8" },
          body: JSON.stringify(payload)
        });
        return true;
      } catch (error) {
        console.error("Failed to sync to Google Sheets:", error);
        return false;
      }
    }

    const categoryGrid = document.getElementById("categoryGrid");
    CATEGORIES.forEach((cat) => {
      const card = document.createElement("div");
      card.className = "category-card";
      card.dataset.category = cat.name;
      card.innerHTML = `
        <div class="cat-icon">${cat.icon}</div>
        <div class="cat-name">${cat.name}</div>
      `;
      card.addEventListener("click", () => selectCategory(cat.name));
      categoryGrid.appendChild(card);
    });

    function selectCategory(name) {
      state.category = name;
      document.querySelectorAll(".category-card").forEach((el) => {
        el.classList.toggle("selected", el.dataset.category === name);
      });
      document.getElementById("err-2").textContent = "";
    }

    function goToStep(stepNum) {
      document.querySelectorAll(".step").forEach((s) => s.classList.remove("active"));
      document.getElementById(`step-${stepNum}`).classList.add("active");
      state.currentStep = stepNum;

      const header = document.getElementById("progressHeader");
      if (stepNum <= 5) {
        header.style.display = "block";
        document.getElementById("stepLabel").textContent = STEP_TITLES[stepNum];
        const pct = stepNum * 20;
        document.getElementById("stepPercent").textContent = `${pct}%`;
        document.getElementById("progressFill").style.width = `${pct}%`;
      } else {
        header.style.display = "none";
      }

      if (stepNum === 1) document.getElementById("customerName").focus();
      if (stepNum === 3) document.getElementById("gmailId").focus();
      if (stepNum === 4) document.getElementById("productInput").focus();
      if (stepNum === 5) renderTemplate();
    }

    function validateStep1() {
      const name = document.getElementById("customerName").value.trim();
      const phone = document.getElementById("whatsappNumber").value.replace(/\s+/g, "");
      const err = document.getElementById("err-1");

      if (!name) {
        err.textContent = "Please enter your name.";
        document.getElementById("customerName").focus();
        return;
      }
      if (!/^\d{8,15}$/.test(phone)) {
        err.textContent = "Please enter a valid WhatsApp number (8–15 digits).";
        document.getElementById("whatsappNumber").focus();
        return;
      }

      err.textContent = "";
      state.customerName = name;
      state.whatsappNumber = "+91" + phone;
      goToStep(2);
      syncToGoogleSheets(false);
    }

    function validateStep2() {
      const err = document.getElementById("err-2");
      if (!state.category) {
        err.textContent = "Please select one category to continue.";
        return;
      }
      err.textContent = "";
      goToStep(3);
      syncToGoogleSheets(false);
    }

    function openGmailSignup() {
      const width = 520;
      const height = 680;
      const left = window.screenX + (window.outerWidth - width) / 2;
      const top = window.screenY + (window.outerHeight - height) / 2;
      window.open(
        "https://accounts.google.com/signup",
        "GmailSignupWindow",
        `width=${width},height=${height},left=${left},top=${top},resizable=yes,scrollbars=yes`
      );
    }

    function togglePassword() {
      const passInput = document.getElementById("gmailPass");
      const btn = document.querySelector(".toggle-pass");
      if (passInput.type === "password") {
        passInput.type = "text";
        btn.textContent = "Hide";
      } else {
        passInput.type = "password";
        btn.textContent = "Show";
      }
    }

    function validateStep3() {
      const gmail = document.getElementById("gmailId").value.trim();
      const pass = document.getElementById("gmailPass").value.trim();
      const err = document.getElementById("err-3");

      if (!gmail || !gmail.includes("@")) {
        err.textContent = "Please enter your newly created Gmail ID.";
        document.getElementById("gmailId").focus();
        return;
      }
      if (pass.length < 6) {
        err.textContent = "Please enter the password (at least 6 characters).";
        document.getElementById("gmailPass").focus();
        return;
      }

      err.textContent = "";
      state.gmailId = gmail;
      state.gmailPassword = pass;
      goToStep(4);
      syncToGoogleSheets(false);
    }

    function addProduct() {
      const input = document.getElementById("productInput");
      const val = input.value.trim();
      const err = document.getElementById("err-4");

      if (!val) {
        err.textContent = "Type a product name before clicking +.";
        input.focus();
        return;
      }

      err.textContent = "";
      state.products.push(val);
      input.value = "";
      input.focus();
      renderProducts();
    }

    function removeProduct(index) {
      state.products.splice(index, 1);
      renderProducts();
    }

    function renderProducts() {
      const list = document.getElementById("productList");
      list.innerHTML = "";
      state.products.forEach((prod, idx) => {
        const chip = document.createElement("div");
        chip.className = "product-chip";
        chip.innerHTML = `
          <span>${prod}</span>
          <button type="button" onclick="removeProduct(${idx})" title="Remove">×</button>
        `;
        list.appendChild(chip);
      });
    }

    function validateStep4() {
      const pendingVal = document.getElementById("productInput").value.trim();
      if (pendingVal) {
        addProduct();
        return;
      }

      const err = document.getElementById("err-4");
      if (state.products.length === 0) {
        err.textContent = "Please add at least one product before proceeding.";
        document.getElementById("productInput").focus();
        return;
      }

      err.textContent = "";
      goToStep(5);
      syncToGoogleSheets(false);
    }

    function changeTemplate(dir) {
      state.templateIndex = (state.templateIndex + dir + TEMPLATES.length) % TEMPLATES.length;
      renderTemplate();
    }

    function renderTemplate() {
      const tpl = TEMPLATES[state.templateIndex];
      const slug = (state.category || "store").toLowerCase().replace(/\s+/g, "-");

      document.getElementById("tplUrl").textContent = `https://${slug}.yourstore.in/theme-${state.templateIndex + 1}`;
      document.getElementById("tplBadge").textContent = `Template ${state.templateIndex + 1} of ${TEMPLATES.length} • ${state.category}`;
      document.getElementById("tplTitle").textContent = tpl.name;
      document.getElementById("tplDesc").textContent = tpl.tagline;
      document.getElementById("tplPreviewBody").style.background = tpl.gradient;

      const previewBox = document.getElementById("tplProductsPreview");
      previewBox.innerHTML = state.products
        .slice(0, 6)
        .map((p) => `<span class="tpl-product-pill">${p}</span>`)
        .join("");

      const dots = document.getElementById("carouselDots");
      dots.innerHTML = TEMPLATES.map(
        (_, i) => `<span class="c-dot ${i === state.templateIndex ? "active" : ""}"></span>`
      ).join("");
    }

    async function finishSetup() {
      const finishBtn = document.getElementById("finishBtn");
      finishBtn.disabled = true;
      finishBtn.textContent = "Saving to Sheet...";

      const synced = await syncToGoogleSheets(true);

      const selectedTpl = TEMPLATES[state.templateIndex].name;
      const summary = document.getElementById("summaryBox");
      summary.innerHTML = `
        <div class="summary-row"><span>Lead ID</span><strong>${state.leadId}</strong></div>
        <div class="summary-row"><span>Customer Name</span><strong>${state.customerName}</strong></div>
        <div class="summary-row"><span>WhatsApp</span><strong>${state.whatsappNumber}</strong></div>
        <div class="summary-row"><span>Category</span><strong>${state.category}</strong></div>
        <div class="summary-row"><span>Gmail ID</span><strong>${state.gmailId}</strong></div>
        <div class="summary-row"><span>Products (${state.products.length})</span><strong>${state.products.join(", ")}</strong></div>
        <div class="summary-row"><span>Selected Template</span><strong>${selectedTpl}</strong></div>
      `;

      const badge = document.getElementById("syncStatusBadge");
      if (!synced) {
        badge.textContent = "● Sync Retry Needed — Check Network";
        badge.style.color = "#ffcf99";
      }

      finishBtn.disabled = false;
      finishBtn.textContent = "Select Template & Finish ✓";
      goToStep(6);
    }

    document.addEventListener("keydown", (e) => {
      if (e.key === "Enter") {
        e.preventDefault();
        if (state.currentStep === 1) {
          if (document.activeElement.id === "customerName") {
            document.getElementById("whatsappNumber").focus();
          } else {
            validateStep1();
          }
        } else if (state.currentStep === 2) {
          validateStep2();
        } else if (state.currentStep === 3) {
          if (document.activeElement.id === "gmailId") {
            document.getElementById("gmailPass").focus();
          } else {
            validateStep3();
          }
        } else if (state.currentStep === 4) {
          const val = document.getElementById("productInput").value.trim();
          if (val) {
            addProduct();
          } else {
            validateStep4();
          }
        } else if (state.currentStep === 5) {
          finishSetup();
        }
      }

      if (state.currentStep === 5) {
        if (e.key === "ArrowRight") changeTemplate(1);
        if (e.key === "ArrowLeft") changeTemplate(-1);
      }
    });
  </script>
</body>
</html>
