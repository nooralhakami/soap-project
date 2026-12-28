# برومبتات Google Flow (Nano Banana 3 / Pro) — `v3.0` (**جاهزة وغير منفَّذة**)

تاريخ التحديث: `[2026-12-28]` *(الإصدار **`3.0`** — إلغاء الباستيل وتطبيق ضوابط Tokyo الثلاثة)*  
النطاق الجغرافي الأساسي: **الجمهورية اليمنية — مديرية الخبت، محافظة المحويت**  
المراجع: [visual-research.md](visual-research.md) · [visual-directions-board.md](visual-directions-board.md) · [brand-identity.md (v3.0)](brand-identity.md) · [`asala-al-jabal-poster.jpg`](../../assets/references/asala-al-jabal-poster.jpg) *(مرجع ألوان وأشكال الصابون الحقيقي فقط)*

> [!CAUTION]
> **حالة التنفيذ: متوقف تمامًا — برومبتات جاهزة وغير منفَّذة (`UNEXECUTED`).**  
> لا تُنفّذ أي من هذه البرومبتات ولا تُنفق أي نقاط **Google Flow** ولا تُشغّل أداة `generate_image` إلا **بعد اعتماد صاحب المشروع أحد الاتجاهات الثلاثة** في [visual-directions-board.md](visual-directions-board.md).  
> **ملاحظة سجل:** سبق أن أنشأ مشغّل المتصفح **4 مرشحات غير معتمدة** في Google Flow (`https://flow.google.com/project/346d9ae1-12b5-4d36-9236-cd2565e23111`) قبل وصول أمر التوقف؛ وهي **غير محمّلة بالبيئة، غير مقاسة بـ `ΔE00`، وغير معتمدة كنسخ نهائية**. كما ألغي توجه الباستيل `light v2` نهائيًا (`REJECTED / Superseded`).  
> **ملاحظة حصة (`Quota`):** عند محاولة سابقة قبل أمر التوقف أعادت `generate_image` المدمجة خطأ `Quota exceeded` (إعادة تفعيل بعد ~`4h11m` وقتها)، ولا يتوفر `Google Flow MCP` في هذه البيئة.

---

## 1. الضوابط الإلزامية قبل أي توليد (`Tokyo Controls #1–#3`)

1. **Control #1 — الألوان المقفلة المقاسة (`Locked Soap Swatches`):**
   - **السدر (`Sidr`):** مستطيل مطفي `80×55×26 mm` — **`#6F683D`** · `Lab(43.68, -4.00, 25.17)`
   - **الباباي (`Papaya`):** بيضاوي شبه شفاف `80×56×26 mm` — **`#D68812`** · `Lab(63.30, 22.10, 66.03)`
   - **لبان الذكر (`Frankincense`):** بيضاوي شبه شفاف `80×56×26 mm` — **`#8F2C1A`** · `Lab(33.39, 40.82, 34.08)`
   - **الكركم (`Turmeric`):** بيضاوي معتم `80×56×26 mm` — **`#250F05`** · `Lab(6.74, 10.12, 8.23)`
2. **Control #2 — الفصل الصارم بين `[FIXED]` و`[VARIABLE]` في كل برومبت:**
   - **`[FIXED — LOCKED PRODUCT]`:** شكل القالب، لونه المقاس بالـ `HEX`، ملمسه (معتم/شبه شفاف)، أبعاده الحقيقية بالملليمتر، ونسبة إشغال المنتج **`≈ 60%`** من الإطار.
   - **`[VARIABLE — SURROUNDINGS & LIGHTING]`:** خلفية واحدة نظيفة متزنة (مثال الاتجاه الموصى به A: `#F5F1E8` مع حجر جيري فاتح)، **إضاءة نهارية ناعمة طبيعية (`~5200K`)**، ظل ناعم خفيف، **بدون فلاتر أو بهتان**، وتغليف مطبوع **`2–3` ألوان مسطحة في `v1` بلا تذهيب أو `Spot UV`** مع نقش هندسي مجرد **`≤ 15%`**. *(إذا اختار المالك الاتجاه B أو C تُستبدل قيم المحيط فقط، وتبقى كتلة `[FIXED]` كما هي حرفيًا).*
3. **Control #3 — بوابة القبول `CIEDE2000 ΔE00 ≤ 6.0` + مقارنة جنبًا إلى جنب:**
   - لا تُعتمد أي صورة مولّدة دون قياس `ΔE00` مقابل الألوان المقفلة أعلاه (**يُرفض فورًا كل ما تجاوز `6.0`**) ومقارنتها بصريًا جنبًا إلى جنب مع [`asala-al-jabal-poster.jpg`](../../assets/references/asala-al-jabal-poster.jpg) وفحص النصوص العربية والإنجليزية.

### القاعدة السلبية الموحّدة (`MASTER NEGATIVE PROMPT` — تُلحق بكل برومبت)
```text
pastel soap, washed-out colors, pale soap, bleached colors, plastic soap, waxy fake texture, color shift, desaturated filter, sepia filter, heavy Instagram filter, dark mud-brown walls, gloomy dark background, heavy black shadows, cluttered full-background pattern, gold foil on every surface, Spot UV gloss overload, hard decorative illegible Arabic font, Yemen house folklore, jambiya dagger, Musnad script as decoration, text typos, 1000, AHABT, JABAE, JABAI, gibberish INCI text, EST 2024, unrealistic scale, giant soap bars, plastic cling wrap, camera flash glare, watermark, medical claims
```

---

## 2. التدقيق بأثر رجعي لبوابة `CIEDE2000 ΔE00 ≤ 6.0`

| المجموعة / الملف | قابلية القياس | `ΔE00` المقاس | الحكم |
| :--- | :---: | :--- | :--- |
| **`v1_hero`** (`assets/brand/generated/asala-hero-four-soaps.jpg`) | ✅ تم القياس | السدر `1.15` · الباباي `0.46` · اللبان `0.91` · الكركم `0.35` | يجتاز اللون، **مرفوض كأصل نهائي** (جدار قاتم + فوضى + أخطاء `1000/AHABT`) |
| **`v1_solo_*`** (`assets/brand/generated/asala-solo-*.jpg`) | ✅ تم القياس | الباباي `0.62` ✅ · السدر `13.03` ❌ · اللبان `14.50` ❌ · الكركم `14.76` ❌ | 3 مرفوضة لونيًا، 1 مقبول لونيًا (مؤرشَف) |
| **`v2_hero`** (`assets/brand/generated/light/asala-hero-four-soaps-light.jpg`) | ✅ تم القياس | السدر `28.17` ❌ · الباباي `11.37` ❌ · اللبان `33.68` ❌ · الكركم `52.11` ❌ | **`REJECTED`** — فشل ذريع في الأربعة كلها (`2×–8.7×` فوق الحد `6.0`) |
| **`v1_pack` / `v2_pack`** (`quad-box`) | ⚠️ جزئي (بصري) | قوالب صغيرة/مغطاة جزئيًا | `v1_pack`: أخطاء `1000/AHABT` وجو قاتم؛ `v2_pack`: بهتان باستيل |
| **مرشحو Google Flow الأربعة** | ❌ غير محمّلة بالبيئة | تعذّر القياس | **غير معتمدة** حتى تنزيلها وقياس `ΔE00` بعد اعتماد الاتجاه |

---

## 3. البرومبتات التسعة (`P1`–`P9`) — نسخة الاتجاه الموصى به A (جاهزة وغير منفَّذة)

> **ملاحظة:** تُنفَّذ بعد موافقة صاحب المشروع فقط. النصوص الصغيرة والدقيقة (`INCI`، الوزن، الدفعة، التحذيرات) تُركّب لاحقًا كطبقة **`SVG` حقيقية بخط `Cairo`** لضمان صفر أخطاء إملائية.

### `P1` — شعار / ختم «أصالة الجبل» (قابل للقراءة عند `16px` وبلون واحد) · `1:1`
- **الشرح العربي:** شعار حديث مبسّط باللون الأخضر الجبلي العميق `#1F3B2C` على عاج حجري `#F5F1E8` (مع اختبار أحادية اللون ووضوح `16px`)، **بلا `EST. 2024` وبلا تذهيب**.
- **النص الحرفي:** `أصالة الجبل` · `ASALAT AL-JABAL`.
```text
[FIXED — BRAND MARK]
Flat vector-style minimalist logo and icon mark for Yemeni natural soap brand "أصالة الجبل | ASALAT AL-JABAL" (Al-Khabt, Al-Mahwit, Yemen). Single-color primary Deep Mountain Green #1F3B2C, clean geometric abstract mountain peaks inspired by subtle terraced mountain ridges and a minimal geometric frame (≤15% pattern, NO Yemeni houses, NO jambiya dagger, NO Musnad script). Bold thick strokes designed to remain crisply legible at 16x16 px favicon size and in pure monochrome printing. Clear modern geometric Arabic wordmark reading exactly "أصالة الجبل" (Cairo-style clean legibility) above spaced uppercase Latin text "ASALAT AL-JABAL". Do NOT include EST. 2024 or any founding year.

[VARIABLE — PRESENTATION]
Single clean flat Warm Limestone #F5F1E8 background, generous clear space around the logo, zero 3D shadows, zero foil embossing, print-ready 2-color flat design.

[NEGATIVE PROMPT]
Use MASTER NEGATIVE PROMPT above.
```

### `P2` — صورة Hero للأنواع الأربعة معًا · `3:4`
- **الشرح العربي:** لقطة رئيسية متوازنة تحفظ الألوان الأربعة المقفلة حرفيًا على خلفية حجرية واحدة `#F5F1E8` بإضاءة نهارية ناعمة، والمنتج `≈ 60%` من الإطار.
- **النص الحرفي:** بدون نصوص مطبوعة داخل الخلفية (تُضاف طبقة الشعار `SVG` في المساحة العليا).
```text
[FIXED — LOCKED PRODUCT, ≈60% OF FRAME]
Commercial editorial studio photograph of four real handmade soap bars from "أصالة الجبل | ASALAT AL-JABAL" preserving their EXACT reference colors, shapes, textures, and real-world scale:
1) Sidr Soap: matte rectangular bar, 80x55x26 mm, locked deep warm olive-green #6F683D, slight natural herbal texture.
2) Papaya Soap: translucent smooth oval bar, 80x56x26 mm, locked saturated golden-amber yellow #D68812, natural glassy edge glow.
3) Frankincense Soap: translucent smooth oval bar, 80x56x26 mm, locked deep translucent amber-red #8F2C1A.
4) Turmeric Soap: opaque smooth oval bar, 80x56x26 mm, locked rich dark brown #250F05 (true alkaline turmeric color — do NOT lighten).
Keep the four bars prominent, occupying approximately 60% of the frame, arranged with clear separation and true natural saturation (zero pastel, zero desaturation). Minimal raw props strictly proportional to the 80 mm bars: a small sidr leaf sprig, one small ripe papaya slice, three pale frankincense resin tears, one small dry turmeric root piece.

[VARIABLE — SURROUNDINGS & LIGHTING]
Single clean seamless Warm Limestone surface and background #F5F1E8, matte natural honed stone slab texture, soft diffused neutral daylight (~5200K) from the side, gentle short soft shadows, NO filter, NO heavy contrast shift, crisp balanced composition with calm upper negative space for vector logo placement.

[NEGATIVE PROMPT]
Use MASTER NEGATIVE PROMPT above.
```

### `P3` — صورة منفردة: صابون السدر · `1:1`
- **الشرح العربي:** ماكرو دقيق يحافظ على اللون الأخضر الزيتوني الدافئ المقفل `#6F683D` والملمس المطفي والشكل المستطيل `80×55×26 mm`.
```text
[FIXED — LOCKED PRODUCT, ≈60% OF FRAME]
True-to-life studio product photograph of ONE Sidr handmade soap bar preserving its exact locked color #6F683D (deep warm olive-green, matte natural opaque finish, subtle herbal texture), rectangular shape with real scale 80x55x26 mm, centered prominently occupying approximately 60% of the square frame. One clean minimal embossed mountain emblem on top face (no small illegible Arabic text). Beside it, proportional to the 80 mm bar: two small fresh sidr leaves on a flat limestone surface.

[VARIABLE — SURROUNDINGS & LIGHTING]
Single clean matte Warm Limestone background #F5F1E8, soft diffused natural daylight (~5200K), gentle natural shadow, NO color grading filter, NO desaturation, calm organized negative space.

[NEGATIVE PROMPT]
Use MASTER NEGATIVE PROMPT above + glossy jelly soap, neon green, dark black-green, mint pastel.
```

### `P4` — صورة منفردة: صابون الباباي · `1:1`
- **الشرح العربي:** ماكرو يُبرز الشفافية الحقيقية واللون الذهبي الكهرماني المشبع `#D68812` والشكل البيضاوي `80×56×26 mm`.
```text
[FIXED — LOCKED PRODUCT, ≈60% OF FRAME]
True-to-life studio product photograph of ONE Papaya translucent handmade glycerin soap bar preserving its exact locked color #D68812 (saturated golden-amber yellow, smooth oval bar, real scale 80x56x26 mm, natural inner glow), centered prominently occupying approximately 60% of the square frame. Clean minimal embossed mountain mark on top. One small ripe papaya slice proportional to the 80 mm bar placed neatly beside it.

[VARIABLE — SURROUNDINGS & LIGHTING]
Single clean matte Warm Limestone background #F5F1E8, soft diffused natural side-daylight (~5200K) revealing genuine edge translucency without washing out saturation, gentle short shadow, NO filter, NO desaturation.

[NEGATIVE PROMPT]
Use MASTER NEGATIVE PROMPT above + pale peach pastel, neon yellow, sweaty moisture bubbles, plastic toy shine.
```

### `P5` — صورة منفردة: صابون لبان الذكر · `1:1`
- **الشرح العربي:** ماكرو يحفظ اللون الأحمر الكهرماني العميق شبه الشفاف `#8F2C1A` (يُمنع تحويله لوردي باهت) والشكل البيضاوي `80×56×26 mm`.
```text
[FIXED — LOCKED PRODUCT, ≈60% OF FRAME]
True-to-life studio product photograph of ONE Frankincense translucent handmade soap bar preserving its exact locked color #8F2C1A (deep translucent amber-red, smooth oval bar, real scale 80x56x26 mm), centered prominently occupying approximately 60% of the square frame. Clean minimal embossed mountain mark on top. Three small golden-ivory Boswellia frankincense resin tears proportional to the bar beside it.

[VARIABLE — SURROUNDINGS & LIGHTING]
Single clean matte Warm Limestone background #F5F1E8, soft diffused natural daylight (~5200K), true rich saturation without fading red into pink, subtle short shadow, NO filter, NO desaturation.

[NEGATIVE PROMPT]
Use MASTER NEGATIVE PROMPT above + dusty pink pastel, candy red, opaque muddy brown, washed-out orange.
```

### `P6` — صورة منفردة: صابون الكركم · `1:1`
- **الشرح العربي:** ماكرو صادق يحفظ اللون البني الداكن الغني `#250F05` (نتيجة الكركم الحقيقي في الصابون القلوي — يُمنع تفتيحه لأصفر زبدي!) بمقاس `80×56×26 mm`.
```text
[FIXED — LOCKED PRODUCT, ≈60% OF FRAME]
True-to-life studio product photograph of ONE Turmeric opaque handmade soap bar preserving its exact locked color #250F05 (rich deep dark brown caused by real natural turmeric in alkaline soap — strictly keep dark and rich, DO NOT turn into yellow or caramel), smooth oval bar, real scale 80x56x26 mm, centered prominently occupying approximately 60% of the square frame. Clean minimal embossed mountain mark on top. One small natural piece of fresh turmeric root proportional to the bar beside it to show its raw ingredient honestly.

[VARIABLE — SURROUNDINGS & LIGHTING]
Single clean matte Warm Limestone background #F5F1E8, soft diffused natural daylight (~5200K) that cleanly separates the dark-brown bar edge from the light stone without crushing surface detail into pure black, gentle short shadow, NO filter, NO desaturation.

[NEGATIVE PROMPT]
Use MASTER NEGATIVE PROMPT above + butter yellow soap, light caramel soap, orange bar, crushed pitch-black blob.
```

### `P7` — تغليف / صندوق المجموعة الرباعية بمقاسات حقيقية · `4:3`
- **الشرح العربي:** صندوق هدايا `205×150×40 mm` مفتوح بـ `4` خانات داخلية مفصولة (`1.5 mm`) بلون `#F5F1E8` وأخضر جبلي عميق `#1F3B2C`، طباعة مسطحة `2–3` ألوان **بدون تذهيب أو `Spot UV`**، مع أشرطة التمييز الأربعة المقفلة.
- **النص الحرفي (يُفحص أو يُركّب `SVG`):** `أصالة الجبل` · `ASALAT AL-JABAL` · `اليمن - مديرية الخبت` · `صابون طبيعي 100%`.
```text
[FIXED — LOCKED PRODUCT & REAL SCALE, ≈60% OF FRAME]
Realistic commercial packaging mockup of the open quad gift box for "أصالة الجبل | ASALAT AL-JABAL" at TRUE proportional scale: outer rigid/mailer matte box 205x150x40 mm with 4 inner cardboard compartments (1.5 mm dividers), holding the 4 real handmade soaps (80x55x26 mm Sidr rectangle, 80x56x26 mm ovals) in their EXACT locked colors: Sidr #6F683D, Papaya #D68812, Frankincense #8F2C1A, Turmeric #250F05. Each bar rests beside a clean narrow printed belly-band/carton sleeve (90x65x32 mm scale) color-coded ONLY with its exact real soap color stripe. Box and soap set occupy ≈60% of the frame.

[VARIABLE — PACKAGING SYSTEM & LIGHTING]
Direction A packaging printed in flat 2–3 ink colors ONLY (NO gold foil, NO Spot UV, NO glitter): Warm Limestone matte cardstock #F5F1E8 (300 gsm), Deep Mountain Green #1F3B2C primary logo & lid band, Charcoal #262925 crisp text area. Subtle abstract geometric Yemeni qamariya-inspired stripe occupying ≤15% of the lid border ONLY (never a crowded full background). Clean Cairo-style text areas left crisp (or minimal exact Arabic "أصالة الجبل" and "ASALAT AL-JABAL" — avoid tiny dense body copy inside AI generation so real SVG typography can be overlaid). Single clean Warm Limestone surface #F5F1E8, soft diffused daylight (~5200K), gentle short shadows, zero dark walls.

[NEGATIVE PROMPT]
Use MASTER NEGATIVE PROMPT above + distorted box geometry, missing dividers, unrealistic giant soaps, crowded busy packaging, gold foil stamping everywhere.
```

### `P8` — مشهد حرفي يمني جبلي (الخبت / المحويت) بإضاءة نهارية ناعمة · `16:9`
- **الشرح العربي:** مشهد صادق ومشرق لطاولة خشب/حجر في ورشة جبلية نظيفة بمديرية الخبت/المحويت بإضاءة صباحية طبيعية عبر نافذة واسعة، يعرض القوالب الأربعة بألوانها الحقيقية المقفلة دون كليشيه فولكلوري.
```text
[FIXED — LOCKED PRODUCT, ≈55–60% IN FOREGROUND]
Authentic documentary-style editorial photograph of an artisan soap-making workbench in Al-Khabt, Al-Mahwit highlands, Yemen. In the foreground clearly framed (occupying ~55–60% of lower-center visual focus), the four real handmade soap bars in their EXACT locked colors and real 80 mm scale: rectangular matte Sidr #6F683D, oval translucent Papaya #D68812, oval translucent Frankincense #8F2C1A, oval dark-brown Turmeric #250F05 resting neatly on a dry honed light limestone slab. Small natural raw ingredients neatly placed beside them (sidr leaves, frankincense resin tears, small turmeric root, wooden cutting wire tool).

[VARIABLE — SCENE & LIGHTING]
Clean bright minimalist highland workshop interior: smooth warm-ivory plastered stone wall #F5F1E8, natural soft diffused morning daylight pouring from a clean wide window, subtle blurred hint of green terraced mountains outside (NO clichéd souvenir houses, NO weapons/jambiya, NO Musnad carvings). Clean calm workspace, natural colors, zero heavy shadows, zero vintage dark filter.

[NEGATIVE PROMPT]
Use MASTER NEGATIVE PROMPT above + messy dirty workshop, dark mud cave, dramatic chiaroscuro lighting, souvenir folklore props, people with distorted hands, text overlays.
```

### `P9` — تصميم سوشيال عمودي (Reels / Stories / WhatsApp Status) · `9:16`
- **الشرح العربي:** لقطة عمودية نظيفة مخصّصة لحملات واتساب/إنستغرام مع مساحة سلبية عليا وسفلى لتركيب نصوص الحملة (الاسم + السعر بالريال اليمني + رقم واتساب) بخط `Cairo` خارج النموذج.
```text
[FIXED — LOCKED PRODUCT, ≈60% OF CENTER ZONE]
Vertical 9:16 editorial social media product frame for "أصالة الجبل | ASALAT AL-JABAL". Centered in the middle safe zone (occupying ~60% of frame area), the four real handmade soap bars stacked/arranged cleanly on a honed light stone plinth at true 80 mm scale, preserving their EXACT locked colors: Sidr matte olive #6F683D, Papaya translucent gold #D68812, Frankincense translucent deep amber-red #8F2C1A, Turmeric opaque dark brown #250F05. Subtle narrow printed sleeve edge in Deep Mountain Green #1F3B2C.

[VARIABLE — SURROUNDINGS & SAFE MARGINS]
Single seamless matte Warm Limestone background #F5F1E8, soft diffused neutral daylight (~5200K), feather-light natural shadow, zero filters, generous clean unobstructed top 22% and bottom 18% margins reserved for Arabic Cairo typography overlays added later in design software (NO embedded AI text).

[NEGATIVE PROMPT]
Use MASTER NEGATIVE PROMPT above + embedded text, price tags, emojis, cluttered props, border frames.
```

---

## 4. قائمة تحقق بوابة القبول قبل تسليم أي صورة مولّدة مستقبلًا
- [ ] هل تم قياس **`CIEDE2000 ΔE00`** لكل نوع مقابل الألوان المقفلة (`#6F683D`, `#D68812`, `#8F2C1A`, `#250F05`)؟
- [ ] هل جميع القيم **`≤ 6.0`**؟ *(إن زادت أي قيمة عن `6.0` تُرفض فورًا ويعاد توليدها)*.
- [ ] هل أُرفقت **مقارنة بصرية جنبًا إلى جنب** مع `asala-al-jabal-poster.jpg`؟
- [ ] هل المنتج يشغل **`≈ 60%`** من الإطار وبمقياس حقيقي (`80 mm`)؟
- [ ] هل الصورة خالية تمامًا من: `1000`، `AHABT`، `JABAE`، `EST. 2024`، الباستيل، الجدار القاتم، والفولكلور الحرفي؟
- [ ] هل تم تركيب النصوص الدقيقة (`INCI`, الوزن، الدفعة) بخط **`Cairo`** كطبقة `SVG` منفصلة؟
