# Examiner Q&A prep (15+ questions)

*Answers based on last executed notebook (`QUICK_RUN = False`). Expand in your own voice for the viva.*

1. **Why chronological split?**  
   Traffic is ordered in time. A random split would let the model see future hours while training and inflate scores. I use train through 2016, validation 2017, and test 2018+, with an assert that the latest train timestamp is before the first validation timestamp.

2. **Why scale only on training data?**  
   The scaler’s mean and variance must reflect only what the model is allowed to know at deployment time. Fitting on validation or test leaks future distribution information into preprocessing.

3. **Why is ridge worse than naive?**  
   The naive model stores the mean volume for each of 168 (weekday × hour) slots from training. Ridge on one-hot hour and weekday features is mostly additive unless we add explicit interactions, so it cannot match those slot means as closely.

4. **Duplicate feature columns — what happened?**  
   I originally collected `dow_*` with `startswith("dow_")`, which also picked up cyclical `dow_sin` and `dow_cos` already listed in `CALENDAR_FEATURES`. That gave 56 columns with duplicates. I fixed it with `re.fullmatch(r"dow_\d+")` and `dict.fromkeys`, leaving **54** unique names so `StandardScaler` is safe on newer sklearn.

5. **How much does weather help?**  
   On the ablation table, calendar-only ridge MAE is slightly higher than calendar+weather; the percentage gain is under about 1%. Weather-only models are much worse. Calendar dominates (H1).

6. **Why implement MLP if HistGradientBoosting wins?**  
   The brief requires a module-taught technique; MLP is our prototype. HGB is an honest extra baseline on tabular data. I report both and explain that HGB is slightly better here while the MLP still beats ridge and meets the learning objective.

7. **Planning vs nowcast?**  
   Planning uses only calendar and weather. Nowcast adds the true previous **hour’s** volume with `shift(1, freq="h")`. Planning MAE is about **240**; nowcast about **165**. Nowcast needs live loops and answers a different operational question.

8. **Why did nowcast fail at first?**  
   Row-based `shift(1)` treated the previous **row** as lag-1. With ~23% missing hours, that could be many hours in the past, giving MAE around 700. Time-based shift fixes it.

9. **Holiday flag bug?**  
   `read_csv` turned the string `"None"` into NaN, so almost every day was flagged holiday. Fixed with `notna()` and proper checks; about **53** holiday days now.

10. **Reproducibility check — what was wrong?**  
    The test refit an MLP with different `max_iter` than the final model. Now both use the same `mlp_params` dict from `build_mlp_params()`. A second fit with the same seed should match on 40 test rows.

11. **Why split end at `23:59:59` on 31 December?**  
    Parsing `"2016-12-31"` as midnight excluded 31 December daytime hours from training. End-of-day timestamps put full calendar years in the correct fold.

12. **What does `QUICK_RUN` do?**  
    It shrinks the MLP grid, lowers tuning `max_iter`, and reduces permutation-importance repeats. Default Run All takes roughly **10–20 minutes** on a laptop CPU depending on load (last measured **1051 s**); `QUICK_RUN` finishes much faster but metrics differ slightly. Submission uses `QUICK_RUN = False`.

13. **EDI relative error by hour?**  
    Absolute MAE peaks at rush hours. Relative error (MAE ÷ volume) peaks at low-traffic night hours (e.g. hour 23). I do not claim shift-worker impacts without bespoke data; I report what the table shows.

14. **C1 diagram visibility?**  
    The pipeline PNG is saved and displayed with `IPython.display.Image` so markers see it inside the `.ipynb` upload.

15. **Environmental cost?**  
    I report training seconds and compute `MAE_gain_vs_naive / Wh`, not MAE÷Wh. MLP tuning energy is rolled into an “MLP incl. tuning” row.

16. **Why HistGradientBoosting beats MLP?**  
    Tree ensembles often excel on heterogeneous tabular features without careful scaling. Our MLP still shows value vs ridge and satisfies the module requirement; HGB is the stronger empirical model here.

17. **Why does reproducibility matter?**  
    It shows the pipeline is deterministic given the seed and documents that tests match the real model configuration—not a loose refit that always drifts.

18. **Split timestamps you expect?**  
    Train should end on 2016-12-31 23:00, validation all of 2017, test from 2018-01-01 onward (printed in the preprocessing cell).

19. **`[VERIFY]` references?**  
    Student replaces every tag with a checked Harvard reference before submission.