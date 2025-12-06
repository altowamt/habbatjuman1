# حبات الجمان - نسخة Railway
## Habat Al-Juman - Railway Deployment

## خطوات النشر على Railway:

### 1. إنشاء حساب وربط GitHub
1. سجل حساب على [railway.app](https://railway.app)
2. ارفع هذا المجلد على GitHub كـ Repository جديد

### 2. إنشاء مشروع جديد
1. اضغط "New Project"
2. اختر "Deploy from GitHub repo"
3. اختر الـ Repository اللي رفعته

### 3. إضافة قاعدة بيانات PostgreSQL
1. في المشروع، اضغط "New" → "Database" → "PostgreSQL"
2. Railway سيضيف `DATABASE_URL` تلقائياً

### 4. إضافة المتغيرات البيئية (Environment Variables)
اضغط على المشروع → Variables وأضف:

```
SESSION_SECRET=your_random_secret_here
RESEND_API_KEY=re_xxxxx (من resend.com)
TWILIO_ACCOUNT_SID=ACxxxx (اختياري - للواتساب)
TWILIO_AUTH_TOKEN=xxxx (اختياري - للواتساب)
```

### 5. تشغيل قاعدة البيانات
بعد النشر، افتح Terminal في Railway واكتب:
```bash
npm run db:push
```

### 6. إعداد الدومين
1. اضغط Settings → Domains
2. أضف دومين مجاني من Railway أو دومينك الخاص

---

## الملفات المهمة:
- `Procfile` - أمر التشغيل
- `railway.json` - إعدادات Railway
- `package.json` - مُحدث للإنتاج

## ملاحظات:
- Railway يعطيك $5 رصيد مجاني كل شهر
- كافي لتشغيل الموقع 24/7
- إذا احتجت أكثر، الأسعار تبدأ من $5/شهر
