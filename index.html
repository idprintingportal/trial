<!DOCTYPE html>
<html lang="hi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>A4 Coordinate & QR Print Studio</title>
  <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+Devanagari:wght@400;600;700&family=Noto+Serif:wght@400;700&display=swap" rel="stylesheet">
  <!-- Reliable QR Code Library -->
  <script src="https://cdn.jsdelivr.net/npm/qrcode@1.5.1/build/qrcode.min.js"></script>
  <style>
    * {
      box-sizing: border-box;
    }

    html, body {
      margin: 0;
      padding: 0;
      width: 100vw;
      height: 100vh;
      overflow: hidden; /* Full Desktop Fit - No Outer Scrollbars */
      font-family: 'Segoe UI', 'Noto Sans Devanagari', sans-serif;
      background: #e5e7eb;
      color: #1f2937;
      display: flex;
      flex-direction: column;
    }

    /* Top Header Bar */
    .topbar {
      flex-shrink: 0;
      z-index: 100;
      background: #111827;
      color: #ffffff;
      padding: 10px 20px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
      box-shadow: 0 2px 8px rgba(0, 0, 0, 0.2);
    }

    .topbar h1 {
      margin: 0;
      font-size: 17px;
      font-weight: 600;
    }

    .topbar-actions {
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .btn {
      border: none;
      padding: 8px 14px;
      border-radius: 6px;
      font-size: 13px;
      font-weight: 600;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      gap: 6px;
      transition: 0.2s;
    }

    .btn-bg { background: #2563eb; color: #fff; }
    .btn-bg:hover { background: #1d4ed8; }

    .btn-clear { background: #4b5563; color: #fff; }
    .btn-clear:hover { background: #374151; }

    .btn-print { background: #16a34a; color: #fff; }
    .btn-print:hover { background: #15803d; }

    .btn-add-qr {
      background: #7c3aed;
      color: #fff;
      width: 100%;
      justify-content: center;
      margin-bottom: 10px;
    }
    .btn-add-qr:hover { background: #6d28d9; }

    /* Full Desktop Landscape Workspace */
    .workspace {
      flex: 1;
      display: flex;
      gap: 16px;
      padding: 14px;
      width: 100%;
      height: calc(100vh - 54px);
      overflow: hidden;
    }

    /* Left Form Panel */
    .form-panel {
      width: 420px;
      min-width: 360px;
      height: 100%;
      background: #ffffff;
      padding: 16px;
      border-radius: 10px;
      box-shadow: 0 2px 10px rgba(0, 0, 0, 0.08);
      overflow-y: auto;
      flex-shrink: 0;
      scrollbar-width: thin;
    }

    .form-panel h2 {
      margin: 0 0 10px 0;
      font-size: 14.5px;
      border-bottom: 1px solid #e5e7eb;
      padding-bottom: 6px;
      color: #111827;
    }

    .field-group {
      margin-bottom: 10px;
    }

    .field-group label {
      display: block;
      font-size: 12px;
      font-weight: 600;
      margin-bottom: 4px;
      color: #374151;
    }

    .field-group input[type="text"],
    .field-group input[type="number"],
    .field-group textarea,
    .field-group input[type="file"] {
      width: 100%;
      padding: 6px 8px;
      border: 1px solid #cbd5e1;
      border-radius: 6px;
      font-size: 12.5px;
      font-family: inherit;
    }

    .field-group textarea {
      resize: vertical;
      line-height: 1.35;
    }

    /* QR Control Cards */
    .qr-section {
      margin-top: 14px;
      padding-top: 10px;
      border-top: 2px solid #e5e7eb;
    }

    .qr-card {
      background: #f8fafc;
      border: 1px solid #cbd5e1;
      border-radius: 8px;
      padding: 10px;
      margin-bottom: 10px;
    }

    .qr-card-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 6px;
    }

    .qr-card-title {
      font-size: 13px;
      font-weight: 700;
      color: #1e293b;
    }

    .qr-card-actions {
      display: flex;
      gap: 6px;
    }

    .btn-sm {
      border: none;
      padding: 4px 8px;
      border-radius: 5px;
      font-size: 11.5px;
      font-weight: 600;
      cursor: pointer;
    }

    .btn-lock { background: #f59e0b; color: #fff; }
    .btn-lock.locked { background: #dc2626; }
    .btn-del { background: #ef4444; color: #fff; }

    .qr-row {
      display: flex;
      gap: 8px;
      align-items: center;
      margin-bottom: 6px;
      font-size: 12px;
    }

    .qr-row label {
      margin: 0;
      font-weight: 600;
      white-space: nowrap;
    }

    .qr-row input[type="range"] {
      flex: 1;
    }

    .qr-row input[type="number"] {
      width: 65px;
      padding: 4px 6px;
      font-size: 12px;
    }

    .checkbox-row {
      display: flex;
      align-items: center;
      gap: 6px;
      font-size: 12px;
      margin-bottom: 6px;
      cursor: pointer;
    }

    /* Right Preview Panel (Auto-Fit, Zero Scrollbars) */
    .preview-wrapper {
      flex: 1;
      height: 100%;
      overflow: hidden; /* No sliding bars */
      background: #cbd5e1;
      border-radius: 10px;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 12px;
    }

    .a4-scale-box {
      position: relative;
      flex-shrink: 0;
    }

    .a4-page {
      position: absolute;
      top: 0;
      left: 0;
      width: 210mm;
      height: 297mm;
      background: #ffffff;
      box-shadow: 0 6px 24px rgba(0, 0, 0, 0.25);
      overflow: hidden;
      transform-origin: top left;
      user-select: none;
    }

    /* Background Image Layer */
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

    /* Overlay Layer */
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

    /* 6. Bottom-Right Vertical Text */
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

    /* Draggable QR Code Box on A4 */
    .qr-overlay {
      position: absolute;
      z-index: 5;
      background: #ffffff;
      padding: 0.5mm;
      cursor: move;
      border: 1px dashed #3b82f6;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .qr-overlay.locked {
      cursor: default;
      border: 1px solid transparent;
    }

    .qr-overlay canvas {
      width: 100% !important;
      height: 100% !important;
      display: block;
      pointer-events: none;
    }

    /* Print Styles - Exact 100% A4 Full White Page */
    @page {
      size: A4 portrait;
      margin: 0;
    }

    @media print {
      html, body {
        width: 210mm;
        height: 297mm;
        overflow: visible;
        background: #ffffff;
        display: block;
      }

      .no-print {
        display: none !important;
      }

      .workspace,
      .preview-wrapper {
        display: block;
        padding: 0;
        margin: 0;
        width: 210mm;
        height: 297mm;
        overflow: visible;
        background: #ffffff;
        border-radius: 0;
      }

      .a4-scale-box {
        width: 210mm !important;
        height: 297mm !important;
      }

      .a4-page {
        position: relative !important;
        transform: none !important;
        width: 210mm !important;
        height: 297mm !important;
        margin: 0 !important;
        box-shadow: none !important;
        page-break-after: avoid;
      }

      .qr-overlay {
        border: none !important;
        padding: 0 !important;
      }
    }
  </style>
</head>
<body>

  <!-- Top Bar -->
  <header class="topbar no-print">
    <h1>A4 Coordinate & QR Print Studio</h1>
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
        <label for="in-number">2. 12-Digit Number (तीनों जगह अपडेट होगा)</label>
        <input type="text" id="in-number" value="5224 9559 1595" />
      </div>

      <div class="field-group">
        <label for="in-top-address">3. Top-Left Address Block</label>
        <textarea id="in-top-address" rows="6">To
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
        <label for="in-right-address">6. Bottom-Right Address Block</label>
        <textarea id="in-right-address" rows="5">पत्ता:
S/O अधिकार साहेबराव पाटील, साने गुरुजी चौक, मु/पो पातोंडा, जळगाव,
महाराष्ट्र - 425401

Address:
S/O Adhikar Sahebrao Patil, Sane Guruji Chauwk,
At/Po Patonda, PO: Patonda, DIST: Jalgaon,
Maharashtra - 425401</textarea>
      </div>

      <!-- QR Code Manager Section -->
      <div class="qr-section">
        <h2>QR Code Settings</h2>
        <button class="btn btn-add-qr" onclick="addQRCode()">➕ Add More QR Code</button>
        <div id="qrControlsContainer"></div>
      </div>
    </section>

    <!-- Right Live A4 Auto-Fit Preview (Zero Scrollbars) -->
    <section class="preview-wrapper" id="previewWrapper">
      <div class="a4-scale-box" id="a4ScaleBox">
        <div class="a4-page" id="a4Page">
          <!-- Background Layer -->
          <img id="bgImage" class="bg-layer" alt="Background Template" />

          <!-- Text & Photo Layers -->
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

          <!-- Dynamic QR Codes Layer -->
          <div id="qrLayer"></div>
        </div>
      </div>
    </section>
  </main>

  <script>
    const previewWrapper = document.getElementById('previewWrapper');
    const a4ScaleBox = document.getElementById('a4ScaleBox');
    const a4Page = document.getElementById('a4Page');

    // Auto-Fit A4 Page perfectly inside Desktop Screen without any scrollbars
    function fitA4ToDesktop() {
      const availW = previewWrapper.clientWidth - 24;
      const availH = previewWrapper.clientHeight - 24;
      const naturalW = a4Page.offsetWidth;
      const naturalH = a4Page.offsetHeight;

      if (!naturalW || !naturalH) return;

      const scale = Math.min(availW / naturalW, availH / naturalH);
      a4Page.style.transform = `scale(${scale})`;
      a4ScaleBox.style.width = `${naturalW * scale}px`;
      a4ScaleBox.style.height = `${naturalH * scale}px`;
    }

    window.addEventListener('resize', fitA4ToDesktop);
    window.addEventListener('load', fitA4ToDesktop);

    // Form Elements
    const inNumber = document.getElementById('in-number');
    const inTopAddress = document.getElementById('in-top-address');
    const inBottomDetails = document.getElementById('in-bottom-details');
    const inVerticalDate = document.getElementById('in-vertical-date');
    const inRightAddress = document.getElementById('in-right-address');

    // Output Elements
    const outTopAddress = document.getElementById('out-top-address');
    const outMidNumber = document.getElementById('out-mid-number');
    const outBottomDetails = document.getElementById('out-bottom-details');
    const outBottomLeftNumber = document.getElementById('out-bottom-left-number');
    const outVerticalDate = document.getElementById('out-vertical-date');
    const outRightAddress = document.getElementById('out-right-address');
    const outBottomRightNumber = document.getElementById('out-bottom-right-number');

    const qrLayer = document.getElementById('qrLayer');
    const qrControlsContainer = document.getElementById('qrControlsContainer');

    // QR Code State List
    let qrList = [];
    let qrCounter = 0;

    function getAutoQRText() {
      return `No: ${inNumber.value}\n${inBottomDetails.value}\n${inRightAddress.value}`.trim();
    }

    function syncAllText() {
      outTopAddress.textContent = inTopAddress.value;
      outBottomDetails.textContent = inBottomDetails.value;
      outVerticalDate.textContent = inVerticalDate.value;
      outRightAddress.textContent = inRightAddress.value;

      const numVal = inNumber.value;
      outMidNumber.textContent = numVal;
      outBottomLeftNumber.textContent = numVal;
      outBottomRightNumber.textContent = numVal;

      qrList.forEach(qr => {
        if (qr.useAutoText) {
          renderQRCodeImage(qr);
        }
      });
    }

    [inNumber, inTopAddress, inBottomDetails, inVerticalDate, inRightAddress].forEach(el => {
      el.addEventListener('input', syncAllText);
    });

    function addQRCode(defaultX = 172, defaultY = 236, defaultSize = 26) {
      qrCounter++;
      const qr = {
        id: 'qr-' + qrCounter,
        label: 'QR #' + qrCounter,
        x: defaultX,
        y: defaultY,
        size: defaultSize,
        locked: false,
        useAutoText: true,
        customText: getAutoQRText()
      };
      qrList.push(qr);
      createQROverlayElement(qr);
      renderQRControls();
      renderQRCodeImage(qr);
    }

    function createQROverlayElement(qr) {
      const div = document.createElement('div');
      div.id = qr.id;
      div.className = 'qr-overlay' + (qr.locked ? ' locked' : '');
      div.style.left = qr.x + 'mm';
      div.style.top = qr.y + 'mm';
      div.style.width = qr.size + 'mm';
      div.style.height = qr.size + 'mm';
      div.title = qr.locked ? 'Locked' : 'Drag to move QR Code';

      const canvas = document.createElement('canvas');
      div.appendChild(canvas);

      div.addEventListener('mousedown', function (e) {
        if (qr.locked) return;
        e.preventDefault();

        const rect = a4Page.getBoundingClientRect();
        const pxPerMmX = rect.width / 210;
        const pxPerMmY = rect.height / 297;

        const startMouseX = e.clientX;
        const startMouseY = e.clientY;
        const startX = qr.x;
        const startY = qr.y;

        function onMouseMove(ev) {
          const dxMm = (ev.clientX - startMouseX) / pxPerMmX;
          const dyMm = (ev.clientY - startMouseY) / pxPerMmY;

          qr.x = Math.max(0, Math.min(210 - qr.size, +(startX + dxMm).toFixed(1)));
          qr.y = Math.max(0, Math.min(297 - qr.size, +(startY + dyMm).toFixed(1)));

          div.style.left = qr.x + 'mm';
          div.style.top = qr.y + 'mm';

          const xInput = document.getElementById(`x-${qr.id}`);
          const yInput = document.getElementById(`y-${qr.id}`);
          if (xInput) xInput.value = qr.x;
          if (yInput) yInput.value = qr.y;
        }

        function onMouseUp() {
          document.removeEventListener('mousemove', onMouseMove);
          document.removeEventListener('mouseup', onMouseUp);
        }

        document.addEventListener('mousemove', onMouseMove);
        document.addEventListener('mouseup', onMouseUp);
      });

      qrLayer.appendChild(div);
    }

    function renderQRCodeImage(qr) {
      const container = document.getElementById(qr.id);
      if (!container) return;
      const canvas = container.querySelector('canvas');
      if (!canvas) return;

      const textToEncode = qr.useAutoText ? getAutoQRText() : (qr.customText || ' ');

      if (typeof QRCode !== 'undefined' && QRCode.toCanvas) {
        QRCode.toCanvas(canvas, textToEncode, {
          width: 300,
          margin: 1,
          errorCorrectionLevel: 'L',
          color: {
            dark: '#000000',
            light: '#ffffff'
          }
        }, function (error) {
          if (error) console.error('QR Error:', error);
        });
      }
    }

    function renderQRControls() {
      qrControlsContainer.innerHTML = '';

      qrList.forEach(qr => {
        const card = document.createElement('div');
        card.className = 'qr-card';

        card.innerHTML = `
          <div class="qr-card-header">
            <span class="qr-card-title">${qr.label}</span>
            <div class="qr-card-actions">
              <button class="btn-sm btn-lock ${qr.locked ? 'locked' : ''}" onclick="toggleLockQR('${qr.id}')">
                ${qr.locked ? '🔒 Locked' : '🔓 Unlock'}
              </button>
              <button class="btn-sm btn-del" onclick="deleteQR('${qr.id}')">🗑️</button>
            </div>
          </div>

          <label class="checkbox-row">
            <input type="checkbox" ${qr.useAutoText ? 'checked' : ''} onchange="toggleAutoText('${qr.id}', this.checked)" />
            फॉर्म टेक्स्ट से ऑटो QR बनाएं
          </label>

          ${!qr.useAutoText ? `
            <div class="field-group" style="margin-bottom:8px;">
              <textarea rows="2" placeholder="कस्टम QR टेक्स्ट लिखें..." oninput="updateCustomQRText('${qr.id}', this.value)">${qr.customText}</textarea>
            </div>
          ` : ''}

          <div class="qr-row">
            <label>Size:</label>
            <input type="range" min="12" max="70" step="1" value="${qr.size}" oninput="resizeQR('${qr.id}', this.value)" />
            <span id="size-val-${qr.id}">${qr.size} mm</span>
          </div>

          <div class="qr-row">
            <label>X (mm):</label>
            <input type="number" id="x-${qr.id}" step="0.5" value="${qr.x}" ${qr.locked ? 'disabled' : ''} oninput="moveQRInput('${qr.id}', 'x', this.value)" />
            <label>Y (mm):</label>
            <input type="number" id="y-${qr.id}" step="0.5" value="${qr.y}" ${qr.locked ? 'disabled' : ''} oninput="moveQRInput('${qr.id}', 'y', this.value)" />
          </div>
        `;

        qrControlsContainer.appendChild(card);
      });
    }

    function toggleLockQR(id) {
      const qr = qrList.find(q => q.id === id);
      if (!qr) return;
      qr.locked = !qr.locked;
      const el = document.getElementById(id);
      if (el) {
        el.classList.toggle('locked', qr.locked);
        el.title = qr.locked ? 'Locked' : 'Drag to move QR Code';
      }
      renderQRControls();
    }

    function resizeQR(id, newSize) {
      const qr = qrList.find(q => q.id === id);
      if (!qr) return;
      qr.size = parseFloat(newSize);
      const el = document.getElementById(id);
      if (el) {
        el.style.width = qr.size + 'mm';
        el.style.height = qr.size + 'mm';
      }
      const label = document.getElementById(`size-val-${id}`);
      if (label) label.textContent = qr.size + ' mm';
    }

    function moveQRInput(id, axis, val) {
      const qr = qrList.find(q => q.id === id);
      if (!qr || qr.locked) return;
      const num = parseFloat(val) || 0;
      qr[axis] = num;
      const el = document.getElementById(id);
      if (el) {
        el.style[axis === 'x' ? 'left' : 'top'] = num + 'mm';
      }
    }

    function toggleAutoText(id, isAuto) {
      const qr = qrList.find(q => q.id === id);
      if (!qr) return;
      qr.useAutoText = isAuto;
      renderQRControls();
      renderQRCodeImage(qr);
    }

    function updateCustomQRText(id, val) {
      const qr = qrList.find(q => q.id === id);
      if (!qr) return;
      qr.customText = val;
      renderQRCodeImage(qr);
    }

    function deleteQR(id) {
      qrList = qrList.filter(q => q.id !== id);
      const el = document.getElementById(id);
      if (el) el.remove();
      renderQRControls();
    }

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

    // Initial Load
    syncAllText();
    addQRCode(172, 236, 26);
    fitA4ToDesktop();
  </script>
</body>
</html>
