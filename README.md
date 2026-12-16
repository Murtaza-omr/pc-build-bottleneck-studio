# استوديو تجميعة الحاسوب وفحص عنق الزجاجة | PC Build & Bottleneck Studio

**المبرمج مرتضى / Programmer Mortada**

رابط المعاينة / Preview: https://murtaza-omr.github.io/pc-build-bottleneck-studio/

## الوصف
أداة عربية/إنجليزية كاملة لبناء تجميعة حاسوب حقيقية قطعة قطعة: 14 معالجاً و15 بطاقة رسوم (منها RTX 4060 Ti بنسختي 8GB و16GB) و12 لوحة أم (منها لوحتا ITX) بمواصفات منشورة (مقبس، أنوية، TDP وحد الطاقة الحقيقي PPT/PL2، TGP، VRAM)، مع فحص توافق حقيقي (مقبس، نوع رام، خلوص كيس، مبرد، طاقة، NVMe، شاشة)، وحساب عنق الزجاجة وFPS التقديري والحمل الكهربائي وعرض نطاق الرام والكلفة — كلها من مدخلات المستخدم، بلا أسعار مخترعة (الأسعار يدخلها المستخدم بنفسه).

## الفكرة ولماذا نادرة بالعربي
أدوات مثل PCPartPicker وحاسبات Bottleneck منتشرة في أمريكا وأوروبا لكنها إنجليزية فقط تقريباً، ولا توجد نسخة عربية RTL كاملة تجمع التوافق والطاقة وعنق الزجاجة والكلفة بمنهجية معلنة ومساعد ذكاء اصطناعي (صابونة AI) يجيب عن تجميعة المستخدم نفسها. هذا المشروع يسد تلك الفجوة.

## طريقة الاستخدام (عربي)
1. افتح رابط المعاينة — لوحة التحكم في الصدارة تعرض درجة التوازن وFPS التقديري والحمل وهامش PSU وأخطاء التوافق لحظياً.
2. في تبويب «البناء» اختر القطع (معالج، بطاقة، لوحة، رام، كيس، مبرد، NVMe، PSU، شاشة) أو طبّق تجميعة جاهزة (اقتصادية/متوسطة/عالية/محطة عمل).
3. أدخل أسعارك بنفسك وميزانيتك وعملتك (دينار/دولار) وساعات اللعب وسعر الكهرباء.
4. راجع تبويب «التوافق» لأي خطأ أو تحذير قبل الشراء، وتبويب «المنهجية» لكل الصيغ.
5. أزرار «حفظ التجميعة» و«تصدير JSON» و«استيراد JSON» في تبويب «البناء»؛ قارن التجميعات المحفوظة في تبويب «المحفوظة»، وزر طباعة التقرير أعلى الصفحة.
6. اضغط كرة صابونة AI الحمراء لسؤالها عن تجميعتك الحالية أو المشروع.

## How to use (English)
1. Open the preview link — the dashboard leads with balance score, estimated FPS, power load, PSU headroom and compatibility errors, live.
2. In the **Build** tab pick parts (CPU, GPU, board, RAM, case, cooler, NVMe, PSU, monitor) or apply a preset (Budget / Mid-range / High-end / Workstation).
3. Enter your own prices, budget, currency (IQD/USD), gaming hours and electricity price.
4. Check the **Compatibility** tab for errors/warnings before buying, and **Methodology** for every formula.
5. **Save build**, **Export JSON** and **Import JSON** buttons are in the **Build** tab; compare saved builds in **Saved**, and the print-report button is at the top of the page.
6. Tap the red Sabouna AI ball to ask about your current build or the project.

## المنهجية الكاملة / Methodology (full, matches the code)
- RAM bandwidth GB/s = MT/s × 8 × channels ÷ 1000 (channels = min(sticks, 2); 3 sticks = Flex Mode, part dual/part single); CAS ns = CL × 2000 ÷ MT/s.
- Load W = CPU **PPT/PL2 real power limit** (not TDP: e.g. 7800X3D 162W, 7950X 230W, 13900K/14700K/14900K 253W) + GPU TGP + board 50 + RAM 3/stick + NVMe 8 + fans 3/each + 15 misc; recommended PSU = ceil(load×1.4/50)×50 (a PSU under 100W counts as not entered); wall draw = load ÷ typical efficiency (Bronze .85 / Gold .90 / Platinum .92 / Titanium .94, approximate); electricity/year = wall/1000 × hours/day × 365 × price-per-kWh (kWh price 0 = not entered). Cooler capacity is checked against PPT/PL2 too.
- Bottleneck: required CPU index = GPU index × resolution factor (1080p .80 / 1440p .62 / 3440UW .55 / 4K .42) × quality CPU factor (Low 1.15 / Medium 1.05 / High 1.00 / Ultra 0.90 — lower quality raises CPU demand). CPU bottleneck % = (required − cpuIndex) ÷ required × 100 when cpuIndex < required. Inverse GPU bottleneck: ceiling = cpuIndex × (1/resolution factor) × 0.72; GPU bottleneck % = (ceiling − gpuIndex) ÷ ceiling × 100 when gpuIndex < ceiling. A bottleneck under 5% counts as balanced; balance = 100 − bottleneck %.
- Estimated FPS = fps1440 × (1440p pixels ÷ resolution pixels)^0.85 × quality multiplier (Low 1.55 / Medium 1.28 / High 1.0 / Ultra .74), capped by the CPU fpsCap (×1.15 Low / ×1.05 Medium / ×1.0 High+Ultra), shown as a ±15% range whose top never exceeds CPU cap × 1.15. Frame time ms = 1000 ÷ estimated FPS. Video bandwidth ≈ pixels × Hz × 24 × 1.2 ÷ 1e9 Gbps (over 25.92 Gbps exceeds DP 1.4 and needs DSC or DP 2.1).
- Cost: total = sum of prices you entered (empty = 0, no invented prices); remaining = budget − total; cost per FPS = total ÷ estimated FPS. USD amounts show cents.
- Compatibility also warns on VRAM (8GB enough at 1080p; warn at 1440p/UW if ≤8GB; warn at 4K if <12GB) and on combinations that may need a BIOS update (e.g. 9800X3D on B650/X670E, 5800X3D on B550, Intel 14th-gen on older LGA1700 boards). Board/case/cooler specs are typical chipset/class values — verify your exact model. NVMe read speeds are "up to ≤" figures.
- Performance index is a declared relative methodology: 100 ≈ Ryzen 7 7800X3D (CPU) and RTX 4070 (GPU).

## تنبيه التقدير / Estimate disclaimer
FPS وعنق الزجاجة **تقدير إرشادي بنطاق ±15٪ لا قياس مختبري**، ويعتمدان على اللعبة والإعدادات والتعريفات. أطوال البطاقات تقريبية للمرجعية وتختلف بين الشركات المصنّعة، ومواصفات اللوحات والكيسات والمبردات نموذجية للشريحة/الفئة — تحقق من موديلك الدقيق قبل الشراء. FPS and bottleneck are a **±15% guidance estimate, not a measurement**; GPU lengths are approximate references — verify your exact model before buying.

## التقنية / Tech
ملف `index.html` واحد مكتمل ذاتياً، بلا مكتبات خارجية. ثنائي اللغة عربي RTL / إنجليزي LTR، رسوم canvas متحركة، حفظ محلي localStorage، مساعد صابونة AI (إجابات محلية من بيانات التجميعة + أسئلة عامة عبر خدمة صابونة). Single self-contained `index.html`, no external libraries.

**المبرمج مرتضى / Programmer Mortada**
