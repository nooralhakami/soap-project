# برومبتات Google Flow (Nano Banana / Nano Banana Pro) وتقييم الصور المولّدة — «أصالة الجبل | ASALAT AL-JABAL»

تاريخ الإصدار: `[2026-12-28]`  
النطاق الجغرافي الأساسي: **الجمهورية اليمنية — مديرية الخبت، محافظة المحويت**  
المراجع المدمَجة:
- البرومبت المطوّر المرفق: `soap-prompt-final.txt` *(لوقو ختم جبل بنقش يمني بعدة نسخ، ألوان أخضر جبلي `#4F5B3D` وذهبي `#C69D67` وورقي `#F4EDE2`، خط `Cairo`، قرطاسية A4 وبطاقة وظرف وفاتورة، تغليف 4 منتجات أمامي/خلفي بالوزن والدفعة والتاريخ، دليل هوية، تحقق آلي، دون ادعاءات علاجية)*.
- دليل الهوية البصرية: [brand-identity.md](brand-identity.md)
- الصورتان المرجعيتان: [`asala-al-jabal-poster.jpg`](../../assets/references/asala-al-jabal-poster.jpg) و[`homemade-soap-samples.jpg`](../../assets/references/homemade-soap-samples.jpg)

> [!IMPORTANT]
> **تصريح شفافية حول أداة التوليد المستخدمة فعليًا:**  
> لا يتوفر اتصال **Google Flow MCP** داخل بيئة العمل الحالية؛ لذلك تم توليد الصور الثماني المحفوظة في [`assets/brand/generated/`](../../assets/brand/generated/) باستخدام أداة **`generate_image` المدمجة في Antigravity** (وليست مولّدة من Google Flow). أما البرومبتات التسعة أدناه فهي مصاغة وجاهزة للنسخ المباشر داخل **Google Flow بنموذج Nano Banana** (أو **Nano Banana Pro** لتحسين دقة النصوص العربية والتفاصيل المعمارية اليمنية).

---

## 1. لوحة الألوان والنصوص الموحّدة للنسخ في البرومبتات

| الدور | الاسم | الكود (`HEX`) |
| :--- | :--- | :---: |
| اللون الأساسي 1 | الأخضر الجبلي (`Mountain Green`) | `#4F5B3D` |
| اللون الأساسي 2 | الذهبي الجبلي / الفويل (`Mountain Gold`) | `#C69D67` / `#E5C18D` |
| اللون الأساسي 3 | الورقي / الكريمي الكتاني (`Paper / Linen Cream`) | `#F4EDE2` |
| لون مساند | الرملي الدافئ (`Warm Sand`) | `#DECBB1` |
| لون النصوص الداكنة | البني الإسبريسو (`Espresso Ink`) | `#30180C` |
| لون الجو الترابي | التيراكوتا الطيني (`Clay Terracotta`) | `#A65D3B` |
| **صابون السدر** | أخضر سدر جبلي | `#4F5B3D` |
| **صابون الباباي** | أصفر ذهبي عنبري (مع لب مرجاني `#D96B38`) | `#E2A829` |
| **صابون لبان الذكر** | أحمر كهرماني نحاسي | `#B46245` |
| **صابون الكركم** | بني إسبريسو داكن (مع مسحوق ذهبي `#C87D20`) | `#5A3928` |

> **قاعدة الامتثال والتسمية (`YSMO / GSO 2528:2024`):**
> - الاسم المعتمد: **`أصالة الجبل` / `ASALAT AL-JABAL`**
> - التسمية الموحّدة للأنواع الأربعة: **«صابون السدر»**، **«صابون الباباي»**، **«صابون لبان الذكر»**، **«صابون الكركم»** *(تجنّب «بلبان ذكر / بكركم»)*.
> - **يُمنع** إدراج أي ادعاءات طبية أو علاجية في الصور أو البرومبتات.
> - **تنبيه فحص الحروف العربية:** نماذج الصور (حتى Nano Banana Pro) قد تقلب أو تدمج بعض الحروف العربية أو تُنتج أرقامًا خاطئة مثل `1000` بدل `100%` أو حروفًا إنجليزية مشوّهة (`JABAE` / `AHABT`)؛ **افحص كل صورة بعينك حرفًا بحرف، ولا تعتمد النصوص الصغيرة وقوائم `INCI` إلا من ملفات `SVG`/طباعة متجهة حقيقية.**

---

## 2. دليل اتساق الصور داخل Google Flow (Reference Locking)

1. ارفع **`assets/references/asala-al-jabal-poster.jpg`** كمرجع رئيسي **للإضاءة والخامات وشكل القوالب**.
2. بعد توليد واعتماد **شعار الختم** (أو استخدام `assets/brand/generated/asala-logo-seal.jpg` بعد إزالة `EST. 2024`)، ارفعه كصورة مرجعية ثانية **لتثبيت النقش اليمني والقمم الجبلية**.
3. فعّل خيار **Consistent Style / Reference Image** وأعد استخدام نفس **الجملة البصرية للإضاءة** (`Warm golden-hour side light, Yemeni stone slab, terracotta mud wall #A65D3B, linen cream cloth #F4EDE2`).
4. **نصيحة للنصوص الدقيقة والطباعة:** للتغليف والملصقات الخلفية والقرطاسية (`A4`، بطاقة، ظرف، فاتورة)، ولّد في Flow **خلفية/موكبًا فارغًا من النصوص الصغيرة** ثم أضف النصوص الحقيقية بخط **`Cairo`** داخل ملفات **`SVG` متجهة قابلة للطباعة**.

---

## 3. قائمة البرومبتات التسعة الجاهزة للنسخ في Google Flow (Nano Banana / Pro)

### (أ) شعار / ختم «أصالة الجبل» بنقش يمني (`P1` — `1:1`)
- **الشرح العربي:** شعار دائري بشكل ختم جبلي يمني يدمج قمم الجبال بأغصان السدر وزخرفة هندسية مستوحاة من القمرية اليمنية، بالأخضر الجبلي والذهبي على خلفية ورقية كريمية، مهيّأ للتحويل إلى `SVG`.
- **النسبة:** `1:1` · **الأسلوب:** `Flat Vector-Like Heritage Seal Stamp` · **الألوان:** `#4F5B3D`, `#C69D67`, `#E5C18D`, `#30180C`, `#F4EDE2`.
- **النص الحرفي المطلوب:** `أصالة الجبل` · `ASALAT AL-JABAL` · `AL-KHABT MOUNTAINS • AL-MAHWIT, YEMEN` *(بدون سنة `EST. 2024` ما لم تُعتمد سنة التأسيس رسميًا)*.
- **تنبيه فحص الحروف العربية:** تأكد من اتصال حروف `أ ص ا ل ة` و`ا ل ج ب ل` وعدم سقوط النقطة على `الجبل` أو الخلط بين `خبت` و`حبت`.
- **ملاحظة الاتساق في Flow:** ارفع `asala-al-jabal-poster.jpg` كمرجع لشكل الجبال والمخطوطة فقط، واطلب خلفية ورقية مسطحة دون ظل.

```text
Minimal luxury circular heritage emblem seal logo for "أصالة الجبل | ASALAT AL-JABAL", a natural handmade soap brand from Al-Khabt mountains in Al-Mahwit, Yemen. Centered layered sharp mountain peaks flanked by two delicate sidr botanical leaves, framed by a clean circular ring featuring subtle traditional Yemeni geometric architectural pattern (inspired by Yemeni qamariya and terraced mountain stonework). Crisp readable Arabic calligraphy in the center reading exactly "أصالة الجبل" above refined serif capital Latin lettering reading exactly "ASALAT AL-JABAL", and clean small arc lettering "AL-KHABT, AL-MAHWIT • YEMEN". Do NOT include any founding year or "EST." text. Color palette strictly: Mountain Green #4F5B3D, Mountain Gold #C69D67 with highlight #E5C18D, Espresso Ink #30180C accents, on a flat clean warm Linen Cream paper background #F4EDE2. Flat crisp vector-style graphic presentation, symmetrical, high contrast, print-ready edges, generous clear space margin.
```
**Negative Prompt:**
```text
photorealistic mockup, 3d bevel shadows, embossing paper creases, gradient noise, cluttered ornaments, founding year, EST 2024, gibberish Arabic, broken Arabic letters, misspelled English, watermark, medical cross, clinical icons, modern neon colors, blurry edges
```

---

### (ب) صورة بطلة (Hero) للأنواع الأربعة معًا (`P2` — `3:4`)
- **الشرح العربي:** تكوين بطولي جديد ومختلف عن البوستر القديم يعرض الأنواع الأربعة معًا بوضوح تام ومكوّناتها الخام على حجر يمني وخشب ريفي، مع إطلالة خافتة لمدرجات الخبت/المحويت.
- **النسبة:** `3:4` · **الأسلوب:** `Editorial Luxury Product Photography` · **الألوان:** `#4F5B3D`, `#E2A829`, `#B46245`, `#5A3928`, `#C69D67`, `#A65D3B`, `#F4EDE2`.
- **النص الحرفي المطلوب:** `أصالة الجبل` · `ASALAT AL-JABAL` · `صابون السدر` · `صابون الباباي` · `صابون لبان الذكر` · `صابون الكركم` *(أو توليدها بدون نصوص أصناف وإضافتها لاحقًا بخط `Cairo`!)*.
- **تنبيه فحص الحروف العربية:** افحص صياغة «صابون لبان الذكر» و«صابون الكركم» (وليس «بلبان ذكر/بكركم») وتهجئة كل حرف.
- **ملاحظة الاتساق في Flow:** ارفع `asala-logo-seal.jpg` + `homemade-soap-samples.jpg` مع توجيه صريح بتغيير زاوية التصوير عن البوستر القديم.

```text
New original high-end editorial hero photograph (fresh diagonal tiered composition, NOT copying the previous poster layout) displaying all four natural handmade soaps of "أصالة الجبل | ASALAT AL-JABAL" crafted in Al-Khabt, Al-Mahwit, Yemen. Arranged at varied heights on stacked rough Yemeni limestone slabs, a rustic carved wooden tray, and draped Linen Cream cloth #F4EDE2 with soft terracotta clay vessels #A65D3B and hints of sunlit green Yemeni terraced mountain scenery softly blurred in the far background. Each bar features the crisp embossed mountain seal logo:
(1) "صابون السدر | SIDR SOAP": matte dark Mountain Green rectangular bar #4F5B3D with fresh green sidr leaves and a clay bowl of sidr powder.
(2) "صابون الباباي | PAPAYA SOAP": oval translucent golden yellow glycerin bar #E2A829 backlit slightly, beside ripe coral papaya slices #D96B38 with black seeds.
(3) "صابون لبان الذكر | FRANKINCENSE SOAP": oval translucent reddish-amber copper bar #B46245 beside scattered raw honey-gold frankincense resin tears.
(4) "صابون الكركم | TURMERIC SOAP": oval rich dark espresso-brown bar #5A3928 illuminated so brown grain stays visible, beside fresh sliced turmeric roots and warm golden turmeric powder #C87D20.
Warm golden-hour side light, crisp shadows, natural tiny water droplets, ample clean upper negative space in warm sand #DECBB1 for brand logo overlay (keep labels minimal and accurate, exact text "أصالة الجبل" / "ASALAT AL-JABAL"). Photorealistic, shot on 50mm lens, f/4.
```
**Negative Prompt:**
```text
exact copy of reference poster, plastic cling wrap, shrink wrap wrinkles, camera flash glare, pure black unreadable soap bars, misspelled Arabic, "بلبان ذكر", "بكركم", gibberish text, watermark, smartphone timestamp, medical imagery, acne before-after, cold sterile white studio
```

---

### (ج-1) صورة منتج منفردة — صابون السدر الأخضر (`P3` — `1:1`)
- **الشرح العربي:** لقطة ماكرو لصابون السدر الأخضر الجبلي مع أوراق ومسحوق السدر وفخار يمني وإضاءة دافئة.
- **النسبة:** `1:1` · **الأسلوب:** `Macro Studio Product Photography` · **الألوان:** `#4F5B3D`, `#817857`, `#C69D67`, `#A65D3B`, `#F4EDE2`.
- **النص الحرفي المطلوب (محفورًا على القالب فقط):** `أصالة الجبل` · `ASALAT AL-JABAL`.
- **تنبيه فحص الحروف:** تأكد من وضوح الختم على السطح الخشن دون تآكل حرف «ص» أو «ج».
- **ملاحظة الاتساق في Flow:** ثبّت مرجع `asala-logo-seal.jpg` و`asala-solo-sidr.jpg`.

```text
Macro luxury editorial studio photograph of a single natural handmade Sidr soap bar from "أصالة الجبل | ASALAT AL-JABAL", Al-Khabt, Al-Mahwit, Yemen. Matte rectangular artisan bar in rich Mountain Green #4F5B3D with subtle natural herbal flecks, embossed cleanly on its front face with the golden-edged mountain seal reading exactly "أصالة الجبل" above "ASALAT AL-JABAL". Placed on a rough grey-sand Yemeni stone slab alongside fresh green sidr leaves on twigs, a small terracotta clay dish filled with finely milled green sidr powder, folded Linen Cream cloth #F4EDE2, and delicate water droplets. Warm golden-hour side light, softly blurred terracotta plaster wall #A65D3B with clay jars behind, sharp natural soap texture, photorealistic, 85mm lens.
```
**Negative Prompt:**
```text
plastic wrap, cling film, glossy jelly look, neon green, broken Arabic letters, gibberish embossing, harsh flash reflections, watermark, phone camera date stamp, floating text overlays, medical badges
```

---

### (ج-2) صورة منتج منفردة — صابون الباباي الأصفر (`P4` — `1:1`)
- **الشرح العربي:** لقطة قريبة تبرز شفافية صابون الباباي الأصفر الذهبي بلمسة إضاءة خلفية لطيفة وشرائح بابايا طازجة.
- **النسبة:** `1:1` · **الأسلوب:** `Backlit Macro Product Photography` · **الألوان:** `#E2A829`, `#D96B38`, `#DECBB1`, `#A65D3B`, `#F4EDE2`.
- **النص الحرفي المطلوب (محفورًا على القالب):** `أصالة الجبل` · `ASALAT AL-JABAL`.
- **تنبيه فحص الحروف:** تأكد من عدم تشويه الشفافية للحروف العربية داخل القالب.
- **ملاحظة الاتساق في Flow:** نفس خامات `P3` وإضاءة الساعة الذهبية مع زاوية إضاءة جانبية-خلفية لإظهار التوهّج.

```text
Macro luxury editorial studio photograph of a single natural handmade Papaya glycerin soap bar from "أصالة الجبل | ASALAT AL-JABAL", Al-Khabt, Al-Mahwit, Yemen. Smooth oval translucent bar in luminous golden yellow amber #E2A829, resting on a rustic low wooden board, warmly backlit to reveal crystal-like honey translucency. Front face cleanly embossed with the mountain peak logo reading exactly "أصالة الجبل" above "ASALAT AL-JABAL". Styled with fresh ripe papaya slices displaying coral-orange flesh #D96B38 and glossy black seeds, tiny water droplets, folded Warm Sand linen cloth #DECBB1, and softly blurred Yemeni terracotta pottery #A65D3B in the background. Warm golden-hour lighting, photorealistic, crisp focus, 85mm lens.
```
**Negative Prompt:**
```text
plastic cling wrap, cloudy dull plastic look, fluorescent orange, sweaty glycerin dew bubbles, broken Arabic letters, misspelled English, whitening cream claims, watermark, cold white studio
```

---

### (ج-3) صورة منتج منفردة — صابون لبان الذكر الأحمر/الكهرماني (`P5` — `1:1`)
- **الشرح العربي:** لقطة فاخرة تبرز اللون الأحمر الكهرماني العميق لصابون لبان الذكر مع فصوص راتنج لبان خام وإضاءة خلفية دافئة.
- **النسبة:** `1:1` · **الأسلوب:** `Backlit Quiet Luxury Product Photography` · **الألوان:** `#B46245`, `#C69D67`, `#F4EDE2`, `#A65D3B`.
- **النص الحرفي المطلوب (محفورًا على القالب):** `أصالة الجبل` · `ASALAT AL-JABAL`.
- **تنبيه فحص الحروف:** تحقق من وضوح «أصالة الجبل» على الانحناء البيضاوي.
- **ملاحظة الاتساق في Flow:** ارفع `asala-solo-frankincense.jpg` كمرجع لإضاءة العمق الكهرماني.

```text
Macro luxury editorial studio photograph of a single natural handmade Frankincense glycerin soap bar from "أصالة الجبل | ASALAT AL-JABAL", Al-Khabt, Al-Mahwit, Yemen. Smooth oval translucent bar in deep reddish-amber copper #B46245 resting on a rough Yemeni limestone slab, gently backlit by warm golden-hour sunlight to glow warmly along its curved edges. Cleanly embossed on top with the mountain seal logo reading exactly "أصالة الجبل" above "ASALAT AL-JABAL". Surrounded by raw honey-gold and amber frankincense resin tears (Boswellia) scattered on the stone and inside a small terracotta dish, fine water droplets, draped Linen Cream cloth #F4EDE2, and warm earthy terracotta background #A65D3B softly out of focus. Photorealistic, quiet luxury, 85mm lens.
```
**Negative Prompt:**
```text
plastic cling wrap, bright candy red, opaque muddy brown, broken Arabic text, garbled embossing, harsh flash hotspot, watermark, medical botox imagery, perfume bottle clutter
```

---

### (ج-4) صورة منتج منفردة — صابون الكركم البني الداكن (`P6` — `1:1`)
- **الشرح العربي:** لقطة واضحة تضبط إضاءة صابون الكركم البني الإسبريسو الداكن (اللون العلمي الطبيعي لتفاعل الكركمين مع قلوية الصابون) دون أن يتحول إلى أسود ميت، مع جذور ومسحوق كركم.
- **النسبة:** `1:1` · **الأسلوب:** `Directional Side-Lit Macro Photography` · **الألوان:** `#5A3928`, `#C87D20`, `#F4EDE2`, `#A65D3B`.
- **النص الحرفي المطلوب (محفورًا على القالب):** `أصالة الجبل` · `ASALAT AL-JABAL`.
- **تنبيه فحص الحروف:** انتبه لئلا تضيع الحروف الغائرة بسبب قتامة القالب البني.
- **ملاحظة الاتساق في Flow:** ارفع `asala-solo-turmeric.jpg` كمرجع لضبط درجة الإضاءة البنية.

```text
Macro luxury editorial studio photograph of a single natural handmade Turmeric soap bar from "أصالة الجبل | ASALAT AL-JABAL", Al-Khabt, Al-Mahwit, Yemen. Smooth oval rich dark espresso-bronze brown bar #5A3928 (authentic curcumin hue in alkaline handmade soap) placed on a warm sandstone slab. Illuminated carefully by soft directional golden-hour side light plus gentle warm bounce fill so the deep brown sheen and crisp embossed mountain seal reading exactly "أصالة الجبل" above "ASALAT AL-JABAL" stay completely legible (never pure black). Styled with fresh raw turmeric rhizomes sliced open showing vivid orange-gold interiors, a small mound of warm golden turmeric powder #C87D20, edge of a rustic wooden spoon, folded Linen Cream cloth #F4EDE2, and softly blurred terracotta wall #A65D3B. Photorealistic, 85mm lens.
```
**Negative Prompt:**
```text
pitch black soap bar, charcoal confusion, bright fake yellow neon bar, plastic wrap, broken Arabic embossing, messy yellow powder stains on cloth, harsh flash, watermark, acne medical claims
```

---

### (د) تغليف وعلبة الصندوق الرباعي «مجموعة أصالة الجبل» (`P7` — `4:3`)
- **الشرح العربي:** موكب احترافي لصندوق الهدايا الرباعي المفتوح (4 خانات مفصولة مع حشوة كرافت/رافيا) وغطاء أخضر جبلي بختم ذهبي، وبجانبه علبتان ورقيتان أمامية وخلفية **بنصوص بسيطة واضحة أو مساحات فارغة** لإضافة الـ `SVG` الحقيقي لاحقًا.
- **النسبة:** `4:3` · **الأسلوب:** `Commercial Packaging Mockup Photography` · **الألوان:** `#4F5B3D`, `#C69D67`, `#F4EDE2`, `#DECBB1`, `#30180C`.
- **النص الحرفي المطلوب:** `أصالة الجبل` · `ASALAT AL-JABAL` · `100% NATURAL SOAP` · `AL-KHABT, AL-MAHWIT, YEMEN` *(للتصنيع والطباعة: استخدم المساحات النظيفة لتركيب نصوص `SVG` الحقيقية بخط `Cairo` بما فيها الوزن `100 جم` ورقم الدفعة والتاريخ و`INCI`)*.
- **تنبيه فحص الحروف:** في التجربة الحالية ظهر `1000` بدل `100%` و`AHABT` بدل `KHABT` ونص `INCI` مشوّه! **لا تعتمد نص المكونات المولّد بالذكاء الاصطناعي أبدًا.**
- **ملاحظة الاتساق في Flow:** ارفع `asala-logo-seal.jpg` للغطاء، واطلب **إبقاء ظهر العلبة بنقش تخطيطي خفيف فارغ** لتركيب النص الفعلي.

```text
Commercial sustainable packaging photography mockup for Yemeni handmade soap brand "أصالة الجبل | ASALAT AL-JABAL" from Al-Khabt, Al-Mahwit, Yemen. Centerpiece: an open sturdy kraft-and-linen rigid gift box with 4 clean compartments cushioned with Warm Sand shredded paper #DECBB1 and natural raffia, holding four embossed soap bars clearly distinct in color: matte green Sidr #4F5B3D, oval translucent yellow Papaya #E2A829, oval translucent reddish-amber Frankincense #B46245, and oval dark espresso-brown Turmeric #5A3928. Beside it rests the deep Mountain Green #4F5B3D box lid featuring a crisp matte gold-foil stamped circular mountain seal #C69D67 with subtle Yemeni geometric frame and exact text "أصالة الجبل | ASALAT AL-JABAL". Next to the box stand two textured matte Linen Cream #F4EDE2 carton boxes (front and back mockup views) with color-coded bottom accent stripes (#4F5B3D and #B46245) and minimalist clean blank cream label panels reserved for post-production typography (NO tiny gibberish text, NO fake barcodes, NO garbled Arabic). Arranged on warm travertine stone with linen cloth under soft golden daylight, photorealistic, ultra-clean commercial studio shot.
```
**Negative Prompt:**
```text
gibberish text, fake INCI ingredients, misspelled "AHABT", "JABAE", "1000", deformed barcode, plastic cling wrap, glossy cheap cardboard, harsh shadows, watermark, medical symbols
```

---

### (هـ) مشهد حرفي يمني جبلي من الخبت / المحويت (`P8` — `16:9`)
- **الشرح العربي:** لقطة وثائقية سينمائية دافئة من داخل ورشة صابون نظيفة في مديرية الخبت تطل عبر نافذة قمرية يمنية على القرى الحجرية والمدرجات الجبلية الخضراء وقت الساعة الذهبية.
- **النسبة:** `16:9` · **الأسلوب:** `Documentary Editorial Lifestyle Photography` · **الألوان:** `#4F5B3D`, `#E2A829`, `#B46245`, `#5A3928`, `#A65D3B`, `#F4EDE2`.
- **النص الحرفي المطلوب:** **لا يوجد نص** *(مشهد بصري خالص لقصة المنشأ وغلاف الموقع/الفيسبوك)*.
- **تنبيه فحص الحروف:** تأكد من خلو المشهد من أي لوحات نصية مشوّهة، ومن واقعية العمارة اليمنية الجبلية (حجر ومدرجات وقمرية).
- **ملاحظة الاتساق في Flow:** ارفع `asala-yemen-khabt-craft.jpg` كمرجع لإبقاء نفس نافذة القمرية ومزاج الساعة الذهبية إن أردت سلسلة لقطات.

```text
Cinematic documentary wide photograph inside an authentic spotless artisan handmade soap workshop in Al-Khabt District, Al-Mahwit Governorate, Yemen. Through a large traditional Yemeni arched stone window topped with delicate white gypsum qamariya tracery, sunlit green terraced mountain slopes and traditional stone highland villages appear in soft golden-hour morning mist. Inside on a sturdy scrubbed wooden workbench: four wooden curing racks holding freshly cut handmade soap bars stamped with a minimal geometric mountain seal in four distinct hues (olive green Sidr #4F5B3D, golden yellow Papaya #E2A829, reddish-amber Frankincense #B46245, dark brown Turmeric #5A3928). Handmade Yemeni terracotta clay bowls hold dried sidr leaves and green powder, fresh halved papaya, honey frankincense resin tears, and turmeric roots, alongside amber glass oil bottles, a clean stainless steel pitcher, and a folded Linen Cream cloth #F4EDE2. Warm directional daylight, rich stone and terracotta #A65D3B textures, authentic highland Yemeni atmosphere, shot on 35mm lens, shallow depth of field, NO text overlays.
```
**Negative Prompt:**
```text
text, logos, watermarks, messy dirty workshop, hazardous industrial chemicals, plastic buckets clutter, Saudi desert dunes, modern glass skyscrapers, artificial blue LED lighting, people with deformed hands
```

---

### (و) صورة سوشيال عمودية — ريلز / ستوري / واتساب (`P9` — `9:16`)
- **الشرح العربي:** تصميم عمودي مخصّص لحالات واتساب والريلز وتيك توك، يُظهر يدًا أو مشهدًا قريبًا للمنتج والماء والكتان مع مساحة علوية وسفلية نظيفة تمامًا لإضافة عنوان `Cairo` وسعر الريال اليمني لاحقًا.
- **النسبة:** `9:16` · **الأسلوب:** `Vertical Social Editorial Photography` · **الألوان:** `#4F5B3D`, `#E2A829`, `#B46245`, `#5A3928`, `#C69D67`, `#F4EDE2`, `#DECBB1`.
- **النص الحرفي المطلوب:** **مساحة فارغة للنص** *(يُضاف نص `أصالة الجبل` + «من جبال الخبت… نقاء يدوم» + السعر بالريال اليمني في كانفا/كاب كات/SVG بخط `Cairo` لضمان سلامة الحروف 100%)*.
- **تنبيه فحص الحروف:** تجنّب توليد الأسعار أو نصوص الواتساب داخل الصورة نفسها؛ أضفها بطبقة نصية حقيقية.
- **ملاحظة الاتساق في Flow:** ارفع `asala-yemen-khabt-craft.jpg` أو `asala-logo-seal.jpg` لتثبيت نغمة الألوان والضوء.

```text
Vertical 9:16 editorial social-media lifestyle photograph for Yemeni natural soap brand "أصالة الجبل | ASALAT AL-JABAL". Centered in the middle third: a minimalist stack of the four distinct handmade soap bars (olive green rectangular Sidr #4F5B3D, golden translucent oval Papaya #E2A829, reddish-amber translucent oval Frankincense #B46245, rich dark brown oval Turmeric #5A3928) resting on a wet carved Yemeni limestone pedestal surrounded by small fresh sprigs of sidr leaves, one sliced papaya wedge, frankincense resin tears, and turmeric root slice. Soft warm sunlight streaming across a smooth Linen Cream and Warm Sand plaster background (#F4EDE2 to #DECBB1) with delicate leaf shadows. Leave generous clean, uncluttered empty negative space in the upper third and lower quarter strictly reserved for Arabic headline text and contact button overlay added later. Quiet luxury, fresh water droplets, photorealistic, vertical smartphone framing, f/2.8, NO text inside image.
```
**Negative Prompt:**
```text
text, Arabic letters, English words, prices, phone numbers, WhatsApp icons, watermarks, plastic wrap, harsh flash, neon colors, crowded busy background, distorted soap shapes, medical promises
```

---

## 4. جدول مقارنة وتقييم الصور المولّدة فعليًا (`assets/brand/generated/`)

> **أداة التوليد:** **`generate_image` المدمجة في Antigravity** (ليست من Google Flow MCP).  
> **منهجية التقييم:** تمت **معاينة كل صورة بصريًا** بعد التوليد، والدرجة من **`10`** لكل معيار (المجموع من **`60`**).

| الصورة | الأبعاد / الحجم | الهوية والألوان (`/10`) | تمييز الأنواع (`/10`) | سلامة النص ع/E (`/10`) | الواقعية (`/10`) | ملاءمة اليمن/الخبت (`/10`) | القابلية تسويقيًا (`/10`) | المجموع (`/60`) | القرار والتوجيه لـ Google Flow |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **`asala-yemen-khabt-craft.jpg`** | `1344×756` (`885.8 KB`) | **10** | **9.5** | **10** *(بلا نص مشوّه)* | **9.5** | **10** *(قمرية + مدرجات + قرية حجرية)* | **9.5** | **58.5** | **✅ الأفضل على الإطلاق (المعتمدة للقصه والغلاف)** — فقط يُشار لاحقًا أن شكل القوالب الأربعة فيها مستطيل موحّد. |
| **`asala-solo-frankincense.jpg`** | `1024×1024` (`778.8 KB`) | **9.5** | **10** | **9.5** *(أصالة الجبل / ASALAT AL-JABAL سليمة)* | **10** | **9.0** | **9.5** | **57.5** | **✅ معتمدة فورًا** — إضاءة خلفية كهرمانية ممتازة وفصوص لبان واقعية جدًا. |
| **`asala-solo-sidr.jpg`** | `1024×1024` (`790.7 KB`) | **9.5** | **10** | **9.5** *(واضحة وسليمة)* | **9.5** | **9.5** | **9.5** | **57.5** | **✅ معتمدة فورًا** — خضرة السدر الجبلي وملمس الحجر والمسحوق مقنعة جدًا. |
| **`asala-solo-papaya.jpg`** | `1024×1024` (`738.9 KB`) | **9.5** | **10** | **9.5** *(واضحة وسليمة)* | **9.5** | **9.0** | **9.5** | **57.0** | **✅ معتمدة فورًا** — شفافية الباباي الذهبية وبذور الفاكهة واقعية جدًا. |
| **`asala-solo-turmeric.jpg`** | `1024×1024` (`783.0 KB`) | **9.5** | **9.5** | **9.5** *(واضحة وسليمة)* | **9.5** | **9.0** | **9.0** | **56.0** | **✅ معتمدة فورًا** — نجحت في إظهار البني الإسبريسو الدافئ بدل السواد الميت. |
| **`asala-logo-seal.jpg`** | `1024×1024` (`703.0 KB`) | **9.5** | **8.0** *(عنصر شعار)* | **8.5** *(النص سليم لكن ظهر `EST. 2024` غير مؤكد)* | **9.0** | **9.5** *(نقش يمني واضح)* | **8.5** | **53.0** | **⚠️ ممتازة كمرجع — أعد توليدها/حوّلها لـ `SVG` بالبرومبت `P1`** لإزالة `EST. 2024` واستخراج نسخة `Vector` نظيفة للطباعة والأختام. |
| **`asala-hero-four-soaps.jpg`** | `864×1152` (`826.9 KB`) | **9.0** | **9.5** | **8.0** *(سليم لكن بقي «بلبان ذكر/بكركم» دون توحيد)* | **9.0** | **7.5** *(مكرّر للبوستر المرجعي ولا يبرز الخبت)* | **8.0** | **51.0** | **🔁 يُوصى بإعادة التوليد في Flow بالبرومبت `P2`** — لأن الصورة جاءت شبه نسخة مطابقة لـ `asala-al-jabal-poster.jpg` ولم تُضف إيحاء المدرجات أو توحيد أسماء الأنواع. |
| **`asala-packaging-quad-box.jpg`** | `1152×864` (`834.2 KB`) | **9.5** | **9.5** | **4.0** *(أخطاء: `1000`، `AHABT`، `JABAE/JABAI`، `Al-Rhabt`، `INCI` مشوّه)* | **9.0** | **8.5** | **6.5** *(بصريًا مذهلة، نصيًا غير جاهزة)* | **47.0** | **🔁 يُوصى بإعادة التوليد في Flow بالبرومبت `P7` (موكب فارغ) + تركيب نصوص `SVG` حقيقية بخط `Cairo`** قبل أي نشر تجاري أو طباعة. |

### خلاصة الاختيار والقرارات:
- **أفضل صورة شاملة (`58.5/60`):** [`asala-yemen-khabt-craft.jpg`](../../assets/brand/generated/asala-yemen-khabt-craft.jpg) — تُجسّد هوية **اليمن – مديرية الخبت (المحويت)** والألوان الأربعة بواقعية سينمائية عالية.
- **مجموعة الصور الفردية المعتمدة (`56–57.5/60`):** الأربع صور (`sidr`، `papaya`، `frankincense`، `turmeric`) متسقة بصريًا وسليمة نصيًا وجاهزة للاستخدام في الكتالوج وواتساب وفيسبوك/إنستغرام.
- **أولوية إعادة التوليد في Google Flow (Nano Banana Pro):**
  1. **`P7` (التغليف الرباعي)** — بسبب تشوّه النصوص الدقيقة على العبوات الورقية (`1000` / `AHABT` / `INCI`).
  2. **`P2` (صورة Hero)** — للحصول على تكوين جديد يربطها بجبال الخبت ويوحّد تسمية «صابون لبان الذكر / الكركم».
  3. **`P1` (الشعار/الختم)** — لإزالة `EST. 2024` ثم **إعادة رسمه كـ `SVG` متجه حقيقي**.
  4. **`P9` (صورة سوشيال `9:16`)** — لم تُولّد ضمن الدفعة الأولى (الدفعة غطت 8 صور)، فاستخدمها مباشرةً في Flow للريلز والستوري.

---

## 5. فجوة تنفيذ مخرجات `SVG` القابلة للطباعة (من `soap-prompt-final.txt`)

يلتزم المشروع في المرحلة التصميمية التالية بتحويل الهوية البصرية من صور مولّدة/موكبات نقطية إلى **ملفات `SVG` حقيقية قابلة للطباعة** بخط **`Cairo`** وبلوحة `#4F5B3D` / `#C69D67` / `#F4EDE2`:
- [ ] شعار ختم الجبل بالنقش اليمني بعدة نسخ (`SVG`: ملون، ذهبي على داكن، أحادي، وأيقونة ختم صابون مبسّطة).
- [ ] قرطاسية رسمية `SVG/PDF`: ورقة رسمية **`A4`**، **بطاقة عمل**، **ظرف مراسلات**، و**نموذج فاتورة** (بالريال اليمني دون ادعاءات علاجية).
- [ ] قوالب تغليف **`SVG`** للأنواع الأربعة (**أمامي وخلفي**) متضمنة: الوزن الصافي (`100 جم`)، رقم الدفعة، تاريخ الإنتاج/الانتهاء، `INCI`، و«صُنع في اليمن — مديرية الخبت، محافظة المحويت».
- [ ] سكربت تحقق آلي (`src/`) لفحص سلامة ملفات `SVG`، الترميز، الأبعاد، وتوحيد الأكواد اللونية قبل إرسالها لمطابع صنعاء/الحديدة.
