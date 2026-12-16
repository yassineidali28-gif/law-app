طريقة الحصول على ملف APK (بدون تثبيت أي برنامج):
1) أنشئ حساباً مجانياً في github.com
2) اضغط New repository، سمّه مثلاً law-app، ثم اضغط Create.
3) اضغط "uploading an existing file" وارفع كل محتويات هذا المجلد (بما فيها المجلد المخفي .github).
   إن لم يظهر .github عندك، اختر Add file > Create new file واكتب المسار
   .github/workflows/build-apk.yml والصق فيه محتوى الملف الموجود في هذا المجلد.
4) افتح تبويب Actions وانتظر نحو 5 دقائق حتى يكتمل البناء.
5) افتح آخر تشغيل ناجح وحمّل dafter-almalafat-apk من قسم Artifacts. فكّ الضغط ستجد app-debug.apk.
6) انقله للهاتف وثبّته (فعّل "السماح بالتثبيت من مصادر غير معروفة").
