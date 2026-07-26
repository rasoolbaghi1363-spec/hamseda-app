# راهنمای سریع شروع به کار - هم‌صدا

## مراحل سریع برای ساخت APK

### ۱. نصب ابزارها
```bash
npm install -g expo-cli eas-cli
```

### ۲. نصب وابستگی‌های پروژه
```bash
cd C:\Users\USer\CascadeProjects\hamseda-app\mobile
npm install
```

### ۳. آماده‌سازی تصاویر
فایل‌های زیر را در پوشه `assets/` قرار دهید:
- icon.png (1024x1024)
- adaptive-icon.png (1024x1024)
- splash.png (1284x2778)
- favicon.png (32x32)

### ۴. ورود به Expo
```bash
eas login
```

### ۵. ساخت APK
```bash
eas build --platform android --profile preview
```

### ۶. دریافت و نصب APK
پس از اتمام ساخت، لینک دانلود دریافت کنید و APK را نصب کنید.

## راه‌اندازی بکند

### ۱. نصب وابستگی‌های بکند
```bash
cd C:\Users\USer\CascadeProjects\hamseda-app\backend
npm install
```

### ۲. تنظیم متغیرهای محیطی
```bash
cp .env.example .env
```
فایل `.env` را ویرایش کنید و مقادیر مناسب را وارد کنید.

### ۳. اجرای بکند
```bash
npm start
```

### ۴. تنظیم آدرس سرور در موبایل
فایل `mobile/src/config/api.js` را ویرایش کنید:
```javascript
const API_BASE_URL = 'http://YOUR_SERVER_IP:5000/api';
```

## تست اپلیکیشن

### اجرا روی شبیه‌ساز
```bash
cd mobile
npm start
```

سپس با اسکن QR Code روی شبیه‌ساز اجرا کنید.

### اجرا روی دستگاه واقعی
```bash
npm run android
```

## ساختار پروژه

```
hamseda-app/
├── backend/           # بکند Node.js
│   ├── models/       # مدل‌های دیتابیس
│   ├── routes/       # مسیرهای API
│   └── server.js     # سرور اصلی
├── mobile/           # اپلیکیشن Expo
│   ├── src/
│   │   ├── screens/  # صفحات اپلیکیشن
│   │   └── config/   # تنظیمات API
│   ├── assets/       # تصاویر اپلیکیشن
│   └── app.json      # تنظیمات Expo
└── README.md         # مستندات کامل
```

## ویژگی‌های اپلیکیشن

- ✅ ثبت‌نام و ورود کاربران
- ✅ ثبت نظرسنجی میدانی با GPS
- ✅ ثبت تجربیات پرسشگران
- ✅ مدرسه پایش و آموزش
- ✅ پنل مدیریت کامل
- ✅ اعلان‌های زنده
- ✅ نقشه استقرار استانی
- ✅ سیستم اخبار و ابلاغیه‌ها

## پشتیبانی

برای سوالات بیشتر، مستندات را بررسی کنید یا با تیم پشتیبانی تماس بگیرید.
