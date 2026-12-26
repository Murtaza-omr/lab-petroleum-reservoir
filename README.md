# LAB 32 — مختبر هندسة النفط والمكامن
# LAB 32 — Petroleum & Reservoir Engineering Lab

**المطور مرتضى / Developer Mortada** · Developer: MURTAZA · MURTAZA ENGINEERING & TECHNOLOGY LABS

🔗 المعاينة Live preview: https://murtaza-omr.github.io/lab-petroleum-reservoir/
📦 المستودع Repository: https://github.com/Murtaza-omr/lab-petroleum-reservoir
🧪 المنصة الموحدة Unified labs platform: https://murtaza-omr.github.io/murtaza-engineering-labs/
🏠 منصة المطور مرتضى Mortada Platform: https://murtaza-omr.github.io/

## العربية
مختبر جامعي تفاعلي ثنائي اللغة (عربي RTL / إنجليزي) بحسابات حقيقية بوحدات حقلية ولوحة تحكم حية من 12 مؤشراً ومساعد صابونة AI:
1. **تدفق دارسي الشعاعي والإنتاجية وIPR فوغل**: `q = 0.00708·k·h·(pe−pwf)/(μ·Bo·(ln(re/rw)+S))`، مؤشر إنتاجية `J=q/Δp`، وفوغل `q/qmax=1−0.2(pwf/pr)−0.8(pwf/pr)²` لمكمن مشبع تحت ضغط الفقاعة، وIPR مركّب قياسي موسوم عند `pr>pb` (خطي J فوق pb + فوغل تحته؛ تنبيه عند `pwf≥pr`؛ `qmax` اشتقاق موسوم من J).
2. **OOIP الحجمي وعامل الاستخلاص**: `OOIP=7758·A·h·φ·(1−Swc)/Boi`، عامل استخلاص حالي من Np، وإنتاج متبقٍّ حتى هدف RF — نموذج مبسط موسوم بلا تدفق مائي ولا غطاء غازي.
3. **منحنيات انحدار آربس**: أسي/قطعي/توافقي، `q(t)` وNp بصيغ مغلقة دقيقة لكل نوع، زمن الوصول للمعدل الاقتصادي qe وEUR حتى qe (30.4375 يوم/شهر موسوم).
4. **اختبار بئر هورنر**: `k=162.6·q·Bo·μ/(m·h)`، سكين `S=1.151[(p1hr−pwf)/m−log10(k/(φμct·rw²))+3.23]`، وp* ونصف قطر تحقيق تقريبيان موسومان بمعاملاتهما.
5. **نفاذية نسبية كوري وكسر تدفق**: `krw=krw0·Swn^nw`، `kro=kro0·(1−Swn)^no`، `fw=1/(1+(kro·μw)/(krw·μo))` بلا جاذبية/ضغط شعري (مبسط موسوم)، نقطة تساوي ونسبة حركة طرفية.
6. **تحليل إنتاج CSV صارم**: ترويسة `month,rate` (مسافات حول الفاصلة مقبولة)، أشهر متتالية بلا فجوات/تكرار، قيم موجبة منتهية، رفض NaN/Infinity/نصوص/أعمدة زائدة؛ ملاءمة انحدار أسي على ln q (Di, qi, R²) وتوقع 12 شهراً وEUR متبقٍّ حتى qe. العيّنة الافتراضية اصطناعية موسومة.

تصدير CSV/JSON موسوم بالنماذج، رسم canvas لكل قسم، سجل أحداث، أنيميشن بطل متحرك فوراً على الهاتف، صابونة AI بإجابات محلية من البيانات الحية وأسئلة عامة عبر خادم صابونة (بلا حقل مفتاح API). النماذج المبسطة موسومة وحدودها موثقة داخل الصفحة وفي `docs/MODEL_LIMITS.md`.

⚠️ **تنبيه تعليمي**: هذا المختبر للتعليم فقط — لا تصميم آبار، لا تقييم احتياطي رسمي، لا قرارات سلامة أو تشغيل.

### طريقة الاستخدام
1. افتح رابط المعاينة.
2. غيّر أي مدخل في الأقسام الستة — تتحدث النتائج ولوحة التحكم والرسم فوراً؛ المدخل الخاطئ يمسح النتائج القديمة ويعرض رسالة.
3. في قسم تحليل الإنتاج الصق أو استورد CSV بترويسة `month,rate` و5 صفوف على الأقل بأشهر متتالية (العيّنة الافتراضية اصطناعية موسومة).
4. صدّر JSON/CSV من اللوحة، واسأل صابونة AI (الكرة الحمراء) عن أي قسم أو عن أرقامك الحالية.
5. بدّل اللغة من الأعلى (العربية / English).

### قيم مرجعية للتحقق (الافتراضيات)
q دارسي ≈ 1481.3 STB/d، J ≈ 2.96، qmax فوغل ≈ 4608.4، OOIP ≈ 29.79 MMSTB وRF ≈ 16.8%، EUR آربس القطعي ≈ 590,787 STB عند 86.8 شهراً، k هورنر = 78.05 mD وسكين ≈ 0.837، fw كوري ≈ 65.8%، Di ملائم للعيّنة = 0.0600/شهر وR² ≈ 1.000.

## English
A bilingual (Arabic RTL / English) interactive university lab with real field-unit calculations, a live 12-indicator dashboard and Sabouna AI assistant:
1. **Radial Darcy flow, productivity & Vogel IPR**: `q = 0.00708·k·h·(pe−pwf)/(μ·Bo·(ln(re/rw)+S))`, `J=q/Δp`, Vogel `q/qmax=1−0.2(pwf/pr)−0.8(pwf/pr)²` for a saturated reservoir below bubble point, plus the labelled standard composite IPR when `pr>pb` (linear J above pb + Vogel below; warning at `pwf≥pr`; `qmax` labelled derivation from J).
2. **Volumetric OOIP & recovery factor**: `OOIP=7758·A·h·φ·(1−Swc)/Boi`, current recovery factor from Np, remaining production to a target RF — labelled simplified model with no water influx and no gas cap.
3. **Arps decline curves**: exponential/hyperbolic/harmonic, exact closed-form `q(t)` and Np per type, time to economic limit qe and EUR to qe (30.4375 days/month labelled).
4. **Horner well test**: `k=162.6·q·Bo·μ/(m·h)`, skin `S=1.151[(p1hr−pwf)/m−log10(k/(φμct·rw²))+3.23]`, labelled approximate p* and radius of investigation with coefficients stated.
5. **Corey relative permeability & fractional flow**: `krw=krw0·Swn^nw`, `kro=kro0·(1−Swn)^no`, `fw=1/(1+(kro·μw)/(krw·μo))` without gravity/capillary pressure (labelled simplified), crossover and endpoint mobility ratio.
6. **Strict production CSV analysis**: `month,rate` header (spaces around the comma accepted), consecutive months with no gaps/duplicates, positive finite values, NaN/Infinity/text/extra columns rejected; exponential-decline fit on ln q (Di, qi, R²), 12-month forecast and remaining EUR to qe. The default sample is labelled synthetic.

Model-labelled CSV/JSON export, a canvas chart per section, event log, hero animation that moves immediately on phones, and Sabouna AI with local live-data answers plus general questions via the Sabouna server (no API-key field). Simplified models are labelled with documented limits in the page and `docs/MODEL_LIMITS.md`.

⚠️ **Educational warning**: this lab is for learning only — not well design, not an official reserves assessment, not safety or operations decisions.

### How to use
1. Open the live preview link.
2. Change any input in the six sections — results, dashboard and charts update instantly; invalid input clears stale results and shows a message.
3. In the production section paste or import CSV with header `month,rate` and at least 5 consecutive-month rows (the default sample is labelled synthetic).
4. Export JSON/CSV from the dashboard, and ask Sabouna AI (the red ball) about any section or your current numbers.
5. Switch language at the top (العربية / English).

### Reference check values (defaults)
Darcy q ≈ 1481.3 STB/d, J ≈ 2.96, Vogel qmax ≈ 4608.4, OOIP ≈ 29.79 MMSTB with RF ≈ 16.8%, hyperbolic Arps EUR ≈ 590,787 STB at 86.8 months, Horner k = 78.05 mD and skin ≈ 0.837, Corey fw ≈ 65.8%, sample fitted Di = 0.0600/month with R² ≈ 1.000.

## Contact / للتواصل
Instagram: https://instagram.com/hd34 (@hd34) · Phone / WhatsApp: [+17633422732](tel:+17633422732) | [+447576061496](tel:+447576061496)

Developer Mortada / المطور مرتضى — MIT License (see `LICENSE`).
