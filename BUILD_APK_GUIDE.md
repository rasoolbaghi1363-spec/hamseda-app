# راهنمای ساخت APK اندروید برای هم‌صدا

## پیش‌نیازهای نصب

### ۱. نصب Java JDK
- دانلود و نصب JDK 11 یا بالاتر از: https://www.oracle.com/java/technologies/downloads/
- تنظیم متغیر محیطی JAVA_HOME

### ۲. نصب Android Studio
- دانلود از: https://developer.android.com/studio
- نصب و اجرای Android Studio
- نصب Android SDK (API 33 یا بالاتر)
- نصب Android SDK Build-Tools
- نصب Android SDK Platform-Tools

### ۳. تنظیم متغیرهای محیطی
```
ANDROID_HOME=C:\Users\YOUR_USERNAME\AppData\Local\Android\Sdk
JAVA_HOME=C:\Program Files\Java\jdk-11.x.x
```

## مراحل ساخت APK

### مرحله ۱: نصب وابستگی‌های React Native
```bash
cd C:\Users\USer\CascadeProjects\hamseda-app\mobile
npm install
```

### مرحله ۲: نصب وابستگی‌های اندروید
```bash
cd android
gradlew assembleRelease
```

### مرحله ۳: ساخت APK Release
```bash
cd android
.\gradlew assembleRelease
```

### مرحله ۴: امضای APK (اختیاری اما توصیه شده)
برای امضای APK با کلید خودتان:

1. تولید کلید:
```bash
keytool -genkey -v -keystore hamseda-release.keystore -alias hamseda-key-alias -keyalg RSA -keysize 2048 -validity 10000
```

2. تنظیم در `android/app/build.gradle`:
```gradle
android {
    ...
    signingConfigs {
        release {
            storeFile file("hamseda-release.keystore")
            storePassword "YOUR_PASSWORD"
            keyAlias "hamseda-key-alias"
            keyPassword "YOUR_PASSWORD"
        }
    }
    buildTypes {
        release {
            ...
            signingConfig signingConfigs.release
        }
    }
}
```

### مرحله ۵: ساخت نهایی
```bash
cd android
.\gradlew assembleRelease
```

APK در مسیر زیر قرار می‌گیرد:
```
android/app/build/outputs/apk/release/app-release.apk
```

## راهنمای سریع (اگر ابزارها نصب هستند)

```bash
cd C:\Users\USer\CascadeProjects\hamseda-app\mobile
npm install
cd android
.\gradlew assembleRelease
```

## اگر ابزارها نصب نیستند

### گزینه ۱: استفاده از Expo (ساده‌تر)
```bash
npx create-expo-app hamseda-expo
cd hamseda-expo
npm install
npx expo build:android
```

### گزینه ۲: استفاده از سرویس‌های آنلاین
- https://appcenter.ms
- https://circleci.com
- https://bitrise.io

## عیب‌یابی

### خطای "gradlew not found"
```bash
cd android
gradlew.bat assembleRelease
```

### خطای SDK not found
متغیر ANDROID_HOME را بررسی کنید.

### خطای Java not found
متغیر JAVA_HOME را بررسی کنید.

## پشتیبانی
برای مشکلات بیشتر، مستندات React Native را بررسی کنید:
https://reactnative.dev/docs/environment-setup
