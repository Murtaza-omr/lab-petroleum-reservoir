# Model limits — LAB 32 Petroleum & Reservoir Engineering Lab

Developer: MURTAZA — المطور مرتضى / Developer Mortada · MURTAZA ENGINEERING & TECHNOLOGY LABS

**ملخص عربي: تعليمي فقط — لا تصميم آبار، لا تقييم احتياطي رسمي، لا قرارات سلامة أو تشغيل. النماذج المبسطة والتقريبات موسومة داخل الصفحة.
Educational only — not well design, not an official reserves assessment, not safety or operations decisions. Simplified models and approximations are labelled in the page.**

## 1 — Radial Darcy flow, productivity & Vogel IPR
Steady-state, single-phase, homogeneous radial flow; no gravity, no non-Darcy (turbulent) flow, no partial penetration. Field units: k mD, h ft, p psi, μ cP, q STB/d, constant 0.00708. Vogel (1968) is an empirical saturated-reservoir relation valid below bubble point; at `pwf ≥ pr` it does not apply and results are cleared with a warning. `qmax = J·pr/1.8` is a **labelled derivation** (matching the IPR slope at `pwf=pr` to the Darcy J), not a measured AOF. If `pr > pb` the labelled standard composite IPR is used: linear `q=J(pr−pwf)` at `pwf≥pb`, and below pb `q=J(pr−pb)+(J·pb/1.8)·[1−0.2(pwf/pb)−0.8(pwf/pb)²]` with `qmax=J(pr−pb)+J·pb/1.8` (labelled derivation from J).

## 2 — Volumetric OOIP & recovery factor
**Labelled simplified volumetric model**: `OOIP = 7758·A·h·φ·(1−Swc)/Boi` (7758 bbl/acre-ft), constant properties, **no water influx, no gas cap**, no rock/water expansion terms of a full Havlena–Odeh material balance, and no uncertainty range. Recovery factor is simply `Np/OOIP`; remaining production is arithmetic to a user target RF. This is **not** an official reserves assessment or SPE-PRMS classification. Defaults are an educational example, not real field data.

## 3 — Arps decline curves
Empirical decline assuming stable operating conditions; no pressure boundaries, interference, workovers or rate constraints. Exact closed-form cumulative per type (exponential / hyperbolic `b≠0,1` / harmonic), converted with **30.4375 days/month (labelled)**. `b>1` can greatly overstate long-term EUR and is warned. EUR is to the entered economic limit `qe` only — not an economic value or proved reserves.

## 4 — Horner well test
Infinite-acting radial flow, constant rate before shut-in, no wellbore storage, boundaries, phase segregation or superposition corrections. `p* = p1hr + m·log10(tp+1)` is a **labelled approximate extrapolation**, not a confirmed average reservoir pressure (no MDH/MBH correction). Radius of investigation `ri ≈ 0.0325·sqrt(k·tp/(φ·μ·ct))` ft (tp in hours) is a **labelled approximation**; definitions/coefficients vary by reference. Skin pressure drop `0.8686·m·S` and flow efficiency are approximate. Not official test interpretation.

## 5 — Corey relative permeability & fractional flow
Corey is an empirical two-exponent fit to normalised saturation. Fractional flow **excludes gravity, capillary pressure and compressibility** (labelled simplified Buckley–Leverett); it does not predict real breakthrough in layered, fractured or dipping reservoirs. Crossover `krw=kro` is solved by bisection on `[Swc, 1−Sor]`. Evaluation saturation outside that range is rejected and results are cleared.

## 6 — Strict production CSV & exponential fit
Strict parsing: `month,rate` header (spaces around the comma accepted), consecutive integer months (step 1, no gaps/duplicates), positive finite rates, 5–5000 rows, exactly two columns, no blanks, NaN/Infinity/text/extra columns rejected; file import capped at 1 MB. The fit is **exponential only**, regressing `ln q` on time (weights small rates more); R² is on `ln q`. Remaining EUR runs from the fitted current rate to `qe` × 30.4375 days/month; historical cumulative is sum of rates × 30.4375, a **labelled rectangle approximation**. The default sample is **synthetic and labelled**; user CSV stays on the device. Forecasts do not guarantee the future.
