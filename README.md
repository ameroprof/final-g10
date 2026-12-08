# الاختبار النهائي – المهارات الرقمية – العاشر الأساسي
مدرسة ذكور وادي السير الإعدادية – UNRWA | معلم المادة وتصميم وإعداد: عامر كراجه
علامة الاختبار 40: 6 اختيار من متعدد (18) + 4 صح/خطأ (8) + عملي HTML5 (14). خمسة نماذج متكافئة تُخصَّص حسب الرقم المدرسي.

## الملفات
`index.html` · `css/style.css` · `js/config.js` (الإعدادات) · `js/bank.js` (الأسئلة والتصحيح) · `js/store.js` · `js/app.js` · `functions/` (Cloud Functions) · `firestore.rules` · `firebase.json`

## 1) التجربة محلياً (بدون Firebase)
افتح `index.html` (أو انشره). عندما تكون `apiKey` فارغة يعمل الوضع التجريبي ويحفظ في المتصفح فقط. كلمة سر المعلم التجريبية في `js/config.js`.

## 2) الربط الفعلي مع Firebase
1. أنشئ مشروعاً في console.firebase.google.com (خطة Blaze مطلوبة لـ Cloud Functions؛ الاستهلاك المدرسي صغير جداً).
2. **Authentication** ← Sign-in method ← فعّل **Anonymous**.
3. **Firestore Database** ← أنشئ قاعدة (production mode).
4. **Project settings ← Your apps ← Web** وانسخ الإعدادات إلى `firebase` في `js/config.js`.
5. غيّر كلمة سر المعلم في `functions/.env` (`TEACHER_PIN`). هذا الملف لا يُرفع إلى GitHub (مذكور في `.gitignore`). لا تعتمد على `demoTeacherPin` في الوضع الفعلي.
6. من الطرفية:
```
npm i -g firebase-tools && firebase login
firebase use --add            # اختر مشروعك
cd functions && npm i && cd ..
firebase deploy --only functions,firestore:rules
```
7. في Firebase Console ← Authentication ← Settings ← **Authorized domains** أضف `اسم_المستخدم.github.io`.
8. إن ظهر خطأ توقيع التوكن عند دخول المعلم: امنح حساب خدمة الدوال دور **Service Account Token Creator** من IAM.

### قائمة الطلبة (اختيارية)
أضف في Firestore مستندات `students/{الرقم المدرسي}` بالحقول `name` و`pin`. إذا وُجد المستند يُفحص الرمز. لإلزام الطلبة بالتسجيل غيّر `REQUIRE_ROSTER=true` في `functions/.env`.

## 3) النشر على GitHub Pages
ارفع كل الملفات إلى مستودع ← Settings ← Pages ← Deploy from branch ← `main` / root.
**تنبيه:** في مستودع عام، يظهر `demoTeacherPin` لكل من يفتح `config.js`؛ بدّله أو احذفه قبل الاستخدام الفعلي.

## ما يُنفَّذ في الخادم (وضع Firebase)
- `startAttempt`: يتحقق من الطالب ويمنع التكرار ويبني النموذج ويرسل الأسئلة **بدون الإجابات الصحيحة**.
- `submitExam`: يصحح ويحسب العلامة ويحفظ النتيجة (ويرفض بعد انتهاء الوقت).
- `teacherLogin`: يفحص كلمة السر في الخادم مع تحديد المحاولات، ثم يمنح المعلم صلاحية قراءة النتائج.
- القواعد: الطلبة لا يقرؤون النتائج ولا يكتبون فيها؛ المعلم وحده يقرأ ويحذف.

## بعد تعديل الأسئلة
عدّل `js/bank.js` ثم انسخه فوق `functions/bank.js` (`cp js/bank.js functions/bank.js`) وأعد نشر الدوال.
