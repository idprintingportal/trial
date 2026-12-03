<html lang="hi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>A4 Card Coordinate Print Tool</title>
  <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+Devanagari:wght@400;600;700&family=Noto+Serif:wght@400;700&display=swap" rel="stylesheet">
  <style>
    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      font-family: 'Segoe UI', 'Noto Sans Devanagari', sans-serif;
      background: #e9edf2;
      color: #1f2937;
    }

    /* Top Header Bar */
    .topbar {
      position: sticky;
      top: 0;
      z-index: 100;
      background: #111827;
      color: #ffffff;
      padding: 12px 20px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 10px;
      box-shadow: 0 2px 8px rgba(0, 0, 0, 0.2);
    }

    .topbar h1 {
      margin: 0;
      font-size: 18px;
      font-weight: 600;
    }

    .topbar-actions {
      display: flex;
      align-items: center;
      gap: 10px;
      flex-wrap: wrap;
    }

    .btn {
      border: none;
      padding: 9px 15px;
      border-radius: 6px;
      font-size: 14px;
      font-weight: 600;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      gap: 6px;
      transition: 0.2s;
    }

    .btn-bg {
      background: #2563eb;
      color: #fff;
    }
    .btn-bg:hover {
      background: #1d4ed8;
    }

    .btn-clear {
      background: #4b5563;
      color: #fff;
    }
    .btn-clear:hover {
      background: #374151;
    }

    .btn-print {
      background: #16a34a;
      color: #fff;
    }
    .btn-print:hover {
      background: #15803d;
    }

    /* Main Workspace */
    .workspace {
      display: flex;
      gap: 20px;
      padding: 20px;
      align-items: flex-start;
    }

    /* Left Form Panel */
    .form-panel {
      width: 380px;
      min-width: 320px;
      background: #ffffff;
      padding: 18px;
      border-radius: 10px;
      box-shadow: 0 2px 10px rgba(0, 0, 0, 0.08);
      max-height: calc(100vh - 95px);
      overflow-y: auto;
    }

    .form-panel h2 {
      margin: 0 0 14px 0;
      font-size: 16px;
      border-bottom: 1px solid #e5e7eb;
      padding-bottom: 8px;
    }

    .field-group {
      margin-bottom: 14px;
    }

    .field-group label {
      display: block;
      font-size: 13px;
      font-weight: 600;
      margin-bottom: 5px;
      color: #374151;
    }

    .field-group input[type="text"],
    .field-group textarea,
    .field-group input[type="file"] {
      width: 100%;
      padding: 8px 10px;
      border: 1px solid #cbd5e1;
      border-radius: 6px;
      font-size: 13px;
      font-family: inherit;
    }

    .field-group textarea {
      resize: vertical;
      line-height: 1.4;
    }

    /* Right Preview Panel */
    .preview-wrapper {
      flex: 1;
      display: flex;
      justify-content: center;
      overflow-x: auto;
      padding-bottom: 30px;
    }

    /* Exact A4 Sheet */
    .a4-page {
      position: relative;
      width: 210mm;
      height: 297mm;
      background: #ffffff;
      box-shadow: 0 4px 20px rgba(0, 0, 0, 0.2);
      overflow: hidden;
      flex-shrink: 0;
    }

    /* Background Image Layer (Behind Text & Photo) */
    .bg-layer {
      position: absolute;
      top: 0;
      left: 0;
      width: 210mm;
      height: 297mm;
      object-fit: fill;
      z-index: 1;
      pointer-events: none;
      display: none;
    }

    /* Overlay Layer (Above Background) */
    .overlay-item {
      position: absolute;
      z-index: 2;
      color: #000000;
      margin: 0;
      padding: 0;
      white-space: pre-wrap;
      word-wrap: break-word;
    }

    /* 1. Top-Left Address Block */
    #out-top-address {
      left: 22.0mm;
      top: 84.5mm;
      width: 65mm;
      font-family: 'Noto Serif', 'Noto Sans Devanagari', serif;
      font-size: 8.5pt;
      line-height: 1.45;
    }

    /* 2. Left-Middle Number */
    #out-mid-number {
      left: 30.0mm;
      top: 198.5mm;
      width: 52mm;
      text-align: center;
      font-family: 'Noto Sans Devanagari', Arial, sans-serif;
      font-size: 14pt;
      font-weight: 600;
      letter-spacing: 0.5px;
    }

    /* 3. Bottom-Left Photo */
    #out-photo-box {
      left: 15.5mm;
      top: 236.0mm;
      width: 20.5mm;
      height: 30.0mm;
      overflow: hidden;
      background: transparent;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    #out-photo {
      width: 100%;
      height: 100%;
      object-fit: cover;
      display: none;
    }

    /* 4. Bottom-Left Details */
    #out-bottom-details {
      left: 39.5mm;
      top: 236.0mm;
      width: 52mm;
      font-family: 'Noto Serif', 'Noto Sans Devanagari', serif;
      font-size: 7.5pt;
      line-height: 1.5;
    }

    /* 5. Bottom-Left Number */
    #out-bottom-left-number {
      left: 30.0mm;
      top: 283.5mm;
      width: 48mm;
      text-align: center;
      font-family: 'Noto Sans Devanagari', Arial, sans-serif;
      font-size: 12pt;
      font-weight: 700;
      letter-spacing: 0.4px;
    }

    /* 6. Bottom-Right Vertical Text (90 deg rotated) */
    #out-vertical-date {
      left: 109.5mm;
      top: 239.0mm;
      height: 32mm;
      writing-mode: vertical-rl;
      transform: rotate(180deg);
      font-family: Arial, sans-serif;
      font-size: 6.5pt;
      font-weight: 700;
      white-space: nowrap;
    }

    /* 7. Bottom-Right Address Block */
    #out-right-address {
      left: 113.5mm;
      top: 235.0mm;
      width: 68mm;
      font-family: 'Noto Serif', 'Noto Sans Devanagari', serif;
      font-size: 7.2pt;
      line-height: 1.35;
    }

    /* 8. Bottom-Right Number */
    #out-bottom-right-number {
      left: 133.0mm;
      top: 278.5mm;
      width: 48mm;
      text-align: center;
      font-family: 'Noto Sans Devanagari', Arial, sans-serif;
      font-size: 12pt;
      font-weight: 700;
      letter-spacing: 0.4px;
    }

    /* Print Styles - Exact A4 Full Page */
    @page {
      size: A4 portrait;
      margin: 0;
    }

    @media print {
      body {
        background: #ffffff;
        margin: 0;
        padding: 0;
      }

      .no-print {
        display: none !important;
      }

      .workspace {
        display: block;
        padding: 0;
        margin: 0;
      }

      .preview-wrapper {
        display: block;
        padding: 0;
        margin: 0;
        overflow: visible;
      }

      .a4-page {
        width: 210mm !important;
        height: 297mm !important;
        margin: 0 !important;
        box-shadow: none !important;
        page-break-after: avoid;
      }
    }
  </style>
</head>
<body>

  <!-- Top Bar with Upload Background & Print Buttons -->
  <header class="topbar no-print">
    <h1>A4 Coordinate Print Studio</h1>
    <div class="topbar-actions">
      <input type="file" id="bgUpload" accept="image/*" hidden />
      <button class="btn btn-bg" onclick="document.getElementById('bgUpload').click()">
        🖼️ Upload Background
      </button>
      <button class="btn btn-clear" onclick="clearBackground()">
        ✖ Remove BG
      </button>
      <button class="btn btn-print" onclick="window.print()">
        🖨️ Print A4
      </button>
    </div>
  </header>

  <main class="workspace">
    <!-- Left Input Panel -->
    <section class="form-panel no-print">
      <h2>डिटेल्स टाइप करें</h2>

      <div class="field-group">
        <label for="photoUpload">1. Passport Photo Upload</label>
        <input type="file" id="photoUpload" accept="image/*" />
      </div>

      <div class="field-group">
        <label for="in-number">2. 12-Digit Number (तीनों जगह ऑटोमेटिक अपडेट होगा)</label>
        <input type="text" id="in-number" value="5224 9559 1595" />
      </div>

      <div class="field-group">
        <label for="in-top-address">3. Top-Left Address Block</label>
        <textarea id="in-top-address" rows="11">To
योगेश अधिकार पाटील
Yogesh Adhikar Patil
S/O Adhikar Sahebrao Patil,
Sane Guruji Chauwk,
At/Po Patonda,
VTC: Patonda,
PO: Patonda,
Sub District: Amalner,
District: Jalgaon,
State: Maharashtra,
PIN Code: 425401,
Mobile: 7798803066</textarea>
      </div>

      <div class="field-group">
        <label for="in-bottom-details">4. Bottom-Left Card Details</label>
        <textarea id="in-bottom-details" rows="4">योगेश अधिकार पाटील
Yogesh Adhikar Patil
जन्म तारीख/DOB: 25/04/2008
पुरुष/ MALE</textarea>
      </div>

      <div class="field-group">
        <label for="in-vertical-date">5. Vertical Date Text (90° Rotated)</label>
        <input type="text" id="in-vertical-date" value="Details as on: 06/10/2025" />
      </div>

      <div class="field-group">
        <label for="in-right-address">6. Bottom-Right Address Block (Local + English)</label>
        <textarea id="in-right-address" rows="8">पत्ता:
S/O अधिकार साहेबराव पाटील, साने गुरुजी चौक, मु/पो पातोंडा, जळगाव,
महाराष्ट्र - 425401

Address:
S/O Adhikar Sahebrao Patil, Sane Guruji Chauwk,
At/Po Patonda, PO: Patonda, DIST: Jalgaon,
Maharashtra - 425401</textarea>
      </div>
    </section>

    <!-- Right Live A4 Preview -->
    <section class="preview-wrapper">
      <div class="a4-page" id="a4Page">
        <!-- Background Layer -->
        <img id="bgImage" class="bg-layer" alt="Background Template" />

        <!-- Text & Photo Layers on Exact Coordinates -->
        <div id="out-top-address" class="overlay-item"></div>
        <div id="out-mid-number" class="overlay-item"></div>

        <div id="out-photo-box" class="overlay-item">
          <img id="out-photo" alt="Uploaded Photo" />
        </div>

        <div id="out-bottom-details" class="overlay-item"></div>
        <div id="out-bottom-left-number" class="overlay-item"></div>
        <div id="out-vertical-date" class="overlay-item"></div>
        <div id="out-right-address" class="overlay-item"></div>
        <div id="out-bottom-right-number" class="overlay-item"></div>
      </div>
    </section>
  </main>

  <script>
    // Elements mapping
    const inNumber = document.getElementById('in-number');
    const inTopAddress = document.getElementById('in-top-address');
    const inBottomDetails = document.getElementById('in-bottom-details');
    const inVerticalDate = document.getElementById('in-vertical-date');
    const inRightAddress = document.getElementById('in-right-address');

    const outTopAddress = document.getElementById('out-top-address');
    const outMidNumber = document.getElementById('out-mid-number');
    const outBottomDetails = document.getElementById('out-bottom-details');
    const outBottomLeftNumber = document.getElementById('out-bottom-left-number');
    const outVerticalDate = document.getElementById('out-vertical-date');
    const outRightAddress = document.getElementById('out-right-address');
    const outBottomRightNumber = document.getElementById('out-bottom-right-number');

    // Live Text Sync Function
    function syncAllText() {
      outTopAddress.textContent = inTopAddress.value;
      outBottomDetails.textContent = inBottomDetails.value;
      outVerticalDate.textContent = inVerticalDate.value;
      outRightAddress.textContent = inRightAddress.value;

      const numVal = inNumber.value;
      outMidNumber.textContent = numVal;
      outBottomLeftNumber.textContent = numVal;
      outBottomRightNumber.textContent = numVal;
    }

    // Event Listeners for Live Typing
    [inNumber, inTopAddress, inBottomDetails, inVerticalDate, inRightAddress].forEach(el => {
      el.addEventListener('input', syncAllText);
    });

    // Initial Load
    syncAllText();

    // Background Upload Handler
    document.getElementById('bgUpload').addEventListener('change', function (e) {
      const file = e.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = function (event) {
        const bgImg = document.getElementById('bgImage');
        bgImg.src = event.target.result;
        bgImg.style.display = 'block';
      };
      reader.readAsDataURL(file);
    });

    function clearBackground() {
      const bgImg = document.getElementById('bgImage');
      bgImg.src = '';
      bgImg.style.display = 'none';
      document.getElementById('bgUpload').value = '';
    }

    // Passport Photo Upload Handler
    document.getElementById('photoUpload').addEventListener('change', function (e) {
      const file = e.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = function (event) {
        const photoImg = document.getElementById('out-photo');
        photoImg.src = event.target.result;
        photoImg.style.display = 'block';
      };
      reader.readAsDataURL(file);
    });
  </script>
</body>
</html>
