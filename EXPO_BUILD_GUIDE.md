# راهنمای ساخت APK با Expo EAS

## مرحله ۱: نصب پیش‌نیازها

### نصب Node.js
اگر Node.js نصب نیست، از https://nodejs.org دانلود و نصب کنید.

### نصب Expo CLI
```bash
npm install -g expo-cli
npm install -g eas-cli
```

## مرحله ۲: آماده‌سازی پروژه

### نصب وابستگی‌ها
```bash
cd C:\Users\USer\CascadeProjects\hamseda-app\mobile
npm install
```

### تنظیم آدرس سرور
فایل `src/config/api.js` را باز کنید و آدرس سرور خود را تنظیم کنید:
```javascript
const API_BASE_URL = 'http://YOUR_SERVER_IP:5000/api';
```

### آماده‌سازی تصاویر
در پوشه `assets/` فایل‌های زیر را با ابعاد صحیح قرار دهید:
- `icon.png` (1024x1024)
- `adaptive-icon.png` (1024x1024) 
- `splash.png` (1284x2778)
- `favicon.png` (32x32)

برای ساخت سریع تصاویر می‌توانید از https://makeappicon.com/ استفاده کنید.

## مرحله ۳: ورود به حساب Expo

```bash
eas login
```

این دستور شما را به حساب Expo هدایت می‌کند. اگر حساب ندارید، یک حساب رایگان بسازید.

## مرحله ۴: ساخت APK

### گزینه A: ساخت با EAS Cloud (توصیه شده)

```bash
eas build --platform android --profile preview
```

این دستور APK را در سرورهای Expo می‌سازد و لینک دانلود به شما می‌دهد.

### گزینه B: ساخت محلی (نیاز به Android SDK)

```bash
eas build --platform android --profile preview --local
```

این دستور APK را روی سیستم شما می‌سازد.

## مرحله ۵: دریافت APK

### برای EAS Cloud:
پس از اتمام ساخت، لینک دانلود به شما نمایش داده می‌شود.

### برای ساخت محلی:
APK در مسیر زیر قرار می‌گیرد:
```
C:\Users\USer\CascadeProjects\hamseda-app\mobile\build\outputs\apk\preview\app-preview.apk
```

## مرحله ۶: نصب و تست

### نصب روی دستگاه اندروید:
```bash
adb install app-preview.apk
```

یا فایل APK را مستقیماً به گوشی منتقل و نصب کنید.

## عیب‌یابی

### خطای "eas: command not found"
```bash
npm install -g eas-cli
```

### خطای "assets not found"
مطمئن شوید فایل‌های تصویری در پوشه `assets/` با ابعاد صحیح وجود دارند.

### خطای "build failed"
1. لاگ‌های خطا را بررسی کنید
2. اطمینان حاصل کنید که همه وابستگی‌ها نصب شده‌اند
3. نسخه Node.js را بررسی کنید (نسخه 16 یا بالاتر)

## ساخت نسخه Production

برای نسخه نهایی:
```bash
eas build --platform android --profile production
```

## مدیریت نسخه‌ها

برای تغییر نسخه، فایل `app.json` را ویرایش کنید:
```json
{
  "expo": {
    "version": "1.0.1",
    "android": {
      "versionCode": 2
    }
  }
}
```

## پشتیبانی

برای مشکلات بیشتر:
- مستندات Expo: https://docs.expo.dev
- انجمن Expo: https://forums.expo.dev
- مستندات EAS: https://docs.expo.dev/build/introduction
