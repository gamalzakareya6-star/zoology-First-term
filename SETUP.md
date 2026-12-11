# إعداد تسجيل الدخول (Firebase) ونشر الموقع على Vercel

## 1) Firebase
1. في Firebase Console أنشئ مشروعًا، ثم Add app > Web، وانسخ كائن الإعدادات (firebaseConfig).
2. Build > Authentication > Get started > فعّل Email/Password.
3. Build > Firestore Database > Create database (production mode).
4. من تبويب Rules الصق محتوى ملف firestore.rules واضغط Publish.
5. Authentication > Settings > Authorized domains: أضف دومين Vercel (مثل your-site.vercel.app).

## 2) ربط الإعدادات بالموقع
افتح ملف firebase-config.js واستبدل السطر window.FIREBASE_CONFIG = null; بالإعدادات:

window.FIREBASE_CONFIG = { apiKey: "...", authDomain: "...", projectId: "...", storageBucket: "...", messagingSenderId: "...", appId: "..." };

(مفتاح apiKey في الويب ليس سريًا، والحماية تأتي من القواعد في firestore.rules.)

## 3) Vercel
ارفع المجلد كاملًا (vercel.com/new أو vercel --prod). الموقع ثابت ولا يحتاج Build.

## ملاحظات
- الرقم القومي يُحفظ في Firestore داخل users/{uid} ويُستخدم أيضًا في ids/{الرقم}. من يعرف رقمًا قوميًا معينًا يستطيع معرفة هل هو مسجل وما البريد المرتبط به، لأن الدخول بالرقم القومي يحتاج البحث عن البريد قبل تسجيل الدخول. إذا أردت منع ذلك فالحل دالة Cloud Function تتولى البحث (تحتاج خطة Blaze).
- كلمات المرور تُدار بالكامل من Firebase Auth ولا تُحفظ في الموقع.
