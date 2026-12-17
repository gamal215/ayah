# آية سكينة — فيديو قرآني رأسي من المتصفح

أداة مجانية تطلع فيديو رأسي 1080×1920 لآية قرآنية، جاهز للنشر، من غير مونتاج ومن غير سيرفر.
تختار السورة والآية والخلفية والقارئ والمدة، والأداة ترسم النص على الصورة وتسجّل الفيديو والصوت
جوه المتصفح نفسه (Canvas + MediaRecorder). مفيش تسجيل دخول، مفيش اشتراك، مفيش أي مفتاح مدفوع.

الرابط: https://gamal215.github.io/ayah/
صفحة المصادر: https://gamal215.github.io/ayah/about.html

## الشرطين الأساسيين

**1) النص القرآني من مصدر موثّق ومستخدم حرفيًا.**

- المصدر: [مشروع تنزيل (Tanzil Project)](https://tanzil.net/download/) — نص عثماني، الإصدار 1.1 (فبراير 2021)،
  الملف: `quran-uthmani` بصيغة `txt-2`، من رابط التحميل المباشر:
  `https://tanzil.net/pub/download/index.php?quranType=uthmani&outType=txt-2&agree=true`
- الملف الأصلي محفوظ في الريبو باسم `tanzil-uthmani-raw.txt`، والـ SHA-256 بتاعه:
  `bf4f57b968d03f4131c070b1e285da9be0e0a108a21c910e872801ca273312c8`
- `quran-text.json` مبني من الملف ده مباشرة (كل سطر `سورة|آية|نص` بيتحوّل لمصفوفة)، وعدد الآيات 6236.
  **مفيش أي حرف واحد مكتوب أو مولَّد بالذكاء الاصطناعي.**
- أسماء السور وعدد الآيات: [Tanzil Quran Metadata v1.0](https://tanzil.net/res/text/metadata/quran-data.js) (CC BY 3.0).
- ترخيص النص: النسخ والتوزيع الحرفي مسموح، وتغيير النص ممنوع، مع ذكر المصدر ورابط tanzil.net.
  الإسناد مكتوب جوه `index.html` وفي `about.html` وفي وصف الفيديو اللي بيتنسخ من الأداة وفي اسم الملف —
  **ومش على كادر الفيديو** (الكادر فيه اسم القارئ بس).

**2) التلاوة قارئ حقيقي معروف، واسمه مكتوب على الفيديو.**

- التلاوات من [EveryAyah](https://everyayah.com/) — ملفات mp3 لكل آية على حدة، والموقع بيدعم CORS
  فالمتصفح يقدر يقراها ويسجّلها. مفيش أي صوت مصطنع أو مولَّد.
- التسجيلات القديمة النادرة متقدّمة في القايمة:

| القارئ | مجلد EveryAyah | ملاحظة |
|---|---|---|
| مصطفى إسماعيل | `Mustafa_Ismail_48kbps` | تسجيل قديم |
| عبد الباسط عبد الصمد | `Abdul_Basit_Mujawwad_128kbps` | مجوّد قديم |
| محمد صديق المنشاوي | `Minshawy_Mujawwad_192kbps` | مجوّد قديم |
| محمود خليل الحصري | `Husary_Mujawwad_64kbps` | مجوّد قديم |
| محمود علي البنّا | `mahmoud_ali_al_banna_32kbps` | تسجيل قديم |
| محمد محمود الطبلاوي | `Mohammad_al_Tablaway_128kbps` | — |
| عبد الباسط عبد الصمد | `Abdul_Basit_Murattal_192kbps` | مرتل |
| محمد صديق المنشاوي | `Minshawy_Murattal_128kbps` | مرتل |
| محمود خليل الحصري | `Husary_128kbps` | مرتل |
| مشاري راشد العفاسي | `Alafasy_128kbps` | — |
| ماهر المعيقلي | `MaherAlMuaiqly128kbps` | — |
| أبو بكر الشاطري | `Abu_Bakr_Ash-Shaatree_128kbps` | — |
| عبد الرحمن السديس | `Abdurrahmaan_As-Sudais_192kbps` | — |
| سعود الشريم | `Saood_ash-Shuraym_128kbps` | — |
| محمد أيوب | `Muhammad_Ayyoub_128kbps` | — |
| علي الحذيفي | `Hudhaify_128kbps` | — |
| ياسر الدوسري | `Yasser_Ad-Dussary_128kbps` | — |
| ناصر القطامي | `Nasser_Alqatami_128kbps` | — |

- خيار «بدون صوت (صامت)» موجود لمن لا يريد تلاوة.

### حالة الترخيص (مهمة)

- EveryAyah مفيش عنده صفحة شروط استخدام صريحة؛ هو مستودع مجاني قديم لتسجيلات القراء مقسّمة لكل آية،
  والتسجيلات نفسها لتلاوات إذاعية/مسجّلة لأصحابها. الأداة بتكتب اسم القارئ على الفيديو، وبتذكر المصدر
  في الوصف واسم الملف وصفحة المصادر — وده أقصى إسناد ممكن من غير عقد ترخيص رسمي.
- محمد رفعت، الشحات أنور، وكامل يوسف البهتيمي **مش متاحين** على EveryAyah ولا على أي مصدر
  per-ayah تاني قدرت أتحقق منه؛ الموجود لهم على أرشيف الإنترنت تسجيلات سور كاملة مش لكل آية،
  ومحتاجة قص وتوقيتات — عشان كده مش مضافين.

## الخلفيات

كلها صور CC0 (بدون شرط إسناد، والاستخدام التجاري مسموح)، مقصوصة 1080×1920:

| الملف | الوصف | المصدر |
|---|---|---|
| `background-1.jpg` | ليل ونجوم | WordPress Photo Directory — sujal2003 |
| `background-2.jpg` | غروب على البحر | WordPress Photo Directory — pbonahora |
| `background-3.jpg` | كثبان رملية | WordPress Photo Directory — Anushila Basnet |
| `background-4.jpg` | غابة في الضباب | WordPress Photo Directory — Pablo Barquero Alvarado |
| `background-5.jpg` | بحيرة وثلوج | WordPress Photo Directory — David Fallas |
| `background-6.jpg` | محيط عند الغروب | WordPress Photo Directory — Fabián Araya Marchena |
| `background-7.jpg` | سحاب | WordPress Photo Directory |
| `background-8.jpg` | مسجد ومئذنة | Wikimedia Commons (CC0) — Suleiman Mosque, Rhodes |
| `background-9.jpg` | نخل عند المغرب | WordPress Photo Directory |
| `background-10.jpg` | قمم جبال | WordPress Photo Directory |
| `background-11.jpg` | مطر على زجاج | WordPress Photo Directory |
| `background-12.jpg` | موج البحر | WordPress Photo Directory |
| `background-13.jpg` | نور من شباك | StockSnap (CC0) |

كل خلفية اتفحصت بصريًا مع أطول آية (البقرة 255): الستارة اللي وراء النص بتتظبط تلقائيًا حسب إضاءة
الصورة (تعتيم عام + تدرّج + ستارة دائرية)، وأي خلفية تطلع النص مش مقروء بتتشال.

## الخط

[Amiri Quran](https://fonts.google.com/specimen/Amiri+Quran) — رخصة SIL Open Font License 1.1،
نسخة woff2 محفوظة بجوار الصفحة (`amiri-quran-arabic.woff2` و `amiri-quran-latin.woff2`)
عشان الأداة تشتغل بدون إنترنت خارجي للخط.

## إزاي بتشتغل

1. `fetch` لملف `quran-text.json` (النص) وملف التلاوة mp3 من EveryAyah.
2. `decodeAudioData` لتحويل التلاوة لـ AudioBuffer.
3. رسم الخلفية والنص على كانفس 1080×1920 (طبقتين: خلفية + نص، عشان الحركة تكون خفيفة على الموبايل).
4. `canvas.captureStream(30)` + `MediaStreamAudioDestinationNode` = مسار واحد، و`MediaRecorder`
   بيسجّل الفيديو والصوت في الوقت الحقيقي.
5. المدة = مقدمة ثانية + طول التلاوة + خاتمة 1.4 ثانية، أو المدة المختارة لو أطول.
6. بعد التسجيل بيطلع: ملف الفيديو + وصف جاهز للنسخ (فيه اسم السورة والآية والقارئ والمصادر) + اسم ملف
   فيه الإسناد، مثال: `ayah-13-28-ar-rad-alafasy-everyayah-tanzil.mp4`.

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
index.html               الأداة كلها (HTML + CSS + JS)
about.html               صفحة المصادر والإسناد
quran-text.json          النص العثماني (مبني من ملف تنزيل)
tanzil-uthmani-raw.txt   الملف الأصلي كما نُزّل (مرجع للتحقق)
amiri-quran-arabic.woff2  خط Amiri Quran (عربي)
amiri-quran-latin.woff2   خط Amiri Quran (لاتيني/أرقام)
background-1..13.jpg     ثلاثاشر خلفية 1080×1920
test/                    سكربتات اختبار محلية (كروم بلا واجهة) لإنتاج فيديو عيّنة وسكرين شوت
```
