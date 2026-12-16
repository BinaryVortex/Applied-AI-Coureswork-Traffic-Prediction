# Video presentation script (about 6–7 minutes)

*Screen: title cell of `Cw1_w2052093_KahatuduwageDisanduAnukPerera.ipynb`. Numbers match the executed notebook after the holiday-flag fix.*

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

I implemented the **MLP** because it is taught on the module and matches the non-linear diurnal patterns in the Part C2 plots."

---

**[1:40 – 3:10] Data and pre-processing**

"The dataset is the **Metro Interstate Traffic Volume** set from UCI — about forty-eight thousand hourly rows from twenty twelve to twenty eighteen.

I load it from the `data` folder with UCI fallbacks. Exploration shows strong rush-hour seasonality.

Pre-processing: deduplicate weather rows per hour, report **about twenty-three percent missing hours** without interpolating the target, clean bad temperatures, cap a rain outlier, and build **`is_holiday`** by propagating real holiday names — fixing a bug where `read_csv` turned the string `None` into NaN and originally flagged almost every day as a holiday.

I use a **chronological split** — train through twenty sixteen, validate twenty seventeen, test twenty eighteen plus. **StandardScaler** is fit on training data only."

---

**[3:10 – 5:00] Demo — models and results**

"Scroll to Part C4.

The **naive baseline** — mean volume per weekday and hour from training — test MAE about **273** vehicles per hour.

**Ridge** on calendar plus weather gives MAE about **555**, worse than naive because naive encodes hour-by-weekday slots directly while ridge is mainly additive on one-hot features.

The **MLP** gives test MAE about **238**, beating ridge clearly and naive by roughly **thirteen percent**. **HistGradientBoosting** is slightly better still at about **231** MAE — an honest extra baseline.

The **ablation table** shows weather-only models fail while calendar carries most signal; adding weather improves ridge by under **one percent** MAE — supporting H1.

Show the two-week prediction plot, residual histogram, and mention walk-forward validation, seed variability, and the **nowcasting** model with lagged volume."

---

**[5:00 – 6:30] Evaluation, EDI, sustainability, limitations**

"Part D includes proper verification tests and segment errors. Rush hours show higher error — supporting H3. Holiday analysis uses validation plus test years because test alone has few holidays.

Part E discusses bias of a single sensor, accessibility with a colour-blind palette, and energy estimated from measured training times — the MLP tuning grid dominates CPU cost.

Limitations: one sensor, missing hours, pre-2018 data, no incidents."

---

**[6:30 – 7:00] Close**

"To summarise: calendar dominates weather; the MLP adds value over ridge and naive but trees are competitive on this tabular data. Thank you."