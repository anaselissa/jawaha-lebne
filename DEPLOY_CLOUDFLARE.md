# خطوات النشر على Cloudflare Pages (مجاني وبدون بطاقة)

تم تأمين لوحة التحكم عبر **Cloudflare Pages Functions** بحيث:
- لا توجد كلمة مرور مكتوبة داخل `admin.html`.
- لا يُحفظ أي GitHub Token في المتصفح أو `localStorage`.
- الجلسة تتم عبر **Cookie موقّع (HMAC-SHA256) ومخفي عن JavaScript (`HttpOnly; Secure; SameSite=Strict`)**.
- جميع عمليات التعديل ورفع الصور تمر عبر `/api/*` على السيرفر.

## 1. ارفع التعديلات إلى GitHub
بعد مراجعة التغييرات، ارفعها لفرع `main`:
```bash
git add .
git commit -m "Move admin backend to Cloudflare Pages Functions"
git push origin main
```

## 2. أنشئ مشروع Cloudflare Pages
1. ادخل إلى لوحة تحكم [Cloudflare](https://dash.cloudflare.com).
2. من القائمة الجانبية: **Workers & Pages** → **Create** → **Pages** → **Connect to Git**.
3. اختر ريبو `anaselissa/jawaha-lebne` والفرع `main`.
4. في إعدادات البناء (Build settings):
   - **Framework preset:** `None`
   - **Build command:** *(اتركه فارغاً)*
   - **Build output directory:** `.` (أو `/` حسب الواجهة)
5. اضغط **Save and Deploy**.

## 3. أضف المتغيرات السرية (Environment Variables)
من داخل مشروعك في Cloudflare Pages:
**Settings** → **Variables and Secrets** → **Add** (فعّل خيار **Encrypt / Secret** للقيم الحساسة) وأضف هذه القيم لبيئة **Production**:

| الاسم | القيمة | النوع |
| :--- | :--- | :--- |
| `ADMIN_PASSWORD` | كلمة مرور قوية وطويلة خاصة بلوحة التحكم | Secret |
| `SESSION_SECRET` | نص عشوائي طويل (32+ حرف) لتوقيع الجلسة | Secret |
| `GITHUB_TOKEN` | Fine-grained PAT بصلاحية `Contents: Read and write` على هذا الريبو فقط | Secret |
| `GITHUB_OWNER` | `anaselissa` | Text |
| `GITHUB_REPO` | `jawaha-lebne` | Text |
| `GITHUB_BRANCH` | `main` | Text |

> لتوليد `SESSION_SECRET` عشوائي قوي من أي تيرمنال:
> ```bash
> node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
> ```

بعد إضافة المتغيرات، اعمل **Retry deployment** (أو ادفع commit جديد) لتفعيلها على السيرفر.

## 4. (اختياري) حماية إضافية من تخمين كلمة المرور
إذا كان عندك دومين خاص لاحقاً، يمكنك تفعيل قاعدة Rate Limiting مجانية من Cloudflare WAF على `/api/login`. وحتى على `*.pages.dev`، اختر `ADMIN_PASSWORD` قوية (16 حرفاً أو أكثر).

## 5. (اختياري) تحويل رابط `github.io` القديم
إذا عندك زبائن أو QR Code على رابط GitHub Pages القديم، أنشئ فرعاً منفصلاً مثلاً `gh-pages` وضع فيه ملف `index.html` بسيط يحوّل الزائر تلقائياً إلى رابط `https://YOUR-PROJECT.pages.dev`:
```html
<!DOCTYPE html>
<html lang="ar">
<head>
  <meta charset="UTF-8">
  <meta http-equiv="refresh" content="0;url=https://YOUR-PROJECT.pages.dev/">
  <script>window.location.replace("https://YOUR-PROJECT.pages.dev/");</script>
  <title>جواها لبنة</title>
</head>
<body>
  <a href="https://YOUR-PROJECT.pages.dev/">انتقل إلى المنيو الجديد</a>
</body>
</html>
```
ثم من إعدادات GitHub Pages وجّهه لفرع `gh-pages`.
