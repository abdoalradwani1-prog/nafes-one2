# تسجيل مسابقة نافس ONE

## 1) Firebase (مجاني)
1. console.firebase.google.com ← إنشاء مشروع ← Add app (Web) ← انسخ الإعدادات إلى `firebase-config.js`.
2. Build ← Firestore Database ← Create (production mode) ← تبويب Rules ← الصق محتوى `firestore.rules` ← Publish.
3. Build ← Authentication ← Sign-in method ← فعّل Email/Password.
4. Authentication ← Users ← Add user: البريد `teacher@nafes-one.app` وكلمة المرور `NafesONE-8986`.
5. Authentication ← Settings ← Authorized domains ← أضف `USERNAME.github.io`.

## 2) GitHub Pages
1. أنشئ مستودعًا جديدًا ثم ارفع كل الملفات (Add file ← Upload files).
2. Settings ← Pages ← Deploy from a branch ← main / root ← Save.
3. رابط الطلاب: `https://USERNAME.github.io/REPO/`
4. رابط المعلم: `https://USERNAME.github.io/REPO/teacher.html`
