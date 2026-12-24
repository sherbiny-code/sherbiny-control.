# Sherbiny Control
- `index.html`: موقع تسجيل حساب/دخول/استعادة كلمة المرور باستخدام Firebase Authentication.
- لوحة وقت ومؤقت.
- حالة الإشراف محاكاة داخل الموقع فقط، ولا تغيّر الرقابة الأبوية الحقيقية أو ترسل حالة مضللة.
- أنشطة الجدول محفوظة محليًا في المتصفح في هذه النسخة، وليست متزامنة بين الأجهزة.

## النشر
ارفع `index.html` إلى جذر مستودع `sherbiny-control` ثم Settings > Pages > Deploy from a branch > main > /(root) > Save.

## إعداد Firebase
بعد ظهور رابط GitHub Pages، افتح Firebase Console > Authentication > Settings > Authorized domains وأضف نطاق GitHub Pages، مثل `USERNAME.github.io`. تأكد أن Email/Password مفعّل.
