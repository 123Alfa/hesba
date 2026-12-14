# حِسبة

تطبيق عربي لإدارة القبض والصرف والديون.

## تشغيل محلي
1. ثبّت Node.js 20 أو أحدث.
2. نفّذ `npm install`.
3. نفّذ `npx cap add android`.
4. نفّذ `npx cap sync android`.
5. افتح مجلد `android` في Android Studio أو نفّذ `cd android && ./gradlew assembleDebug`.

## إنشاء APK من GitHub
ارفع المشروع إلى مستودع GitHub على الفرع `main`. من تبويب Actions شغّل workflow باسم **Build Hesba Android APK**. بعد انتهاء البناء نزّل ملف APK من Artifacts.

> النسخة الحالية تستخدم التخزين المحلي في المتصفح/التطبيق. خذ نسخة احتياطية بانتظام، ولا تحذف بيانات التطبيق قبل تصديرها.
