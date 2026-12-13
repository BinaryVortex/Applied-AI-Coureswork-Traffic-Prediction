# Examiner Q&A prep (15 questions)

*Answers use metrics from the executed notebook (Dec 2026 run). Re-check numbers after your own Run All.*

1. **Why chronological split instead of random?**  
   Traffic is time-ordered; random splits leak future patterns into training and inflate scores. Train/val/test are separated by date with an assert on ordering.

2. **Why scale only on the training set?**  
   Fitting the scaler on validation or test would transmit information from those periods into preprocessing — a subtle form of leakage.

3. **What is the naive baseline doing?**  
   It predicts the mean `traffic_volume` for each `(day_of_week, hour)` pair estimated from training data only — capturing recurring weekly diurnal patterns.

4. **Why does ridge underperform naive?**  
   Naive encodes **hour×weekday interactions** (168 slots). Ridge on one-hot hour and weekday is mainly **additive** unless interaction terms are added, so it cannot match slot-wise means as closely.

5. **Why include cyclical and one-hot time features?**  
   Cyclical sin/cos helps the MLP; one-hot hour/day gives linear models explicit level effects. Both are documented in pre-processing.

6. **How much does weather help?**  
   Ablation: Ridge MAE calendar ≈561 vs all ≈557 (~0.7% relative gain). Weather-only R² ≈0.04. Calendar dominates (H1 supported).

7. **Does the MLP beat ridge?**  
   Yes — test MAE ≈252 (MLP) vs ≈557 (ridge), R² ≈0.95 vs ≈0.85 (H2 supported).

8. **Does the MLP beat naive?**  
   Slightly — MAE ≈252 vs ≈273; gain is modest relative to training cost.

9. **Why not use lagged traffic volume in the main model?**  
   The brief’s planning scenario assumes only future calendar and forecast weather. Lagged volume is **nowcasting** (included as an extra comparison) and needs live loop data.

10. **How did you tune hyperparameters?**  
    Ridge alpha on validation grid; MLP small grid over hidden sizes, alpha and learning rate with early stopping — validation MAE only; test used once.

11. **What does walk-forward validation show?**  
    Train up to year k, test year k+1 — errors per year hint at stability or drift; discuss the bar chart in the notebook.

12. **Why HistGradientBoosting as an extra model?**  
    Trees are a strong tabular baseline (not the main module technique). Honest comparison: if trees beat the MLP, justify when NNs are still useful (e.g. joint deployment with other deep pipelines).

13. **Where does the model fail?**  
    Higher mean absolute error in rush hours; holidays and snow/rain segments in Part D — link to H3.

14. **EDI concerns for this project?**  
    Single-sensor geographic bias; worse errors in bad weather when drivers need reliable info; accessibility of plots and plain-language summaries; aggregate data limits privacy risk.

15. **Environmental impact?**  
    Report training seconds and parameter count (~15k weights for tuned MLP). MLP uses more CPU time than ridge for a small MAE gain over naive — discuss accuracy per joule and retraining only when drift is detected.

---

## `[VERIFY]` references (student must fix)

- UCI dataset 492 full citation and donor name  
- Vlahogianni et al. traffic forecasting review  
- DCRNN / STGCN or a recent deep traffic survey  
- RL for traffic signal control survey  