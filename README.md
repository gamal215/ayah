# آية — فيديو قرآني رأسي من المتصفح

أداة مجانية تطلع فيديو رأسي 1080×1920 لآية قرآنية، جاهز للنشر، من غير مونتاج ومن غير سيرفر.
تختار السورة والآية والخلفية والقارئ والمدة، والأداة ترسم النص على الصورة وتسجّل الفيديو والصوت
جوه المتصفح نفسه (Canvas + MediaRecorder). مفيش تسجيل دخول، مفيش اشتراك، مفيش أي مفتاح مدفوع.

الرابط: https://gamal215.github.io/ayah/

## الشرطين الأساسيين

**1) النص القرآني من مصدر موثّق ومستخدم حرفيًا.**

- المصدر: [مشروع تنزيل (Tanzil Project)](https://tanzil.net/download/) — نص عثماني، الإصدار 1.1 (فبراير 2021)،
  الملف: `quran-uthmani` بصيغة `txt-2`، من رابط التحميل المباشر:
  `https://tanzil.net/pub/download/index.php?quranType=uthmani&outType=txt-2&agree=true`
- الملف الأصلي محفوظ في الريبو باسم `tanzil-uthmani-raw.txt`، والـ SHA-256 بتاعه:
  `bf4f57b968d03f4131c070b1e285da9be0e0a108a21c910e872801ca273312c8`
- `quran-text.json` مبني من الملف ده مباشرة (سكربت التحويل بسيط: كل سطر `سورة|آية|نص` بيتحوّل لمصفوفة)،
  وعدد الآيات 6236. **مفيش أي حرف واحد مكتوب أو مولَّد بالذكاء الاصطناعي.**
- أسماء السور وعدد الآيات: [Tanzil Quran Metadata v1.0](https://tanzil.net/res/text/metadata/quran-data.js) (CC BY 3.0).
- ترخيص النص: النسخ والتوزيع الحرفي مسموح، وتغيير النص ممنوع، مع ذكر المصدر ورابط tanzil.net —
  وده مكتوب جوه `index.html` وفي تعليق على الصفحة وفي فوتر الصفحة والفيديو نفسه.

**2) التلاوة قارئ حقيقي معروف، واسمه مكتوب على الفيديو.**

- التلاوات من [EveryAyah](https://everyayah.com/) — ملفات mp3 لكل آية على حدة، والموقع بيدعم CORS
  فالمتصفح يقدر يقراها ويسجّلها.
- القراء المتاحين في الأداة: مشاري راشد العفاسي، عبد الباسط عبد الصمد (مرتل)، محمود خليل الحصري،
  محمد صديق المنشاوي (مرتل)، ماهر المعيقلي، أبو بكر الشاطري، عبد الرحمن السديس، سعود الشريم،
  محمد أيوب، علي الحذيفي، ياسر الدوسري، ناصر القطامي.
- اسم القارئ بيظهر على الفيديو نفسه مع مصدره، ومفيش أي صوت مصطنع أو مولَّد.
- خيار «بدون صوت (صامت)» موجود لمن لا يريد تلاوة.

## الخلفيات

كلها صور CC0 (بدون شرط إسناد، والاستخدام التجاري مسموح) من
[WordPress Photo Directory](https://wordpress.org/photos/)، مقصوصة 1080×1920:

| الملف | التصوير | الرابط |
|---|---|---|
| `background-1.jpg` | sujal2003 | https://wordpress.org/photos/photo/9066a3bafb/ |
| `background-2.jpg` | pbonahora | https://wordpress.org/photos/photo/873693cf87/ |
| `background-3.jpg` | Anushila Basnet | https://wordpress.org/photos/photo/3596a7eaf0/ |
| `background-4.jpg` | Pablo Barquero Alvarado | https://wordpress.org/photos/photo/89069e518c/ |
| `background-5.jpg` | David Fallas | https://wordpress.org/photos/photo/2676a624d6/ |
| `background-6.jpg` | Fabián Araya Marchena | https://wordpress.org/photos/photo/72269e3b83/ |

## الخط

[Amiri Quran](https://fonts.google.com/specimen/Amiri+Quran) — رخصة SIL Open Font License 1.1،
نسخة woff2 محفوظة بجوار الصفحة (عربي + لاتيني) عشان الأداة تشتغل بدون إنترنت خارجي للخط.

## إزاي بتشتغل

1. `fetch` لملف `quran-text.json` (النص) وملف التلاوة mp3 من EveryAyah.
2. `decodeAudioData` لتحويل التلاوة لـ AudioBuffer.
3. رسم الخلفية والنص على كانفس 1080×1920 (طبقتين: خلفية + نص، عشان الحركة تكون خفيفة على الموبايل).
4. `canvas.captureStream(30)` + `MediaStreamAudioDestinationNode` = مسار واحد، و`MediaRecorder`
   بيسجّل الفيديو والصوت في الوقت الحقيقي.
5. المدة = مقدمة ثانية + طول التلاوة + خاتمة 1.4 ثانية، أو المدة المختارة لو أطول.

الصيغة: MP4 (H.264/AAC) لو المتصفح بيدعمها، وإلا WebM (VP9/Opus). كروم على أندرويد بيسجل MP4
في الغالب؛ كروم على الكمبيوتر بينزل WebM.

## حدود معروفة

- التسجيل في الوقت الحقيقي: فيديو 30 ثانية بياخد 30 ثانية، ولازم الشاشة تفضل مفتوحة.
- على موبايلات ضعيفة زي Realme C33 ممكن تستخدم جودة 720×1280 لو 1080 بطيء.
- الآية الواحدة بس (مش نطاق آيات)، ومفيش تحميل لكل السورة.
- التلاوة محتاجة إنترنت وقت التسجيل (النص نفسه محفوظ جوه الموقع).

## تشغيل محلي

```bash
python3 -m http.server 8000
# افتح http://localhost:8000
```

محتاج سيرفر محلي بسيط لأن `fetch` مش بيشتغل مع `file://`.

## الملفات

```
index.html              الأداة كلها (HTML + CSS + JS)
quran.json              النص العثماني + أسماء السور (مبني من ملف تنزيل)
quran-uthmani-raw.txt   الملف الأصلي كما نُزّل (مرجع للتحقق)
amiri-quran-arabic.woff2  خط Amiri Quran (عربي)
amiri-quran-latin.woff2   خط Amiri Quran (لاتيني/أرقام)
background-1..6.jpg      ست خلفيات 1080×1920
test/                   سكربتات اختبار محلية (كروم بلا واجهة) لإنتاج فيديو عيّنة وسكرين شوت
```
