# Video presentation script (about 6–7 minutes)

*Screen: title cell of `Cw1_W2052093_KahatuduwageDisanduAnukPerera.ipynb`. Speak naturally; adjust numbers if your re-run differs slightly.*

---

**[0:00 – 0:35] Introduction**

"Hello. This is my Applied AI coursework on **traffic volume forecasting** on westbound I-94 near Minneapolis. The goal is to predict **hourly vehicle counts** from **calendar and weather** information, comparing regression, neural networks and clustering, and building an **MLP prototype** evaluated against baselines.

The research question is: how much volume can we explain with calendar alone versus calendar plus weather, does a neural network beat a simple regression baseline, and where does the model fail?"

---

**[0:35 – 1:40] Why these techniques**

"In Part B I compared three module techniques.

**Regression** — fast, interpretable, good for operational forecasting when relationships are smooth.

**Neural networks** — an MLP can learn non-linear interactions, for example between Friday evening and light rain, without hand-written cross-terms.

**Clustering** — K-means on daily profiles finds traffic *regimes* like weekday rush-hour shapes; it supports interpretation even though it does not forecast by itself.

I implemented the **MLP** because it is taught on the module and matches the non-linear diurnal patterns in the plots in Part C2."

---

**[1:40 – 3:10] Data and pre-processing**

"The dataset is the **Metro Interstate Traffic Volume** set from UCI — about forty-eight thousand hourly rows from twenty twelve to twenty eighteen.

I load it from the `data` folder with a download fallback. Exploration shows strong rush-hour seasonality and lower weekend night-time flow.

Pre-processing: I deduplicated multiple weather rows per hour, reported missing hours without interpolating the target, removed impossible temperatures, capped a rain outlier, converted holidays to a daily flag, and engineered cyclical time features plus one-hot hour and weekday for the linear model.

Critically, I used a **chronological split** — train through twenty sixteen, validate twenty seventeen, test twenty eighteen — not a random split, so we do not leak future traffic into training. Scaling uses **StandardScaler fit on training data only**."

---

**[3:10 – 5:00] Demo — models and results**

"Scroll to Part C4.

The **naive baseline** is the mean volume for each weekday-and-hour slot from training — test MAE about **273** vehicles per hour.

**Tuned ridge regression** on calendar plus weather gives MAE about **557** — worse than naive because the naive rule encodes hour-by-weekday interactions explicitly, while ridge here is additive on one-hot features.

The **MLP** achieves test MAE about **252** and R² about **0.95**, slightly beating naive and clearly beating ridge.

The **ablation table** shows weather-only models fail — R² near zero — while calendar-only features carry almost all signal; adding weather improves ridge by only about **half a percent** MAE, which supports hypothesis H1.

Show the two-week actual-versus-predicted plot and the residual histogram. Mention stretch work: seed variability, walk-forward validation, histogram-based gradient boosting, and the **nowcasting** model with lagged volume that is more accurate but needs live sensors."

---

**[5:00 – 6:30] Evaluation, EDI, sustainability, limitations**

"In Part D, errors are higher in **rush hours** and on some **snow and rain** hours — hypothesis H3 is partly supported.

For **EDI**: a single motorway sensor does not represent every community; errors in bad weather matter for safety messaging.

For **sustainability**: ridge trains in milliseconds; the MLP took on the order of **tens of seconds** on CPU — still modest energy compared to large GPU training, but the accuracy gain over naive is small, so a transport agency might deploy the **cheaper baseline** unless every vehicle per hour matters.

Limitations: one location, pre-COVID data, no incidents, no lag features in the main planning model, and possible concept drift after twenty eighteen.

I used an LLM to help structure and code; I verified the notebook runs and I will verify every reference before submission."

---

**[6:30 – 7:00] Close**

"To conclude: **calendar structure dominates**; weather adds little in this dataset; the **MLP is best on test MAE** but **naive hour-by-weekday means** remain very competitive. Thank you."