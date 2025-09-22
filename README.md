# My-links <!doctype html>
<html lang="ar">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>معرض الروابط</title>
  <style>
    :root{--bg:#f6f7fb;--card:#fff;--accent:#0a84ff}
    body{font-family: system-ui,Segoe UI,Roboto,"Helvetica Neue",Arial; background:var(--bg); margin:0;padding:24px; color:#111; direction:rtl}
    .container{max-width:980px;margin:0 auto}
    h1{margin:0 0 18px;font-size:20px}
    .grid{display:grid;grid-template-columns: repeat(auto-fit,minmax(280px,1fr));gap:16px}
    .card{background:var(--card);border-radius:12px;padding:12px;box-shadow:0 6px 18px rgba(20,30,60,0.06);display:flex;flex-direction:column;gap:10px;align-items:stretch}
    .thumb{height:180px;border-radius:8px;background:#eee;background-size:cover;background-position:center;display:block}
    .title{font-weight:600;font-size:15px;margin-top:4px}
    .actions{display:flex;gap:8px;flex-wrap:wrap}
    .btn{padding:8px 10px;border-radius:8px;border:0;cursor:pointer;font-weight:600}
    .btn.open{background:var(--accent);color:white}
    .btn.copy{background:#efefef}
    .note{font-size:13px;color:#555;margin-top:6px}
    .open-all{margin:20px 0;display:flex;gap:8px;align-items:center}
    footer{margin-top:28px;font-size:13px;color:#666}
    @media (max-width:420px){.thumb{height:150px}}
  </style>
</head>
<body>
  <div class="container">
    <h1>المعرض — اضغط على الصورة لفتح الصفحة (أو استخدم زر فتح الكل)</h1>

    <div class="open-all">
      <button id="openAllBtn" class="btn open">افتح كل الصفحات في تبّات جديدة</button>
      <div class="note">ملاحظة: المتصفحات قد تمنع النوافذ المنبثقة إذا لم تسمح للموقع</div>
    </div>

    <div class="grid" id="grid">
      <!-- بطاقة 1: Snapchat -->
      <div class="card">
        <a href="https://snapchat.com/t/oplGgti9" class="thumb-link" target="_blank" rel="noopener noreferrer">
          <div class="thumb" style="background-image:url('https://via.placeholder.com/800x450?text=Snapchat+Link');"></div>
        </a>
        <div class="title">Snapchat</div>
        <div class="actions">
          <a href="https://snapchat.com/t/oplGgti9" target="_blank" rel="noopener noreferrer"><button class="btn open">افتح الرابط</button></a>
          <button class="btn copy" data-copy="https://snapchat.com/t/oplGgti9">نسخ الرابط</button>
        </div>
        <div class="note">رابط Snapchat: oplGgti9</div>
      </div>

      <!-- بطاقة 2: رقم 1 -->
      <div class="card">
        <div class="thumb" style="background-image:url('https://via.placeholder.com/800x450?text=Phone+1');"></div>
        <div class="title">رقم الهاتف 1</div>
        <div class="actions">
          <button class="btn open" onclick="openWhatsApp('966557334221')">فتح في واتساب</button>
          <button class="btn copy" data-copy="+966 55 733 4221">نسخ الرقم</button>
        </div>
        <div class="note">+966 55 733 4221</div>
      </div>

      <!-- بطاقة 3: رقم 2 -->
      <div class="card">
        <div class="thumb" style="background-image:url('https://via.placeholder.com/800x450?text=Phone+2');"></div>
        <div class="title">رقم الهاتف 2</div>
        <div class="actions">
          <button class="btn open" onclick="openWhatsApp('966544750445')">فتح في واتساب</button>
          <button class="btn copy" data-copy="+966 54 475 0445">نسخ الرقم</button>
        </div>
        <div class="note">+966 54 475 0445</div>
      </div>

      <!-- بطاقة 4: TikTok -->
      <div class="card">
        <a href="https://www.tiktok.com/@shawati_eadn?_t=ZS-8zx1azxQKKj&_r=1" class="thumb-link" target="_blank" rel="noopener noreferrer">
          <div class="thumb" style="background-image:url('https://via.placeholder.com/800x450?text=TikTok');"></div>
        </a>
        <div class="title">تيك توك — shawati_eadn</div>
        <div class="actions">
          <a href="https://www.tiktok.com/@shawati_eadn?_t=ZS-8zx1azxQKKj&_r=1" target="_blank" rel="noopener noreferrer"><button class="btn open">افتح التيك توك</button></a>
          <button class="btn copy" data-copy="https://www.tiktok.com/@shawati_eadn?_t=ZS-8zx1azxQKKj&_r=1">نسخ الرابط</button>
        </div>
        <div class="note">@shawati_eadn</div>
      </div>

      <!-- بطاقة 5: Instagram -->
      <div class="card">
        <a href="https://www.instagram.com/shawatieadn?igsh=MThjYjhzeHhrcWRyZw%3D%3D&utm_source=qr" class="thumb-link" target="_blank" rel="noopener noreferrer">
          <div class="thumb" style="background-image:url('https://via.placeholder.com/800x450?text=Instagram');"></div>
        </a>
        <div class="title">إنستجرام — shawatieadn</div>
        <div class="actions">
          <a href="https://www.instagram.com/shawatieadn?igsh=MThjYjhzeHhrcWRyZw%3D%3D&utm_source=qr" target="_blank" rel="noopener noreferrer"><button class="btn open">افتح الإنستغرام</button></a>
          <button class="btn copy" data-copy="https://www.instagram.com/shawatieadn?igsh=MThjYjhzeHhrcWRyZw%3D%3D&utm_source=qr">نسخ الرابط</button>
        </div>
        <div class="note">shawatieadn</div>
      </div>

      <!-- بطاقة 6: رقم مكرر (مع تصحيح) -->
      <div class="card">
        <div class="thumb" style="background-image:url('https://via.placeholder.com/800x450?text=Phone+3');"></div>
        <div class="title">رقم الهاتف مكرر</div>
        <div class="actions">
          <button class="btn open" onclick="openWhatsApp('966557334221')">فتح في واتساب</button>
          <button class="btn copy" data-copy="‭+966 557334221‬">نسخ الرقم</button>
        </div>
        <div class="note">‭+966 557334221‬ (مكرر)</div>
      </div>

    </div>

    <footer>
      تم إنشاء الصفحة تلقائياً من الروابط/الأرقام التي أرسلتها. تريد تعديل الصور أو النصوص؟ قلّي وش أحط مكان كل صورة وأعدل لك.
    </footer>
  </div>

  <script>
    // جمع كل الروابط التي نريد فتحها عند الضغط على "افتح كل"
    const linksToOpen = [
      'https://snapchat.com/t/oplGgti9',
      'https://www.tiktok.com/@shawati_eadn?_t=ZS-8zx1azxQKKj&_r=1',
      'https://www.instagram.com/shawatieadn?igsh=MThjYjhzeHhrcWRyZw%3D%3D&utm_source=qr',
      // أضف روابط واتساب كروابط مباشرة (يمكن فتحها)
      'https://wa.me/966557334221',
      'https://wa.me/966544750445',
    ];

    document.getElementById('openAllBtn').addEventListener('click', () => {
      // فتح كل رابط في تاب جديد — قد تقوم المتصفحات بحظر بعضها كـ popups
      linksToOpen.forEach(url => {
        window.open(url, '_blank', 'noopener,noreferrer');
      });
    });

    // نسخ نص للـ clipboard
    document.querySelectorAll('.btn.copy').forEach(btn => {
      btn.addEventListener('click', async (e) => {
        const text = btn.getAttribute('data-copy') || '';
        try {
          await navigator.clipboard.writeText(text);
          btn.textContent = 'تم النسخ ✓';
          setTimeout(()=> btn.textContent = 'نسخ الرابط', 1200);
        } catch(err) {
          alert('لم أتمكن من النسخ تلقائياً — انسخ يدوياً: ' + text);
        }
      });
    });

    // افتح رابط واتساب برقم سعودي (صيغة رقم دولي بدون +)
    function openWhatsApp(numDigitsOnly){
      const url = 'https://wa.me/' + numDigitsOnly;
      window.open(url, '_blank', 'noopener,noreferrer');
    }

    // لو تريد: لو ضغطت على الصورة نفسها تفتح الرابط — السلوك موجود عبر عناصر <a> المحيطة بالـ .thumb
  </script>
</body>
</html>
