# هم‌صدا - سامانه رصد افکار عمومی

یک اپلیکیشن کامل برای رصد افکار عمومی و ثبت روایت‌های شهروندان شامل بکند Node.js و اپلیکیشن موبایل React Native.

## 📋 ساختار پروژه

```
hamseda-app/
├── backend/           # بکند Node.js/Express
│   ├── models/       # مدل‌های MongoDB
│   ├── routes/       # مسیرهای API
│   ├── server.js     # سرور اصلی
│   └── package.json
├── mobile/           # اپلیکیشن React Native
│   ├── src/
│   │   ├── screens/  # صفحات اپلیکیشن
│   │   └── config/   # تنظیمات API
│   ├── App.js        # کامپوننت اصلی
│   └── package.json
└── README.md
```

## 🚀 راه‌اندازی بکند

### پیش‌نیازها
- Node.js (نسخه 16 یا بالاتر)
- MongoDB (نسخه 4.4 یا بالاتر)

### نصب و اجرا

1. نصب وابستگی‌ها:
```bash
cd backend
npm install
```

2. تنظیم متغیرهای محیطی:
```bash
cp .env.example .env
```

فایل `.env` را ویرایش کرده و مقادیر مناسب را وارد کنید:
```
PORT=5000
MONGODB_URI=mongodb://localhost:27017/hamseda
JWT_SECRET=your_jwt_secret_key_here
```

3. اجرای سرور:
```bash
npm start
# یا برای حالت توسعه
npm run dev
```

سرور روی پورت 5000 اجرا خواهد شد.

## 📱 راه‌اندازی اپلیکیشن موبایل

### پیش‌نیازها
- Node.js (نسخه 16 یا بالاتر)
- Android Studio (برای ساخت APK)
- React Native CLI

### نصب و اجرا

1. نصب وابستگی‌ها:
```bash
cd mobile
npm install
```

2. تنظیم آدرس سرور:
فایل `src/config/api.js` را باز کرده و `API_BASE_URL` را به آدرس سرور خود تغییر دهید:
```javascript
const API_BASE_URL = 'http://YOUR_SERVER_IP:5000/api';
```

3. اجرا روی اندروید:
```bash
npm run android
```

### ساخت APK

1. اطمینان از اجرای اندروید استودیو و نصب SDK

2. ساخت APK:
```bash
cd android
./gradlew assembleRelease
```

APK در مسیر `android/app/build/outputs/apk/release/` قرار می‌گیرد.

## 📡 API Endpoints

### احراز هویت
- `POST /api/auth/register` - ثبت‌نام کاربر جدید
- `POST /api/auth/login` - ورود کاربر
- `GET /api/auth/me` - دریافت اطلاعات کاربر

### پرسشگر
- `POST /api/surveyor/submit` - ثبت نظرسنجی
- `GET /api/surveyor/my-surveys` - دریافت نظرسنجی‌های کاربر
- `POST /api/surveyor/experience` - ثبت تجربه
- `GET /api/surveyor/experiences` - دریافت تجربیات
- `GET /api/surveyor/stats` - دریافت آمار کاربر

### مدیریت
- `GET /api/admin/users` - دریافت همه کاربران
- `GET /api/admin/surveys` - دریافت همه نظرسنجی‌ها
- `PUT /api/admin/survey/:id/status` - تغییر وضعیت نظرسنجی
- `POST /api/admin/alert` - ایجاد ابلاغیه
- `GET /api/admin/alerts` - دریافت ابلاغیه‌ها
- `GET /api/admin/stats` - دریافت آمار کلی

### داده‌ها
- `GET /api/data/stats` - دریافت آمار عمومی
- `GET /api/data/nearby` - دریافت نظرسنجی‌های اطراف
- `GET /api/data/province/:province` - دریافت نظرسنجی‌های استان

### اخبار
- `GET /api/news` - دریافت همه اخبار
- `GET /api/news/category/:category` - دریافت اخبار بر اساس دسته‌بندی
- `GET /api/news/:id` - دریافت یک خبر

## 🗄️ ساختار دیتابیس

### User
- fullName: نام و نام خانوادگی
- nationalCode: کد ملی
- phone: شماره موبایل
- province: استان
- role: نقش کاربر (surveyor, admin, supervisor)
- rank: رتبه (junior, senior, expert)
- password: رمز عبور

### Survey
- surveyorId: شناسه پرسشگر
- location: موقعیت مکانی
- category: دسته‌بندی
- content: محتوا
- sentiment: احساس
- status: وضعیت

### Experience
- surveyorId: شناسه پرسشگر
- title: عنوان
- type: نوع (success, bitter)
- content: محتوا

### News
- title: عنوان
- content: محتوا
- category: دسته‌بندی
- priority: اولویت

### Alert
- title: عنوان
- content: محتوا
- targetProvinces: استان‌های هدف
- priority: اولویت

## 🔧 تنظیمات

### بکند
- پورت: 5000 (قابل تغییر در فایل .env)
- دیتابیس: MongoDB
- احراز هویت: JWT

### موبایل
- پلتفرم: React Native
- ناوبری: React Navigation
- درخواست‌ها: Axios
- نقشه: React Native Maps

## 📝 ویژگی‌ها

### بکند
- ✅ احراز هویت JWT
- ✅ WebSocket برای به‌روزرسانی‌های زنده
- ✅ درخواست‌های جغرافیایی
- ✅ مدیریت نقش‌های کاربری
- ✅ محدودیت نرخ درخواست

### موبایل
- ✅ ثبت نظرسنجی میدانی
- ✅ دریافت موقعیت مکانی GPS
- ✅ ثبت تجربه‌های پرسشگر
- ✅ آموزش و مدرسه پایش
- ✅ پنل مدیریت
- ✅ اعلان‌های زنده

## 🛡️ امنیت

- رمزنگاری رمز عبور با bcrypt
- توکن JWT برای احراز هویت
- محدودیت نرخ درخواست
- اعتبارسنجی ورودی‌ها

## 📞 پشتیبانی

برای سوالات و مشکلات، با تیم پشتیبانی تماس بگیرید.

## 📄 مجوز

این پروژه متعلق به ستاد هم‌صدا است.
