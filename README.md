<!doctype html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>ديوانية مخمل | حجوزات الديوانية</title>
  <meta name="description" content="احجز جلستك في ديوانية مخمل — جلسات فاخرة وخدمات متكاملة." />
  <link rel="stylesheet" href="styles.css" />
</head>
<body>
  <div class="loader" id="loader"><div><b>ديوانية مخمل</b><span>تهيئة تجربة الحجز الفاخرة...</span><i></i></div></div>
  <div class="noise"></div><div class="spotlight" id="spotlight"></div>
  <header class="topbar">
    <a class="brand" href="#hero"><span>م</span><b>ديوانية مخمل</b></a>
    <nav><a href="#sessions">الجلسات</a><a href="#booking">الحجز</a><a href="#contact">التواصل</a><a href="admin.html">الإدارة</a></nav>
    <a class="btn gold" href="#booking">احجز الآن</a>
  </header>
  <main>
    <section id="hero" class="hero">
      <div class="hero-bg"></div><div class="hero-overlay"></div>
      <div class="hero-content reveal">
        <div class="badge"><span></span> تجربة حجز فاخرة ومباشرة</div>
        <h1>ديوانية مخمل</h1>
        <p>احجز جلستك في أجواء راقية، خدمات متكاملة، وتجربة مناسبة للعائلة والأصدقاء.</p>
        <div class="actions"><a class="btn gold magnetic" href="#sessions">استعرض الجلسات</a><a class="btn glass magnetic" target="_blank" href="https://maps.app.goo.gl/NhhGSX7V8s8mft5S6">افتح الخريطة</a></div>
        <div class="stats"><div><b>4</b><span>جلسات</span></div><div><b>24/7</b><span>حجز سريع</span></div><div><b>VIP</b><span>تجربة فاخرة</span></div></div>
      </div>
      <aside class="hero-card reveal"><img src="assets/exterior.png" alt="صورة ديوانية مخمل من الخارج"><div><strong>مخمل لاونج</strong><small>واجهة فاخرة · جاهزة للحجز</small></div></aside>
      <div class="marquee"><span>جلسات فاخرة</span><span>ضيافة</span><span>شاشة</span><span>قهوة وشاي</span><span>خصوصية</span><span>خدمة ممتازة</span></div>
    </section>
    <section class="section" id="sessions">
      <div class="section-head reveal"><p>اختر جلستك</p><h2>جلسات مصممة للراحة والفخامة</h2><span>اضغط على احجز وسيتم تعبئة اسم الجلسة تلقائيًا في نموذج الحجز.</span></div>
      <div class="sessions-grid" id="sessionsGrid"></div>
    </section>
    <section class="section booking-section" id="booking">
      <div class="booking-shell reveal">
        <div class="booking-copy"><p>نموذج الحجز</p><h2>أكد حجزك خلال أقل من دقيقة</h2><span>بعد الضغط على تأكيد الحجز سيتم حفظ الطلب في لوحة الإدارة محليًا وتجهيز رسالة واتساب للإرسال.</span><ul><li>لا يوجد دفع إلكتروني</li><li>لا تسجيل دخول للعملاء</li><li>تأكيد سريع من الإدارة</li></ul></div>
        <form id="bookingForm" class="booking-form">
          <label>الاسم<input name="name" required placeholder="مثال: علي السفري"></label>
          <label>رقم الجوال<input name="phone" required inputmode="tel" placeholder="05xxxxxxxx"></label>
          <label>تاريخ الحجز<input name="date" type="date" required></label>
          <label>وقت الحجز<input name="time" type="time" required></label>
          <label>اسم الجلسة<select name="session" id="sessionSelect" required></select></label>
          <label>عدد الأشخاص<input name="people" type="number" min="1" value="8" required></label>
          <label class="wide">ملاحظات اختيارية<textarea name="notes" rows="4" placeholder="اكتب أي طلبات إضافية..."></textarea></label>
          <button class="btn gold wide big" type="submit">تأكيد الحجز</button>
        </form>
      </div>
    </section>
    <section class="section contact" id="contact">
      <div class="contact-card reveal"><p>معلومات التواصل</p><h2>تواصل معنا أو زر موقعنا</h2><div class="contact-actions"><a class="btn gold" id="waBtn" target="_blank">واتساب</a><a class="btn glass" href="tel:05xxxxxxxx">رقم الجوال</a><a class="btn glass" target="_blank" href="https://maps.app.goo.gl/NhhGSX7V8s8mft5S6">Google Maps</a></div><div class="hours"><b>ساعات العمل</b><span>يوميًا من 4 مساءً إلى 2 صباحًا</span></div></div>
    </section>
  </main>
  <div class="toast" id="toast"></div>
  <script src="app.js"></script>
</body>
</html>
