# Examiner Q&A prep (15+ questions)

*Metrics from executed notebook after holiday-flag fix (Dec 2026). Re-check after your own Run All.*

1. **Why chronological split instead of random?**  
   Traffic is time-ordered; random splits leak future patterns into training. Train/val/test are separated by date with an assert on ordering.

2. **Why scale only on the training set?**  
   Fitting the scaler on validation or test would transmit information from those periods into preprocessing.

3. **What is the naive baseline doing?**  
   Mean `traffic_volume` for each `(day_of_week, hour)` from training only — capturing weekly diurnal patterns.

4. **Why does ridge underperform naive?**  
   Naive uses **168 slot means** (hour×weekday). Ridge on one-hot hour and weekday is mainly **additive** without explicit interaction terms.

5. **How much does weather help?**  
   Ablation: Ridge MAE calendar ≈558 vs all ≈555 (~0.6% gain). Weather-only models have very low R². Calendar dominates (H1 supported).

6. **Does the MLP beat ridge?**  
   Yes — test MAE ≈238 (MLP) vs ≈555 (ridge).

7. **Does the MLP beat naive?**  
   Yes — MAE ≈238 vs ≈273 (~13% relative improvement), but with substantial tuning time and ~17k parameters.

8. **Why HistGradientBoosting?**  
   Strong tabular baseline (extra to module techniques). Here it slightly beats the MLP (~231 vs ~238 MAE) — discuss when NNs are still justified (integration with other deep pipelines, different feature types).

9. **Why not lagged volume in the main model?**  
   Planning scenario: only future calendar and forecast weather. Lag model is **nowcasting** when sensors are live.

10. **How did you tune the MLP?**  
    Nine configs (3 layer shapes × 3 alphas) on **validation MAE** with early stopping; test used once for reporting.

11. **Walk-forward validation?**  
    Ridge: train through year k, test year k+1 — monitors drift across years.

12. **Where does the model fail?**  
    Higher MAE in rush hours; snow/rain/storm segments; see Part D tables with row counts.

13. **EDI concerns?**  
    Single-sensor bias; errors in bad weather when drivers need reliable info; colour-blind palette; aggregate data — low privacy risk.

14. **Environmental impact?**  
    MLP tuning ~14+ minutes CPU dominates energy vs ridge/naive; discuss accuracy per Wh in Part E table.

15. **You found a bug in your holiday flag. What was it and how did it change results?**  
    `pd.read_csv` read `"None"` as NaN, so `astype(str) != "None"` never matched and **~1860 days** were treated as holidays instead of **~53**. After fixing with `notna()`, `is_holiday` varies correctly, holiday error analysis is meaningful, and ablation metrics shift slightly (ridge/MLP test MAE updated in the summary table).

16. **`[VERIFY]` references — what must you do?**  
    Replace every tagged citation with a checked Harvard entry from Scholar/IEEE/UCI before submission.

---

## Remaining `[VERIFY]` items (student)

- UCI dataset 492 full citation and donor (Hogue)  
- Vlahogianni, Karlaftis and Golias (2014) — exact title/pages  
- Li et al. DCRNN (ICLR 2018) — metrics optional  
- Yu et al. STGCN (IJCAI 2018)  
- RL traffic signal control survey  
- Optional: empirical weather vs calendar uplift paper  