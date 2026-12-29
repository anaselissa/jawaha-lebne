# توثيق ما تم إنجازه — مشروع «جواها لبنة»

## 1. تحليل المشروع وتقييم الأمان
- المجلد يمثل منيو رقمي ثابت (Static) لمتجر **جواها لبنة** مع طلب عبر واتساب ولوحة تحكم تعدّل ملفات GitHub مباشرة (`products.json`, `categories.json`, `images/`).
- المشكلة السابقة في `admin.html`: كلمة المرور كانت مكشوفة في الكود (`1234`) والتوكن يُحفظ في `localStorage`.

## 2. قرار الاستضافة
- تم اختيار **Cloudflare Pages + Pages Functions** (مجاني، بدون بطاقة بنكية، باندويث غير محدود) بدلاً من GitHub Pages وNetlify.
- تم اعتماد دومين `jawaha-lebne.pages.dev` (لأن دومين `*.github.io` لا يمكن تشغيله خلف كلاودفلير).

## 3. التعديلات البرمجية
- **Backend آمن (`functions/api/`):**
  - `_lib/auth.js`: جلسات `HttpOnly; Secure; SameSite=Strict` موقّعة بـ HMAC-SHA256 ومقارنة كلمة مرور آمنة (`timingSafeEqual`).
  - `_lib/github.js`: قراءة/كتابة الملفات ورفع الصور عبر GitHub API من السيرفر مع فحص مسارات الصور.
  - Endpoints: `login.js`, `logout.js`, `session.js`, `products.js`, `categories.js`, `upload-image.js`.
- **تحديث `admin.html`:** إزالة كلمة المرور الثابتة وشاشة التوكن و`localStorage`، وربطها بـ `/api/*`.
- **إعدادات النشر:** `wrangler.toml` (`[vars]` لـ `GITHUB_OWNER`, `GITHUB_REPO`, `GITHUB_BRANCH`)، `_headers`، `.gitignore`، `DEPLOY_CLOUDFLARE.md`.
- **الـ Commits:** `3e80163` (إضافة Functions وتحديث الأدمن) و`b3e47b8` (إضافة `[vars]` في `wrangler.toml`).

## 4. النشر والتحقق على Cloudflare Pages
- **المنيو العام:** https://jawaha-lebne.pages.dev/ — شغال (`200`) مع كل الأقسام والمنتجات والصور.
- **لوحة الأدمن:** https://jawaha-lebne.pages.dev/admin.html — شاشة الدخول و`/api/session` شغالين (`200`).
- **الـ Secrets المضبوطة:** `ADMIN_PASSWORD`, `SESSION_SECRET`, `GITHUB_TOKEN`.
- **تسجيل الدخول للأدمن:** اشتغل بنجاح.

## 5. المطلوب لاستكمال التشغيل النهائي
1. **لتحميل وحفظ المنتجات:** أضف `GITHUB_OWNER` = `anaselissa` و`GITHUB_REPO` = `jawaha-lebne` و`GITHUB_BRANCH` = `main` كـ Secrets في Cloudflare ثم اعمل **Retry deployment**.
2. **للتحديث التلقائي مستقبلاً:** أعد ربط الريبو من **Settings → Build → Git repository** (المشروع يعرض تنبيه بأن Git مفصول حالياً، لذا يعمل على الكوميت `3e80163` بدلاً من `b3e47b8`).
