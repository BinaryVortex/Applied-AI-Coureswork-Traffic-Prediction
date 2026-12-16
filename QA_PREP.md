# Examiner Q&A (selected)

*Metrics: Dec 2026 run after round-2 fixes.*

1. **Chronological split?** Train ≤2016, val 2017, test 2018+; assert on date ordering.

2. **Scaler on train only?** Avoids leakage from val/test into preprocessing.

3. **Why ridge &lt; naive?** Naive uses 168 dow×hour means; ridge is mostly additive on one-hots.

4. **Duplicate features?** `startswith("dow_")` matched `dow_sin`/`dow_cos` twice — fixed with `re.fullmatch(r"dow_\\d+")`; **54** unique columns.

5. **Weather ablation?** Calendar dominates; ridge weather gain small; MLP can worsen slightly with weather features.

6. **MLP vs HGB?** Test MAE ~**240** vs ~**231**; HGB slightly better on this tabular task.

7. **Planning vs nowcast?** Planning **~240** MAE; nowcast with `shift(1, freq="h")` **~168** MAE. Row-based `shift(1)` gave **~701** MAE (wrong lag across missing hours) — fixed in round 2.

8. **Holiday flag bug (round 1)?** `read_csv` turned `"None"` into NaN → all days flagged holiday; fixed with `notna()`.

9. **Lag feature pitfall?** ~22.8% missing hours → previous *row* ≠ previous *hour*; always align lags on `date_time` index.

10. **C1 diagram?** Saved PNG **and** `display(Image(...))` so markers see it in the `.ipynb` only upload.

11. **Sustainability metric?** `MAE_gain_vs_naive / train_Wh` (not MAE÷Wh); MLP **incl. tuning** row sums grid + fit energy.

12. **EDI?** Single sensor; worse errors in rush/bad weather; colour-blind palette.

13. **`[VERIFY]` refs?** Student must replace with checked Harvard entries before submission.

14. **LLM disclosure?** Student fills honestly; Part A no longer duplicates LLM paragraph.

15. **Runtime?** ~**25 min** Run All on reference machine (MLP grid).