# CURSOR FIX SPEC: 6COSC020W CW1 (post-review fixes)

> Put this file in the project root next to `Cw1_W2052093_KahatuduwageDisanduAnukPerera.ipynb`.
> Paste into Cursor (Agent mode): *"Read CURSOR_FIX_SPEC.md fully and complete every task in order. After each task, stop and summarise in plain English what you changed and why."*

The notebook is already built and executed. This file lists the problems found in a review against the coursework brief. Fix them **in place**. Do not rebuild the project from scratch and do not change the topic (I-94 traffic volume, MLP vs ridge vs naive baseline, K-means for interpretation).

---

## 0. Ground rules

1. **Never invent references.** Only cite sources you are certain exist. Otherwise leave a `[VERIFY: description]` tag for the student. Fabricated citations count as misconduct.
2. **Report real numbers.** After the bug fix in Task 1 the metrics will change. Every number quoted in markdown cells, `README.md`, `VIDEO_SCRIPT.md` and `QA_PREP.md` must match the freshly executed notebook. Do not hand-edit numbers from memory.
3. **Do not overclaim.** If the MLP only slightly beats the naive baseline, say so plainly.
4. **Keep the code simple and commented.** The student must be able to explain every line in the live demo (a 50% penalty applies if they cannot demonstrate the work).
5. Keep fixed seeds (`RANDOM_SEED = 42`), relative paths, and the notebook filename unchanged until Task 12.
6. Finish with **Restart & Run All** and confirm there are no errors.

---

## Task 1: CRITICAL BUG, holiday flag is always 1

**Where:** Setup cell, function `clean_data`.

**Problem:**
```python
holiday_days = df.loc[df["holiday"].astype(str) != "None", "date"].unique()
```
`pd.read_csv` converts the string `"None"` to `NaN`, so `astype(str)` gives `"nan"`, which is never equal to `"None"`. Result: **every row is flagged as a holiday**. Evidence in the saved outputs: `holiday_days: 1860` (it should be roughly 60 to 70 days) and the Part D holiday breakdown has only one group (`1`) whose MAE equals the overall MAE. `is_holiday` is therefore a constant feature and the holiday error analysis is meaningless.

**Fix:**
```python
holiday_days = df.loc[df["holiday"].notna() & (df["holiday"].astype(str) != "None"), "date"].unique()
df["is_holiday"] = df["date"].isin(holiday_days).astype(int)
```

**Acceptance criteria:**
- `log["holiday_days"]` is now a small number (tens, not 1860).
- Add a new assert after the split: `assert train["is_holiday"].nunique() == 2`.
- Print `is_holiday` value counts for train/val/test.
- The test set may contain few or no holidays (it only covers Jan to Sep 2018). **If so, do not fake a holiday result.** Report holiday errors on the full dataset using walk-forward or out-of-fold predictions, or on val+test combined, and say clearly which data the holiday analysis uses. If there is still too little data, state that as a limitation.
- Re-run everything. Then update H1, H2 and H3 conclusions, the findings printout, and all quoted numbers.

---

## Task 2: Part B, each technique is too short

**Brief requires 200 to 400 words per technique.** Currently about 165 words each (Regression, MLP, K-means).

For each of the three technique cells, expand to **250 to 350 words** (count them and print the counts in a scratch cell, then delete that cell). Each must cover:
- How the technique applies to *this* problem (hourly traffic volume, calendar and weather inputs).
- Input data required and expected output.
- Strengths and weaknesses.
- Data availability, time to set up, time to produce results (the rubric names these explicitly).
- A concrete example of use in this domain.

Keep the existing "Implementation choice" justification in the MLP cell. Add a short final comparison paragraph or table (inputs, outputs, setup time, interpretability) after the three technique cells. Keep it outside the per-technique word counts.

---

## Task 3: Part A, literature review needs substance

Currently about 560 words, and every reference is `[VERIFY]`. Problems:
- The rubric asks for "relevant techniques **and notable results**". There are no results quoted.
- The "Link to this coursework" paragraph is about the project, not the literature.

Do this:
1. Keep the review between **600 and 900 words**.
2. Replace the vague claims with specific, attributable ones. Only state a result if you are certain of it. Otherwise write the claim in general terms and add a `[VERIFY: ...]` tag telling the student exactly what to look up.
3. Shorten the "Link to this coursework" paragraph to 2 to 3 sentences.
4. Use in-text Harvard citations (Author, Year) matching the reference list.
5. Candidate sources the student should check on Google Scholar. **Do not treat these as verified.** Keep each tagged `[VERIFY]` until the student has confirmed the exact details:
   - Vlahogianni, Karlaftis and Golias, short-term traffic forecasting review, Transportation Research Part C (2014)
   - Li et al., DCRNN, ICLR 2018
   - Yu et al., STGCN, IJCAI 2018
   - A survey of reinforcement learning for traffic signal control
6. Keep the UCI dataset citation (Dua and Graff, 2019). Add a `[VERIFY]` for the original dataset donor (Hogue).

---

## Task 4: References and LLM-use disclosure

1. Rebuild the References cell as an alphabetical Harvard list. Real, checkable entries stay. Unchecked ones stay marked `[VERIFY]`.
2. Rewrite the LLM disclosure at the end of the notebook so it is **truthful**. It currently claims the student "verified all references independently", which is false while `[VERIFY]` tags remain. Rewrite it as a template with clearly marked fill-in fields, for example:
   - "An LLM (Cursor with `<model>`) was used to: ... [list what it did]."
   - "I (the student) did: ... [STUDENT: fill in honestly]."
3. Fix the numbering of the "Student action required" list (it currently skips item 2) and add the remaining open actions. Remove the checklist from the final submitted notebook once done. Leave a note saying so.
4. The Part A "LLM use" sentence must agree with the final disclosure.

---

## Task 5: C1, system diagram placement

The C1 markdown says the diagram is "generated below", but it is actually generated in a Part D cell.

- Move the diagram-generation code into a code cell **directly under the C1 heading** so it displays there.
- Make sure it shows: raw CSV → cleaning and dedup → feature engineering → chronological split → scaler (train only) → models (naive, ridge, MLP) → evaluation → error analysis and outputs.
- Keep saving `architecture.png`. Remove the duplicate generation from Part D (leave a one-line pointer).

---

## Task 6: Part D, real "expected vs actual" testing

The current checks ("no NaN in X_train", "chronological split") are not tests of the model, and the "hand MAE" assertion is tautological (it compares MAE with and without clipping on already-clipped data).

Replace the check table with genuine verification:
1. **Metric correctness:** compute MAE on 5 to 10 test rows by hand with plain Python (`sum(abs(a-b))/n`) and assert it equals `mean_absolute_error`.
2. **Naive baseline correctness:** pick one (weekday, hour) slot, compute its train mean manually, and assert it equals what `naive_baseline_predict` returns.
3. **Known-pattern check:** assert the MLP's mean prediction at 17:00 on weekdays is higher than at 03:00 on weekdays, and that weekday rush hours are higher than Sunday early morning.
4. **Sanity bounds:** predictions are non-negative after clipping, and the predicted max is not wildly above the observed max.
5. **Leakage check:** assert no feature column is derived from `traffic_volume` (list the feature columns in the output).
6. **Reproducibility:** retrain with the same seed and assert the same predictions (or state the tolerance).
7. Present results as an `expected | actual | pass/fail` table, followed by a short paragraph explaining what each test proves.

---

## Task 7: Part D, honest interpretation

Rewrite the findings text so it is directly driven by the executed numbers (generate as much of it as possible from variables, not hard-coded):
- **H1:** report calendar-only vs all-features MAE for **both ridge and MLP**, with the % difference.
- **H2:** say explicitly that ridge loses partly because it has no hour×weekday interaction terms, and that the naive weekday×hour baseline is the *fairer* comparison. State the MLP's gain over naive as a percentage. If it is small, say that the added cost (training time, parameters, opacity) may not be justified.
- **H3:** report error by hour, weekend vs weekday, holiday vs non-holiday (using the data defined in Task 1), and bad weather vs other.
- Add a short subsection on **insights and how a transport agency could act on them** (the brief gives 10 of the 20 Part D marks to this): for example, where forecasts can be trusted, where they cannot, and what extra data (incidents, events, lagged volume) would help.
- Add a **strengths and limitations** list (5 marks): single sensor, about 23% of hours missing, only 3 candidate MLP configs, one test year, no spatial or incident data.
- Fix the segment-analysis prints so each group shows its row count next to its MAE.

---

## Task 8: Part C, model tuning and code quality

1. MLP tuning is only 3 candidates. Expand to a modest grid, for example `hidden_layer_sizes` in {(64,32), (128,64), (128,64,32)}, `alpha` in {1e-4, 1e-3, 1e-2}, `learning_rate_init` in {1e-3, 1e-2}. Keep total runtime under about 15 minutes on CPU. Reduce `max_iter` or use `early_stopping=True` if needed. Select on **validation MAE only**.
2. Also fit the final chosen models on train only (as now), and state that the test set was never used for selection.
3. Remove the **duplicated import block** at the top of the Setup cell.
4. Remove the unused `fit_scaler` helper, or use it. Add type hints and docstrings consistently.
5. Remove unused imports (`RandomForestRegressor`, `permutation_importance` if unused).
6. Add a one-sentence comment above every non-obvious line in the cleaning function. For example, explain why duplicates keep the max-volume row, and consider whether keeping the first row or the mean is more defensible.

---

## Task 9: Part C2/C3, data and preprocessing write-up

The brief awards separate marks for describing the **input format [4]** and **pre-processing [4]**.

- Expand the "Input format" markdown into a small **table of columns**: name, type, unit, example, and what it means.
- Expand the pre-processing list so each step says **what, why and how many rows it affected**, using the `clean_log` values. Make the 22.8% missing hours explicit, and say why interpolation was avoided.
- Add one plot showing the gaps in coverage by year or month, since the missing data affects how far the split can be trusted.

---

## Task 10: Part E, EDI and sustainability

Currently about 250 words and thin for 10 marks. Expand to roughly 400 to 500 words total:

**EDI (5):**
- Bias and fairness: who is under-served by the model (early-morning shift workers, holiday travellers, severe-weather days), backed by the numbers from Part D.
- Data bias: a single sensor, one corridor, one US city, 2012 to 2018, so it does not represent other contexts or post-2018 behaviour.
- Accessibility and inclusion: **remove the claim about "colour-blind-safe palettes"** unless the code really sets one. If you keep it, actually apply a colour-blind-safe palette (for example `sns.color_palette("colorblind")`) to the plots. Add alt-text style captions under key figures.
- Ethical implications: over-trust in forecasts, diversion onto residential streets, and no personal data involved.

**Sustainability (5):**
- Compute the energy estimate **from the actual measured training times in the notebook** (variables, not hard-coded numbers). State the assumed CPU power and show the formula. Include the tuning grid cost, not just the final fit.
- Compare accuracy per Wh for naive, ridge, MLP and HistGradientBoosting.
- Data storage: file size of the CSV and the processed frame (use `df.memory_usage(deep=True)`).
- Concrete reduction suggestions for production (smaller model, retrain less often, early stopping, quantisation, edge or CPU-only deployment).

---

## Task 11: Self-contained notebook (only the `.ipynb` is uploaded)

The brief says to upload only the `.ipynb` and that it must run without modification. Right now the notebook depends on `data/Metro_Interstate_Traffic_Volume.csv` sitting next to it.

1. Make `load_traffic_data()` robust: try local file → `ucimlrepo` → UCI `.csv.gz` URL → (new) a clearly marked `GITHUB_RAW_URL` constant the student will fill in with the raw link to the CSV in their repo.
2. If every source fails, raise a clear error that says exactly what to do.
3. Add a markdown cell near the top: "How to run: Kernel → Restart & Run All. Needs internet only if `data/` is missing."
4. Test it: temporarily rename `data/` and confirm the fallback works, then restore it.
5. Add a `requirements` note (pandas, numpy, scikit-learn, matplotlib, seaborn, ucimlrepo).

---

## Task 12: Housekeeping

1. **Filename:** the brief's example is `Cw1_w123456_HamzaAbada.ipynb` (lowercase `w`). Rename the notebook to `Cw1_w2052093_KahatuduwageDisanduAnukPerera.ipynb`. Update every reference in `README.md`, `VIDEO_SCRIPT.md` and `QA_PREP.md`.
2. **README.md:** update the results table, the "~1% weather gain" statement and any other number to match the re-run. Remove the text that says outputs are "indicative".
3. **VIDEO_SCRIPT.md and QA_PREP.md:** update so they match the new numbers, the holiday-bug fix and the revised H1 to H3 conclusions. Add a Q&A entry: "You found a bug in your holiday flag. What was it and how did it change your results?"
4. `Agents.md`: it is only a build spec and does not need to be submitted. Leave it, but do not reference it inside the notebook.
5. Check the notebook for leftover `TODO`, debug prints, or the text "Cursor build specification".

---

## Final deliverables from Cursor

When everything is done, reply with:
1. A table of **before vs after metrics** (naive, ridge, MLP, HistGradientBoosting; MAE, RMSE, R²).
2. A one-paragraph explanation of how fixing the holiday flag changed the results.
3. Word counts for Part A, each Part B technique, and Part E.
4. The full list of remaining `[VERIFY]` items for the student.
5. A list of things the student must do personally: check references, rewrite the written sections in their own voice, write the true LLM disclosure, fill in `GITHUB_RAW_URL`, record the demo video, and confirm the deadline timezone ("1:00pm IST" in the brief is ambiguous, so confirm with the module leader).
