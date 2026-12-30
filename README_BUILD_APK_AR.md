# كيف تحصل على حزمة APK مجانية 100% تحفظ ملفات `.bin` فعلياً في مجلد Download

توجد طريقتان مجانيتان بالكامل دون دفع أي رصيد أو بطاقة بنكية:

---

## الطريقة الأولى (الأسهل بدون برمجة — Netlify Drop + PWABuilder)
1. فك ضغط ملف `gx6605s-full-project.zip`.
2. افتح موقع **https://app.netlify.com/drop** (مجاني بدون بطاقة).
3. اسحب المجلد `export/pwa-deploy` وأفلته في الصفحة — خلال ثوانٍ سيعطيك رابط HTTPS مجاني دائم مثل `https://xxx.netlify.app`.
4. افتح **https://www.pwabuilder.com** وضع الرابط الجديد فيه، ثم اضغط **Start** ← **Package for Stores** ← **Android** ← **Generate Package**.
5. حمّل ملف **`.apk`** وثبّته على هاتفك — سيستخدم Chrome الحقيقي ويحفظ جميع ملفات `.bin` و`qv.cfg` مباشرة في مجلد `Download`.

---

## الطريقة الثانية (APK أوفلاين 100% يشتغل بدون إنترنت — عبر GitHub Actions مجاناً)
هذا المجلد `android-template/` يحتوي على مشروع أندرويد أصلي كامل مزوّد بجسر حفظ فعلي (`Android.saveBase64File`) يكتب الملفات المحولة مباشرة إلى مجلد **`Download`** عبر `MediaStore.Downloads`:

1. أنشئ حساباً مجانياً في **github.com** وأنشئ مستودعاً جديداً (New Repository).
2. ارفع محتويات المجلد `android-template/` (بما في ذلك المجلد المخفي `.github/workflows/build-apk.yml`).
3. ادخل إلى تبويب **Actions** في المستودع واضغط **Build GX6605S APK (Free)** ← **Run workflow**.
4. بعد نحو 3 دقائق، اضغط على اسم العملية المكتملة ثم حمّل **`GX6605S-Converter-APK`** لتحصل على ملف `app-debug.apk` جاهز للتثبيت والعمل أوفلاين بالكامل وحفظ ملفات `.bin` في ذاكرة الهاتف!

> ملاحظة: إذا كان لديك كمبيوتر، يمكنك أيضاً فتح مجلد `android-template/` مباشرة داخل **Android Studio** المجاني والضغط على **Build → Build APK(s)**.
