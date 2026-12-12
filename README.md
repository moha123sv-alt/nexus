# نكس — نسخة التركيب (PWA)

هذا المجلد ليس المشروع، بل نسخة النشر منه: صفحتان في ملف واحد بناهما
`build/make-single-file.py` من المشروع، وفوقهما طبقة تركيب وتشغيل بلا شبكة
أضافها `build/make-pwa.py`:

- `index.html` — التطبيق كاملاً في ملف واحد (من `nexus-preview.html`).
- `selftest.html` — صفحة الفحص الذاتي في ملف واحد (من `nexus-selftest-preview.html`).
- `tests/selftest.html` — صفحة تحويل إلى `selftest.html`، لأن هذا مسار الفحص في المشروع.
- `manifest.webmanifest` — اسم التطبيق وأيقوناته ووضعه عند التثبيت.
- `sw.js` — عامل الخدمة: يخزّن الهيكل بعد أول فتح، فيعمل التطبيق بلا شبكة.
- `icon-192.png`, `icon-512.png`, `icon-512-maskable.png`, `apple-touch-icon-180.png` — أيقونات من `favicon.svg`.

الطبقة إضافية بالكامل: لا سطر من منطق التطبيق تغيّر، والزيادة محصورة في
وسم `<link rel="manifest">` وبعض وسوم `<meta>` في الرأس، وسكربت تسجيل عامل
الخدمة في آخر الصفحة.

الاستضافة: GitHub Pages، الفرع `main`، الجذر.
