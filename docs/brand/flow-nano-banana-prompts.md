# برومبتات Google Flow (Nano Banana / Pro) وتقييم الصور — الهوية الفاتحة `v2.0 Light`

تاريخ الإصدار: `[2026-12-28]` *(الإصدار `2.0 — Light & Airy Modern Luxury`)*  
النطاق الجغرافي الأساسي: **الجمهورية اليمنية — مديرية الخبت، محافظة المحويت**  
المراجع: [brand-identity.md (v2.0)](brand-identity.md) · [`soap-prompt-final.txt`] · [`asala-al-jabal-poster.jpg`](../../assets/references/asala-al-jabal-poster.jpg) *(للشكل فقط — لا يُمرَّر كمرجع ألوان داكنة!)*

> [!IMPORTANT]
> **تصريح شفافية دقيق حول أداة التوليد والحصة (`Quota`):**
> - لا يتوفر اتصال **Google Flow MCP** في هذه البيئة؛ لذا استُخدمت أداة **`generate_image` المدمجة في Antigravity** (وليست من Google Flow).
> - في موجة **`v2.0` الفاتحة (`assets/brand/generated/light/`)**، اكتمل توليد **4 صور أساسية** بنجاح باهر (`logo-seal-light`, `hero-four-soaps-light`, `packaging-quad-box-light`, `yemen-khabt-craft-light`)، ثم **توقّف توليد الصور الأربع المنفردة (`P3–P6`) بسبب بلوغ حد حصة النموذج (`Quota exceeded for model gemini-nano-banana-3: retry after ~4h51m`)**.
> - **البرومبتات الأربع المنفردة (`P3–P6`) + برومبت السوشيال (`P9`) جاهزة بالكامل أدناه للنسخ المباشر في Google Flow** (أو لتشغيلها بعد تجدّد الحصة). لم يتم اختلاق أي صورة غير مولّدة.
> - **أرشيف الصور القاتمة السابقة (`v1.2`)** محفوظ دون حذف في [`assets/brand/generated/`](../../assets/brand/generated/) وموسوم كـ **`Superseded by v2.0 Light`**.

---

## 1. لوحة الألوان وأسلوب التصوير الموحّد (`v2.0 Light & Airy`)

| الدور | الاسم | الكود (`HEX`) | النسبة |
| :--- | :--- | :---: | :---: |
| خلفية رئيسية | الأبيض العاجي النقي (`Pure Ivory White`) | **`#FDFBF7`** | **`70%`** *(مجمعة)* |
| خلفية مساندة | الكريمي الدافئ (`Warm Alabaster Cream`) | **`#F6F2EA`** | ضمن `70%` |
| حدود / حشوة | الرملي الفاتح الناعم (`Soft Linen Sand`) | **`#EAE3D5`** | ضمن `70%` |
| أساسي للهوية | الأخضر المريمي الفاتح (`Light Sage Olive`) | **`#8FA382`** | **`20%`** *(مجمعة)* |
| ثانوي فاخر | الذهبي الشمبين الفاتح (`Light Champagne Gold`) | **`#D6BE8A`** / `#E8D8B5` | ضمن `20%` |
| نص أساسي | رمادي-أخضر غامق (`Deep Sage Charcoal`) | **`#2F3A32`** *(تباين `11.47:1`)* | **`10%`** *(مجمعة)* |
| نص ثانوي | رمادي-أخضر متوسط (`Muted Sage Gray`) | **`#556258`** *(تباين `6.21:1`)* | ضمن `10%` |
| **السدر** | أخضر مريمي فاتح منعش | **`#A9C2A0`** (`#EDF4EA`) | لمسة نوع |
| **الباباي** | خوخي / مشمشي فاتح | **`#F4B98C`** (`#FDF1E7`) | لمسة نوع |
| **لبان الذكر** | كهرماني / وردي ترابي فاتح | **`#DDA694`** (`#FAEEEA`) | لمسة نوع |
| **الكركم** | أصفر زبدي فاتح | **`#F2D583`** (`#FCF7E6`) | لمسة نوع |

- **أسلوب التصوير:** `High-Key Natural Daylight` — إضاءة نهارية طبيعية ناعمة وساطعة، ظلال خفيفة جدًا، مساحات بيضاء واسعة، حجر جيري عاجي وخشب فاتح وكتان كريمي، تكوين `Minimal Modern Luxury`.
- **قاعدة المنع الموحّدة في كل `Negative Prompt`:**  
  `dark background, moody, gloomy, dark brown, espresso, heavy shadows, vintage dark poster`

---

## 2. دليل اتساق Google Flow (`v2.0 Light`)

1. **ممنوع تمرير البوستر القاتم `asala-al-jabal-poster.jpg` كمرجع ألوان أو إضاءة**؛ لأن تمريره يسحب النموذج نحو التيراكوتا القاتم والإسبريسو!
2. استخدم **`assets/brand/generated/light/asala-logo-seal-light.jpg`** كمرجع للشعار، و**`assets/brand/generated/light/asala-hero-four-soaps-light.jpg`** كمرجع للإضاءة والباليت الفاتحة.
3. ثبّت في كل برومبت عبارة: `Pure Ivory White #FDFBF7, Warm Alabaster Cream #F6F2EA, high-key soft morning daylight, feather-soft shadows, minimal modern luxury`.
4. **تنبيه النصوص العربية:** افحص كل حرف عربي وتأكد من خلوّ الصور من أي سنة تأسيس غير مؤكدة (`EST. 2024`) أو نص صغير مشوّه؛ وأضف النصوص الدقيقة (`INCI`، الوزن، الدفعة، التاريخ، السعر) بخط **`Cairo`** داخل ملفات **`SVG` حقيقية**.

---

## 3. البرومبتات التسعة (`P1`–`P9`) المحدّثة باللوحة الفاتحة الحديثة

### (أ) شعار / ختم «أصالة الجبل» بنقش يمني — فاتح (`P1` — `1:1`)
- **الشرح العربي:** ختم دائري عصري فاتح بأخضر مريمي `#8FA382` وذهبي شمبين `#D6BE8A` ونص رمادي-أخضر غامق `#2F3A32` على عاجي `#FDFBF7`، **بدون `EST. 2024`**.
- **الحالة:** ✅ وُلّد بنجاح في [`asala-logo-seal-light.jpg`](../../assets/brand/generated/light/asala-logo-seal-light.jpg) *(استخدمه لتصميم `SVG` نهائي نظيف)*.
- **النص الحرفي المطلوب:** `أصالة الجبل` · `ASALAT AL-JABAL` · `AL-KHABT, AL-MAHWIT • YEMEN`.

```text
Modern minimalist luxury circular seal logo design for a Yemeni natural handmade soap brand from Al-Khabt mountains in Al-Mahwit, Yemen. Airy, light, refined contemporary aesthetic. Thin crisp circular emblem frame with subtle delicate geometric Yemeni architectural motif (inspired by traditional Yemeni qamariya and terraced mountain lines). Inside: sleek minimalist layered mountain peaks in Light Sage Olive #8FA382 and Light Champagne Gold #D6BE8A with two delicate botanical sidr leaves. Centered clean modern Arabic calligraphy reading exactly "أصالة الجبل" in Deep Sage Charcoal #2F3A32 above refined minimalist serif Latin text reading exactly "ASALAT AL-JABAL". Subtle small arc text around the ring reading "AL-KHABT, AL-MAHWIT • YEMEN". Do NOT include any founding year or EST. text. Strictly bright Pure Ivory White #FDFBF7 flat background with wide clean margins. High-key flat vector-like brand identity presentation, crisp sharp print-ready edges, no medical icons.
```
**Negative Prompt:**
```text
dark background, moody, gloomy, dark brown, espresso, heavy shadows, vintage dark poster, founding year, EST 2024, 3d bevel shadows, cluttered ornaments, broken Arabic letters, misspelled English, watermark, medical cross
```

---

### (ب) صورة بطلة (Hero) للأنواع الأربعة معًا — فاتحة (`P2` — `3:4`)
- **الشرح العربي:** لقطة Hero حديثة مشرقة بألوان الباستيل الأربع على حجر جيري عاجي وخشب فاتح مع مساحة بيضاء واسعة في الأعلى لإضافة شعار `SVG` لاحقًا.
- **الحالة:** ✅ وُلّدت بنجاح في [`asala-hero-four-soaps-light.jpg`](../../assets/brand/generated/light/asala-hero-four-soaps-light.jpg).
- **النص الحرفي المطلوب:** بدون نصوص مزدحمة داخل الصورة (تُضاف في الطبقة التصميمية بخط `Cairo`).

```text
High-key modern minimalist luxury editorial product photograph of four distinct natural handmade soap bars for Yemeni brand "أصالة الجبل | ASALAT AL-JABAL" from Al-Khabt, Al-Mahwit, Yemen. Bright airy sunlit studio composition with wide Pure Ivory White #FDFBF7 and Warm Alabaster Cream #F6F2EA negative space, soft diffused morning daylight, very gentle feather-soft shadows. Arranged gracefully in a tiered minimalist layout on pale honed ivory limestone blocks, light bleached oak wood plinth, and crisp draped cream linen fabric #F6F2EA with a few delicate sunlit leaf shadows and clean water droplets. The four pastel-refined bars, each embossed with a subtle minimalist mountain peak emblem: (1) Sidr Soap — fresh light sage green matte rectangular bar #A9C2A0 beside fresh pale green sidr leaves and a ceramic ivory dish of sidr powder; (2) Papaya Soap — smooth oval translucent soft peach-apricot bar #F4B98C glowing gently beside fresh light papaya slices; (3) Frankincense Soap — smooth oval translucent light amber blush-rose bar #DDA694 beside pale golden frankincense resin tears; (4) Turmeric Soap — smooth oval warm buttery soft yellow bar #F2D583 beside a light sliced turmeric root and tiny dusting of golden spice. Modern luxury skincare aesthetic (airy Aesop/Diptyque feel), NO cluttered text overlays, leave spacious clean upper ivory area for brand logo placement.
```
**Negative Prompt:**
```text
dark background, moody, gloomy, dark brown, espresso, heavy shadows, vintage dark poster, exact copy of old poster, plastic cling wrap, camera flash glare, pure black soap, gibberish text, watermark, medical claims
```

---

### (ج-1) صورة منتج منفردة — صابون السدر الفاتح (`P3` — `1:1`)
- **الشرح العربي:** ماكرو ساطع لصابون السدر الأخضر المريمي الفاتح `#A9C2A0` مع أوراق سدر ووعاء خزفي عاجي.
- **الحالة:** ⏳ جاهز للتوليد في Google Flow *(توقفت الدفعة الثانية في Antigravity لبلوغ حد الحصة `Quota Exceeded`)*.
- **النص الحرفي المطلوب (محفورًا على القالب):** `أصالة الجبل` · `ASALAT AL-JABAL`.
- **تنبيه الحروف:** افحص اتصال حروف `أصالة الجبل` على الملمس غير اللامع.

```text
High-key modern minimalist luxury editorial macro photograph of a single natural handmade Sidr soap bar for Yemeni brand "أصالة الجبل | ASALAT AL-JABAL" from Al-Khabt, Al-Mahwit, Yemen. Bright airy sunlit composition on honed Pure Ivory White limestone #FDFBF7 and soft draped Warm Alabaster Cream linen #F6F2EA, feather-soft natural daylight shadows, wide clean negative space. The matte rectangular artisan bar in fresh light sage green #A9C2A0 with delicate subtle natural herbal flecks sits at a gentle three-quarter angle, embossed cleanly on its front face with a minimalist mountain peak emblem and crisp text "أصالة الجبل" above "ASALAT AL-JABAL". Styling props: two fresh pale green sidr sprigs, a small matte ivory ceramic bowl holding finely ground light green sidr powder, and tiny clear water droplets. Contemporary airy skincare aesthetic, 85mm lens.
```
**Negative Prompt:**
```text
dark background, moody, gloomy, dark brown, espresso, heavy shadows, vintage dark poster, plastic wrap, neon green, glossy jelly look, broken Arabic text, gibberish embossing, watermark
```

---

### (ج-2) صورة منتج منفردة — صابون الباباي الخوخي الفاتح (`P4` — `1:1`)
- **الشرح العربي:** لقطة نهارية ناعمة تبرز شفافية الباباي الخوخي/المشمشي الفاتح `#F4B98C` مع شرائح بابايا طازجة.
- **الحالة:** ⏳ جاهز للتوليد في Google Flow *(بسبب حد الحصة `Quota Exceeded`)*.
- **النص الحرفي المطلوب (محفورًا على القالب):** `أصالة الجبل` · `ASALAT AL-JABAL`.

```text
High-key modern minimalist luxury editorial macro photograph of a single natural handmade Papaya glycerin soap bar for Yemeni brand "أصالة الجبل | ASALAT AL-JABAL" from Al-Khabt, Al-Mahwit, Yemen. Bright airy sunlit composition on pale bleached oak wood plinth and honed Pure Ivory White limestone #FDFBF7 with soft draped Warm Alabaster Cream linen #F6F2EA, wide clean negative space, very soft diffused morning daylight. The smooth oval translucent bar in soft luminous peach-apricot #F4B98C glows delicately with side-backlighting, embossed cleanly with a minimalist mountain peak emblem and crisp text "أصالة الجبل" above "ASALAT AL-JABAL". Styling props: two fresh delicate ripe papaya slices with clean coral-orange flesh and glossy seeds, and tiny clear water droplets. Contemporary airy luxury skincare aesthetic, 85mm lens.
```
**Negative Prompt:**
```text
dark background, moody, gloomy, dark brown, espresso, heavy shadows, vintage dark poster, plastic wrap, neon orange, sweaty dew bubbles, broken Arabic text, whitening claims, watermark
```

---

### (ج-3) صورة منتج منفردة — صابون لبان الذكر الوردي/الكهرماني الفاتح (`P5` — `1:1`)
- **الشرح العربي:** لقطة هادئة ومشرقة تبرز شفافية لبان الذكر الكهرماني/الوردي الترابي الفاتح `#DDA694` مع فصوص لبان ذهبية فاتحة.
- **الحالة:** ⏳ جاهز للتوليد في Google Flow *(بسبب حد الحصة `Quota Exceeded`)*.
- **النص الحرفي المطلوب (محفورًا على القالب):** `أصالة الجبل` · `ASALAT AL-JABAL`.

```text
High-key modern minimalist luxury editorial macro photograph of a single natural handmade Frankincense glycerin soap bar for Yemeni brand "أصالة الجبل | ASALAT AL-JABAL" from Al-Khabt, Al-Mahwit, Yemen. Bright airy sunlit composition on honed Pure Ivory White limestone #FDFBF7 and soft draped Warm Alabaster Cream linen #F6F2EA, wide clean negative space, gentle morning window daylight with airy feather-soft shadows. The smooth oval translucent bar in refined light amber blush-rose #DDA694 glows subtly at the edges, embossed cleanly with a minimalist mountain peak emblem and crisp text "أصالة الجبل" above "ASALAT AL-JABAL". Styling props: a handful of pale golden-ivory Boswellia frankincense resin tears beside a tiny matte ivory ceramic dish, and fine clear water droplets. Contemporary quiet-luxury skincare aesthetic, 85mm lens.
```
**Negative Prompt:**
```text
dark background, moody, gloomy, dark brown, espresso, heavy shadows, vintage dark poster, plastic wrap, candy red, opaque muddy brown, broken Arabic text, botox medical claims, watermark
```

---

### (ج-4) صورة منتج منفردة — صابون الكركم الأصفر الزبدي الفاتح (`P6` — `1:1`)
- **الشرح العربي:** لقطة نهارية ناعمة لصابون الكركم الأصفر الزبدي الفاتح `#F2D583` مع شرائح جذر الكركم الطازج ورشة مسحوق ذهبي نظيفة.
- **الحالة:** ⏳ جاهز للتوليد في Google Flow *(بسبب حد الحصة `Quota Exceeded`)*.
- **النص الحرفي المطلوب (محفورًا على القالب):** `أصالة الجبل` · `ASALAT AL-JABAL`.

```text
High-key modern minimalist luxury editorial macro photograph of a single natural handmade Turmeric soap bar for Yemeni brand "أصالة الجبل | ASALAT AL-JABAL" from Al-Khabt, Al-Mahwit, Yemen. Bright airy sunlit composition on honed Pure Ivory White limestone #FDFBF7 and soft draped Warm Alabaster Cream linen #F6F2EA, wide clean negative space, luminous morning daylight with very soft light shadows. The smooth oval artisan bar in warm buttery soft yellow #F2D583 sits cleanly at a gentle angle, embossed sharply with a minimalist mountain peak emblem and crisp text "أصالة الجبل" above "ASALAT AL-JABAL". Styling props: two neat slices of fresh turmeric root showing bright golden interiors, a very clean small dusting of light golden turmeric powder in a tiny matte ivory ceramic spoon, and a delicate green leaf shadow in the background. Contemporary airy luxury skincare aesthetic, 85mm lens.
```
**Negative Prompt:**
```text
dark background, moody, gloomy, dark brown, espresso, heavy shadows, vintage dark poster, plastic wrap, pure black bar, messy stains, broken Arabic text, acne claims, watermark
```

---

### (د) تغليف وعلبة الصندوق الرباعي — فاتح (`P7` — `4:3`)
- **الشرح العربي:** موكب احترافي فاتح لصندوق الهدايا الرباعي (قاعدة كريمية `#F6F2EA` وغطاء أخضر مريمي `#8FA382` ببصمة ذهبي شمبين `#D6BE8A`) وعبوتين فرديتين **نظيفتين تمامًا** لتركيب نصوص `SVG` بخط `Cairo` (الوزن `100 جم`، رقم الدفعة، التاريخ، `INCI`).
- **الحالة:** ✅ وُلّد بنجاح في [`asala-packaging-quad-box-light.jpg`](../../assets/brand/generated/light/asala-packaging-quad-box-light.jpg) *(أفضل موكب تغليف حتى الآن!)*.

```text
High-key bright modern minimalist sustainable packaging mockup photograph for a luxury Yemeni natural soap brand "أصالة الجبل | ASALAT AL-JABAL". Shot in airy natural daylight with soft subtle shadows on a Pure Ivory White #FDFBF7 travertine surface with Soft Linen Sand #EAE3D5 fabric folds and wide clean negative space. Centerpiece: an open elegant Warm Alabaster Cream #F6F2EA rigid gift box divided into 4 neat compartments with pale ivory shredded paper, holding four distinct pastel-toned embossed handmade soap bars: fresh light sage green #A9C2A0 (SIDR), soft translucent peach-apricot #F4B98C (PAPAYA), soft translucent amber-blush #DDA694 (FRANKINCENSE), and warm buttery yellow #F2D583 (TURMERIC). Resting beside the box is its crisp Light Sage Olive #8FA382 lid stamped cleanly with a minimal Light Champagne Gold #D6BE8A foil mountain seal emblem, delicate thin gold Yemeni geometric border, and exact text "أصالة الجبل" / "ASALAT AL-JABAL". Beside them stand two sleek matte Warm Alabaster Cream #F6F2EA individual soap carton boxes (front and back blank minimalist panels with refined pastel bottom color bands in #A9C2A0 and #DDA694) strictly free of tiny gibberish text or fake barcodes so real Cairo-font SVG typography can be overlaid later. Contemporary spa-luxury presentation, photorealistic commercial studio shot.
```
**Negative Prompt:**
```text
dark background, moody, gloomy, dark brown, espresso, heavy shadows, vintage dark poster, gibberish text, fake INCI, misspelled AHABT, JABAE, 1000, deformed barcode, plastic wrap
```

---

### (هـ) مشهد حرفي يمني جبلي من الخبت / المحويت — نهاري فاتح (`P8` — `16:9`)
- **الشرح العربي:** ورشة صابون يمنية حديثة ونظيفة ومغمورة بنور الصباح عبر قمرية يمنية بيضاء ملوّنة تطل على المدرجات الجبلية الخضراء في الخبت/المحويت.
- **الحالة:** ✅ وُلّد بنجاح في [`asala-yemen-khabt-craft-light.jpg`](../../assets/brand/generated/light/asala-yemen-khabt-craft-light.jpg).

```text
Bright airy high-key editorial wide photograph of a modern spotless boutique natural soap atelier in Al-Khabt District, Al-Mahwit Governorate, Yemen. Flooded with soft morning sunlight streaming through a grand traditional Yemeni arched stone window framed in crisp white gypsum qamariya latticework, revealing sunlit fresh green terraced mountains and warm pale stone highland villages in a bright misty sky. Light warm whitewashed lime plaster walls #FDFBF7 and #F6F2EA, pale natural wood workbench holding tidy minimalist light-oak curing racks lined with handmade soap bars in four refined pastel tones: fresh light sage green #A9C2A0, soft peach-apricot #F4B98C, light amber blush-rose #DDA694, and soft buttery yellow #F2D583. Minimalist matte ivory ceramic bowls holding fresh sidr leaves, halved ripe papaya, pale golden frankincense resin tears, and turmeric roots, alongside frosted glass oil bottles and folded ivory linen cloth #F6F2EA. Modern clean Scandinavian-meets-Yemeni-heritage aesthetic, luminous soft daylight, gentle airy shadows, 35mm lens, shallow depth of field, NO text overlays.
```
**Negative Prompt:**
```text
dark background, moody, gloomy, dark brown, espresso, heavy shadows, vintage dark poster, text, watermarks, messy workshop, Saudi desert dunes, artificial blue LED
```

---

### (و) صورة سوشيال عمودية — ريلز / ستوري / واتساب (`P9` — `9:16`)
- **الشرح العربي:** تصميم عمودي مشرق `High-Key` لحالات واتساب والريلز وتيك توك مع مساحة عاجية واسعة أعلى وأسفل لإضافة عنوان `Cairo` والسعر بالريال اليمني.
- **الحالة:** ⏳ جاهز للتوليد مباشرة في Google Flow.

```text
Vertical 9:16 high-key modern minimalist social-media photograph for Yemeni natural soap brand "أصالة الجبل | ASALAT AL-JABAL". Centered in the middle third on a smooth pale ivory travertine pedestal #FDFBF7: a neat airy arrangement of four pastel handmade soap bars (light sage green Sidr #A9C2A0, translucent peach-apricot Papaya #F4B98C, translucent blush-amber Frankincense #DDA694, warm buttery yellow Turmeric #F2D583) with minimal fresh sidr leaves, one papaya wedge, pale frankincense tears, and turmeric slice. Flooded with soft morning window light against a bright Warm Alabaster Cream #F6F2EA background with gentle sunlit leaf shadows. Generous clean empty ivory negative space in the upper third and lower quarter reserved for Arabic Cairo headline and WhatsApp button overlay added later. Zero text inside image.
```
**Negative Prompt:**
```text
dark background, moody, gloomy, dark brown, espresso, heavy shadows, vintage dark poster, text, Arabic letters, prices, phone numbers, watermarks, plastic wrap, cluttered background
```

---

## 4. جدول مقارنة وتقييم الصور الفاتحة `v2.0` (المعاينة البصرية الفعلية — من `/60`)

> **أداة التوليد:** **`generate_image` المدمجة في Antigravity** (ليست من Google Flow MCP).

| الصورة (`assets/brand/generated/light/`) | الأبعاد / الحجم | الهوية والألوان (`/10`) | تمييز الأنواع (`/10`) | سلامة النص ع/E (`/10`) | الواقعية (`/10`) | ملاءمة اليمن/الخبت (`/10`) | القابلية تسويقيًا (`/10`) | المجموع (`/60`) | القرار |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **`asala-yemen-khabt-craft-light.jpg`** | `1344×756` (`678.0 KB`) | **10** | **9.5** | **10** *(بلا نص)* | **9.5** | **10** *(قمرية ملونة + مدرجات خضراء مشرقة)* | **10** | **`59.0`** | **✅ الأفضل على الإطلاق** — غلاف الموقع وفيسبوك وقصة العلامة *(ملاحظة: رَفّ الباستيل الخوخي/الوردي يجمع نوعين بدرجة متقاربة)*. |
| **`asala-packaging-quad-box-light.jpg`** | `1152×864` (`681.4 KB`) | **10** | **10** | **10** *(«أصالة الجبل» و`ASALAT AL-JABAL` و`SIDR/PAPAYA/FRANKINCENSE/TURMERIC` سليمة 100% والعلبتان فارغتان!)* | **9.5** | **9.0** *(زخرفة يمنية ذهبية رقيقة)* | **10** | **`58.5`** | **✅ قفزة هائلة (+11.5 نقطة عن `v1`!)** — جاهزة فورًا لتركيب نصوص `SVG` بخط `Cairo` على العلبتين. |
| **`asala-logo-seal-light.jpg`** | `1024×1024` (`532.1 KB`) | **10** | **8.5** *(عنصر شعار)* | **10** *(بلا `EST. 2024` و`AL-KHABT, AL-MAHWIT • YEMEN` سليمة 100%)* | **9.5** | **10** *(نقش قمرية ومدرجات)* | **9.5** | **`57.5`** | **✅ معتمد أساسًا للتحويل إلى `SVG` متجه** (+4.5 عن `v1`). |
| **`asala-hero-four-soaps-light.jpg`** | `864×1152` (`564.5 KB`) | **10** | **10** | **9.5** *(بدون نصوص مزدحمة قد تتشوّه)* | **9.5** | **8.5** | **10** | **`57.5`** | **✅ معتمد فورًا (+6.5 عن `v1`!)** — مساحة علوية ممتازة لوضع الشعار الفاتح وخط `Cairo`. |
| *`asala-solo-sidr-light` (`P3`)* | — | — | — | — | — | — | — | — | ⏳ لم يُولّد بعد (`Quota Exceeded` بعد 4 صور) — جاهز بالبرومبت **`P3`** في Google Flow. |
| *`asala-solo-papaya-light` (`P4`)* | — | — | — | — | — | — | — | — | ⏳ لم يُولّد بعد (`Quota Exceeded`) — جاهز بالبرومبت **`P4`** في Google Flow. |
| *`asala-solo-frankincense-light` (`P5`)* | — | — | — | — | — | — | — | — | ⏳ لم يُولّد بعد (`Quota Exceeded`) — جاهز بالبرومبت **`P5`** في Google Flow. |
| *`asala-solo-turmeric-light` (`P6`)* | — | — | — | — | — | — | — | — | ⏳ لم يُولّد بعد (`Quota Exceeded`) — جاهز بالبرومبت **`P6`** في Google Flow. |

---

## 5. مقارنة قبل / بعد (قاتم `v1.2` مقابل فاتح `v2.0`)

| الصورة | الدرجة `v1.2` (قاتم — مؤرشف) | الدرجة `v2.0` (فاتح — معتمد) | الفارق | أبرز التحسينات المحقّقة |
| :--- | :---: | :---: | :---: | :--- |
| **الشعار / الختم** | `53.0` | **`57.5`** | **`+4.5`** | إزالة `EST. 2024`، خلفية عاجية نقية، توازن حديث للأخضر المريمي والشمبين ونقش القمرية اليمنية. |
| **صورة Hero للأنواع الأربعة** | `51.0` | **`57.5`** | **`+6.5`** | تكوين جديد تمامًا (بدل نسخ البوستر القديم)، إضاءة `High-Key` عصرية، ومساحة علوية نظيفة للشعار. |
| **التغليف الرباعي** | `47.0` | **`58.5`** | **`+11.5`** | اختفاء كامل لأخطاء `1000` / `AHABT` / `JABAE` / `INCI` المشوّه، غطاء أخضر مريمي بشمبين نقي، وعلبتان فارغتان جاهزتان لـ `SVG`. |
| **مشهد الورشة بالخبت/المحويت** | `58.5` | **`59.0`** | **`+0.5`** | إضاءة صباحية ساطعة وقمرية ملوّنة وجدران جصية فاتحة تعطي طابعًا احترافيًا وحديثًا يليق بعلامة عناية بالبشرة. |
| **متوسط الـ 4 صور الأساسية** | `52.4 / 60` | **`58.1 / 60`** | **`+5.7`** | انتقال كامل من مظهر تراثي داكن/درامي إلى **فخامة حديثة مشرقة وعالمية المظهر**. |

> **أرشيف الصور الفردية القاتمة (`v1.2`):** تبقى الصور `asala-solo-{sidr,papaya,frankincense,turmeric}.jpg` (`56–57.5/60`) محفوظة في [`assets/brand/generated/`](../../assets/brand/generated/) كمرجع مؤرشف (`Superseded by v2.0 Light`) حتى توليد نسخها الفاتحة `P3–P6` في Google Flow أو بعد تجدّد حصة التوليد.
