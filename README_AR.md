# مشروع أندرويد: أورادي اليومية (Capacitor + PWA)

هذا المشروع جاهز ونظيف وقابل للتطوير والرفع على Google Play، ويحتوي على أحدث نسخة من تطبيقك (`www/index.html`) مع إعدادات العمل دون إنترنت (`manifest.json` و `sw.js`).

---

## الطريقة 1: توليد ملف APK سحابياً بدون تثبيت Android Studio (GitHub Actions)

1. أنشئ مستودعاً (Repository) جديداً على GitHub.
2. ارفع جميع ملفات هذا المجلد (بما فيها مجلد `.github/workflows/build-apk.yml`).
3. ادخل إلى تبويب **Actions** في المستودع.
4. انتظر انتهاء مهمة **Build Android APK** (حوالي 3-5 دقائق).
5. حمّل ملف الـ APK الجاهز من قسم **Artifacts** باسم `awrad-daily-debug-apk`.

---

## الطريقة 2: بناء APK أو AAB محلياً باستخدام Android Studio

تأكد من تثبيت **Node.js** و **Android Studio**، ثم نفّذ داخل مجلد المشروع:

```bash
npm install
npx cap add android
npx cap sync android
npx cap open android
```

بعد فتح المشروع في **Android Studio**:
- **لإصدار APK للتجربة:** `Build → Build Bundle(s) / APK(s) → Build APK(s)`
- **لإصدار AAB موقّع للرفع على Google Play:** `Build → Generate Signed Bundle / APK → Android App Bundle`

---

## التطوير والتعديل مستقبلاً

- أي تعديل تقوم به داخل `www/index.html` نفّذ بعده:
  ```bash
  npx cap sync android
  ```
- يمكنك تغيير اسم التطبيق أو معرّف الحزمة (`appId`) من ملف `capacitor.config.json`.
