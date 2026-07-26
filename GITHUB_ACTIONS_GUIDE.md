# راهنمای ساخت APK با GitHub Actions

## 🚀 بهترین روش برای ساخت APK

از آنجا که ساخت EAS با خطای Gradle مواجه می‌شود، استفاده از GitHub Actions بهترین گزینه است.

## 📋 مراحل لازم:

### ۱. ایجاد مخزن GitHub

1. به https://github.com/new بروید
2. نام مخزن را `hamseda-app` بگذارید
3. مخزن را Public یا Private انتخاب کنید
4. روی "Create repository" کلیک کنید

### ۲. آپلود پروژه

**روش ۱: با Git (اگر نصب دارید):**
```bash
cd C:\Users\USer\CascadeProjects\hamseda-app
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/hamseda-app.git
git push -u origin main
```

**روش ۲: بدون Git (آپلود دستی):**
1. به صفحه مخزن GitHub بروید
2. روی "uploading an existing file" کلیک کنید
3. همه فایل‌ها و پوشه‌های پروژه را انتخاب و آپلود کنید
4. روی "Commit changes" کلیک کنید

### ۳. دریافت EXPO_TOKEN

1. به https://expo.dev/accounts/[username]/settings/access-tokens بروید
2. روی "Create new token" کلیک کنید
3. نام توکن را "GitHub Actions" بگذارید
4. دسترسی "Build" را انتخاب کنید
5. روی "Create token" کلیک کنید
6. توکن را کپی کنید (فقط یک بار نمایش داده می‌شود)

### ۴. تنظیم Secrets در GitHub

1. به مخزن GitHub بروید
2. Settings → Secrets and variables → Actions
3. روی "New repository secret" کلیک کنید
4. Name: `EXPO_TOKEN`
5. Secret: توکنی که کپی کردید را اینجا بچسبانید
6. روی "Add secret" کلیک کنید

### ۵. اجرای Workflow

**روش خودکار:**
- اگر پروژه را با Git آپلود کرده باشید، workflow به صورت خودکار اجرا می‌شود

**روش دستی:**
1. به تب "Actions" در مخزن GitHub بروید
2. Workflow "Build Android APK" را انتخاب کنید
3. روی "Run workflow" کلیک کنید
4. روی دکمه سبز "Run workflow" کلیک کنید

### ۶. دانلود APK

1. منتظر بمانید تا workflow تمام شود (5-10 دقیقه)
2. به پایین صفحه workflow بروید
3. در بخش "Artifacts"، روی "app-release" کلیک کنید
4. فایل APK را دانلود کنید

## 🔧 عیب‌یابی

### اگر workflow با خطا مواجه شد:

1. به تب "Actions" بروید
2. روی workflow کلیک کنید
3. روی مرحله‌ای که خطا داده کلیک کنید
4. لاگ‌های خطا را بررسی کنید

### خطاهای رایج:

**EXPO_TOKEN معتبر نیست:**
- توکن جدید ایجاد کنید
- Secret را در GitHub به‌روزرسانی کنید

**وابستگی‌ها نصب نشدند:**
- package-lock.json را بررسی کنید
- وابستگی‌ها را محلی نصب کنید: `npm install`

**ساخت EAS شکست خورد:**
- به داشبورد Expo بروید: https://expo.dev
- لاگ‌های ساخت را بررسی کنید
- تنظیمات app.json را بررسی کنید

## 📱 نصب APK روی دستگاه

1. APK را دانلود کنید
2. روی دستگاه اندروید، به Settings → Security بروید
3. "Unknown sources" را فعال کنید
4. فایل APK را باز کنید
5. روی "Install" کلیک کنید

## 🎯 مزایای این روش:

✅ نیازی به نصب ابزارهای محلی ندارد
✅ ساخت خودکار و قابل تکرار
✅ رایگان برای پروژه‌های عمومی
✅ بدون نیاز به Java یا Android Studio
✅ کنترل نسخه با Git
✅ تاریخچه ساخت‌ها

## 📞 پشتیبانی

اگر با مشکلی مواجه شدید:
- مستندات GitHub Actions: https://docs.github.com/en/actions
- مستندات EAS: https://docs.expo.dev/build/introduction
- انجمن Expo: https://forums.expo.dev

---

**پروژه هم‌صدا آماده ساخت با GitHub Actions است.**
