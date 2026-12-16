# Video script (target 6–7 minutes — confirm exact limit in the coursework brief)

*Speak naturally; swap in your name and show the live notebook. Numbers from last Run All.*

---

**[0:00 – 0:40] Introduction**

"I'm [name], student W2052093. This coursework predicts hourly traffic on westbound I-94 using calendar and weather information. I compare regression, neural networks and clustering, and implement an MLP evaluated against naive and ridge baselines."

**[0:40 – 1:30] Part A & B (techniques)**

"Part A reviews AI in transport forecasting—classical models, deep learning on sensor networks, and clustering for pattern discovery. Part B explains why ridge, MLP and K-means fit this problem. I chose the MLP because it is taught in the module and can learn non-linear time-and-weather interactions, while ridge stays as an interpretable baseline."

**[1:30 – 3:00] Data & preprocessing (Part C)**

"I use the UCI Metro Interstate Traffic Volume dataset. I deduplicate hours, report missing gaps—about twenty-three percent—without inventing target values, and engineer calendar and weather features. During testing I found and fixed three bugs: the holiday flag because None became NaN; duplicate dow columns in the feature list; and nowcast lag using row shift instead of a true hourly shift. I split train, validation and test by time, ending each year at 23:59:59 so full days stay in the right year. I scale with StandardScaler fit on train only. The C1 pipeline diagram is inline in the notebook."

**[3:00 – 4:30] Models (Part C4)**

"Naive dow-by-hour means get test MAE about 273. Ridge is near 554 because it is additive on one-hots. The tuned MLP is about 240; HistGradientBoosting about 231. Planning MLP uses no live volume; nowcast with previous-hour traffic is about 165 MAE when lag is time-based. I use a six-config tuning grid and shared mlp_params so verification tests match the final model."

**[4:30 – 5:45] Evaluation (Part D)**

"Part D shows rush-hour absolute errors are largest; relative error spikes at low-volume night hours. I verify metrics with hand checks and assert all tests pass, including MLP reproducibility with the same parameter dict. Findings are rendered as markdown from the computed numbers."

**[5:45 – 6:45] EDI & sustainability (Part E)**

"Part E discusses fairness of a single sensor, communicating uncertainty in bad weather, and an energy table with MAE gain per watt-hour. Default Run All takes roughly five to eighteen minutes depending on machine load; QUICK_RUN is a shorter smoke test for development."

**[6:45 – 7:00] Close**

"Limitations: one sensor, no incidents, data ends 2018. Thank you."