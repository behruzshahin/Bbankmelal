# Bbankmelal
bank_app/ ├── main.py ├── models.py ├── schemas.py ├── database.py ├── crud.py └── requirements.txt `  ---
[Default Applications]                                                                                                                                                               
application/x-shellscript=termite.desktop<!DOCTYPE html>
<html lang="fa">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>دمو تراکنش بانکی (آنلاین، بدون API)</title>
  <style>
    body { font-family: sans-serif; background:#0f172a; color:#e2e8f0; margin:0; }
    .wrap { max-width: 720px; margin: 24px auto; padding: 16px; }
    h1 { font-size: 20px; margin-bottom: 12px; }
    .card { background:#111827; border:1px solid #374151; border-radius:12px; padding:16px; margin-bottom:16px; }
    label { display:block; margin:8px 0 4px; font-size:14px; color:#cbd5e1; }
    input, select, button, textarea {
      width:100%; padding:10px; border-radius:8px; border:1px solid #374151; background:#0b1220; color:#e2e8f0;
    }
    button { cursor:pointer; background:#2563eb; border:none; margin-top:10px; }
    button.secondary { background:#334155; }
    .row { display:flex; gap:12px; }
    .row > div { flex:1; }
    .status { margin-top:8px; font-size:13px; color:#a3e635; }
    .error { color:#f87171; }
    .sms { background:#0b1220; border:1px dashed #374151; padding:10px; border-radius:8px; margin-top:8px; font-size:13px; }
    .list-item { padding:10px; border-bottom:1px solid #1f2937; }
    .muted { color:#94a3b8; font-size:12px; }
    .badge { display:inline-block; background:#22c55e; color:#052e16; padding:2px 8px; border-radius:999px; font-size:12px; margin-left:6px; }
    .badge.dm { background:#06b6d4; color:#022c3a; }
  </style>
</head>
<body dir="rtl">
  <div class="wrap">
    <h1>دمو تراکنش بانکی — آنلاین بدون API (صرفاً نمایشی)</h1>

    <div class="card">
      <div class="row">
        <div>
          <label>شماره موبایل شما</label>
          <input id="phone" placeholder="مثلاً 09xxxxxxxxx" />
        </div>
        <div>
          <label>مبلغ (ریال)</label>
          <input id="amount" type="number" min="0" step="1000" placeholder="100000" />
        </div>
      </div>

      <div class="row">
        <div>
          <label>کارت مبدا</label>
          <input id="srcCard" placeholder="603799xxxxxxxxxx" />
        </div>
        <div>
          <label>کارت مقصد</label>
          <input id="dstCard" placeholder="603799xxxxxxxxxx" />
        </div>
      </div>

      <label>نام مقصد (اتوماتیک دمو)</label>
      <input id="dstName" placeholder="نام گیرنده" readonly />

      <label>توضیحات</label>
      <textarea id="memo" placeholder="اختیاری"></textarea>

      <div class="row">
        <div>
          <button id="genOtpBtn">دریافت رمز پویا (دمو)</button>
        </div>
        <div>
          <input id="otpInput" placeholder="رمز پویا ۶ رقمی" />
        </div>
      </div>

      <button id="submitBtn" class="secondary">ثبت تراکنش (دمو)</button>
      <div id="status" class="status"></div>
      <div id="smsBox" class="sms" style="display:none;"></div>
      <div id="errorBox" class="error"></div>
    </div>

    <div class="card">
      <h2 style="font-size:16px; margin-top:0;">تراکنش‌های ثبت‌شده (LocalStorage)</h2>
      <div id="txList"></div>
      <button id="clearBtn" class="secondary">پاک‌سازی لیست</button>
      <p class="muted">این‌ها صرفاً رکوردهای نمایشی در مرورگر شما هستند.</p>
    </div>

    <blockquote class="muted">این پروژه صرفاً آموزشی/نمایشی است و به شبکه بانکی متصل نیست.</blockquote>
  </div>

  <script>
    // Demo card → name map (local only)
    const cardBook = {
      "6037990000000001": "علی رضایی",
      "6037990000000002": "نگین محمدی",
      "6274121234567890": "بانک پاسارگاد (دمو)",
      "6037701234567890": "بانک صادرات (دمو)"
    };

    let currentOTP = null;

    const el = (id) => document.getElementById(id);
    const phone = el("phone");
    const amount = el("amount");
    const srcCard = el("srcCard");
    const dstCard = el("dstCard");
    const dstName = el("dstName");
    const memo = el("memo");
    const genOtpBtn = el("genOtpBtn");
    const otpInput = el("otpInput");
    const submitBtn = el("submitBtn");
    const status = el("status");
    const smsBox = el("smsBox");
    const errorBox = el("errorBox");
    const txList = el("txList");
    const clearBtn = el("clearBtn");

    // Autofill name when destination card changes (demo lookup)
    dstCard.addEventListener("input", () => {
      const number = dstCard.value.replace(/\s+/g, "");
      dstName.value = cardBook[number] || "—";
    });

    // Generate demo OTP
    genOtpBtn.addEventListener("click", () => {
      currentOTP = String(Math.floor(100000 + Math.random() * 900000));
      status.textContent = "رمز پویا (دمو) ایجاد شد. لطفاً وارد کنید.";
      smsBox.style.display = "block";
      smsBox.textContent = `SMS (دمو) به ${phone.value || "شماره نامشخص"}: رمز پویا شما ${currentOTP} — اعتبار 60 ثانیه (نمایشی)`;
      errorBox.textContent = "";
      // Auto-expire in 60s (demo)
      setTimeout(() => { currentOTP = null; }, 60000);
    });

    // Load transactions from localStorage
    function loadTx() {
      const items = JSON.parse(localStorage.getItem("demoTx") || "[]");
      txList.innerHTML = items.map(tx => {
        return `<div class="list-item">
          <div><strong>${tx.amount.toLocaleString()} ریال</strong> به ${tx.dstName} <span class="badge dm">dm</span></div>
          <div class="muted">${tx.srcCard} → ${tx.dstCard} | ${tx.time}</div>
          ${tx.memo ? `<div class="muted">توضیحات: ${tx.memo}</div>` : ""}
          <div class="muted">SMS (دمو): به ${tx.phone} ارسال شد</div>
        </div>`;
      }).join("");
    }
    loadTx();

    // Validate basic inputs
    function validate() {
      if (!phone.value.match(/^09\d{9}$/)) return "فرمت شماره موبایل صحیح نیست.";
      if (!amount.value || Number(amount.value) <= 0) return "مبلغ معتبر وارد کنید.";
      if (!srcCard.value.match(/^\d{16}$/)) return "کارت مبدا باید ۱۶ رقمی باشد.";
      if (!dstCard.value.match(/^\d{16}$/)) return "کارت مقصد باید ۱۶ رقمی باشد.";
      if (!currentOTP) return "ابتدا رمز پویا (دمو) دریافت کنید.";
      if (otpInput.value !== currentOTP) return "رمز پویا نادرست است یا منقضی شده.";
      return null;
    }

    // Submit demo transaction
    submitBtn.addEventListener("click", () => {
      errorBox.textContent = "";
      status.textContent = "";
      const err = validate();
      if (err) { errorBox.textContent = err; return; }

      // Build transaction record
      const record = {
        phone: phone.value,
        amount: Number(amount.value),
        srcCard: srcCard.value,
        dstCard: dstCard.value,
        dstName: dstName.value === "—" ? "نام نامشخص (دمو)" : dstName.value,
        memo: memo.value.trim(),
        time: new Date().toLocaleString("fa-IR"),
        status: "dm"
      };

      // Save to localStorage (demo persistence)
      const items = JSON.parse(localStorage.getItem("demoTx") || "[]");
      items.unshift(record);
      localStorage.setItem("demoTx", JSON.stringify(items));
      loadTx();

      // Show DM status and mock SMS
      status.textContent = "تراکنش دمو با وضعیت dm ثبت شد.";
      smsBox.style.display = "block";
      smsBox.textContent = `SMS (دمو) به ${record.phone}: مبلغ ${record.amount.toLocaleString()} ریال به کارت ${record.dstCard} ارسال شد. وضعیت: dm`;
      currentOTP = null;
      otpInput.value = "";
    });

    clearBtn.addEventListener("click", () => {
      localStorage.removeItem("demoTx");
      txList.innerHTML = "";
    });
  </script>
</body>
</html>