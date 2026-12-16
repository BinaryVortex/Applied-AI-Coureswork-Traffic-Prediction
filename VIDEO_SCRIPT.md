# Video script (~6–7 minutes)

*Numbers from last executed notebook (round-2 fixes).*

**[0:00]** Intro: I-94 hourly volume from calendar + weather; MLP prototype vs baselines.

**[1:00]** Three techniques: ridge, MLP, K-means interpretation — why MLP for non-linear calendar–weather effects.

**[2:00]** Data & prep: UCI set, dedupe hours, ~23% gaps, holiday flag fix, **54** unique features, chronological split, scaler on train only.

**[3:30]** Results: naive **273**, ridge **555**, MLP **240**, HGB **231** MAE; MLP R² **0.96**. Weather ablation: small ridge gain; weather slightly hurts MLP. **Planning** MLP **240** vs **nowcast** with previous-hour volume **168** — nowcast needs sensors and a **time-based** lag (not row shift across gaps).

**[5:30]** Part D: rush-hour and bad-weather errors higher; verification table. Part E: energy table uses MAE gain per Wh; HGB strong on accuracy per joule.

**[6:30]** Limitations: one sensor, 2012–2018, no incidents. Close.