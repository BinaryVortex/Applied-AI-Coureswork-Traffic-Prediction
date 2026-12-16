# CURSOR FIX SPEC, ROUND 3 (6COSC020W CW1)

> Put this file in the project root next to `Cw1_w2052093_KahatuduwageDisanduAnukPerera.ipynb`.
> Paste into Cursor (Agent mode): *"Read CURSOR_FIX_SPEC_ROUND3.md fully and complete every task in order. After each task, stop and summarise what you changed and why."*

Rounds 1 and 2 are done. The holiday flag, nowcast lag, duplicate columns, inline diagram, sustainability metric and Part D findings are all correct. This round fixes the last five problems. Fix **in place**. Do not restructure the notebook.

---

## 0. Ground rules

1. **Never invent references or numbers.** Do not touch `[VERIFY]` tags, the LLM disclosure, the "Student actions" block, or `GITHUB_RAW_URL`. The student handles those.
2. Every number in markdown, `README.md`, `VIDEO_SCRIPT.md` and `QA_PREP.md` must come from the freshly executed notebook. Tasks 1 and 2 change the numbers slightly, so update them all at the end (Task 6).
3. Keep `RANDOM_SEED = 42`, relative paths and the notebook filename.
4. Keep code simple and commented. The student must explain every line in a live demo.

---

## Task 1: Failing reproducibility check

**Where:** Part D, verification table. The row "MLP reproducibility (40 preds)" currently shows `expected: match / actual: drift / pass: False`, and the sentence under the table still claims reproducibility was confirmed.

**Cause:** the check refits an MLP with `max_iter=200, early_stopping=True`, which is not the exact configuration of the final `mlp`. So the check is flawed, not the model.

**Fix:**
1. Where the final MLP is fitted (C4 cell), build it from one shared dict so the settings can never drift apart:
   ```python
   mlp_params = dict(
       hidden_layer_sizes=best["hidden_layer_sizes"],
       alpha=best["alpha"],
       learning_rate_init=best["learning_rate_init"],
       activation="relu",
       solver="adam",
       max_iter=<same value used for the final fit>,
       early_stopping=True,
       random_state=RANDOM_SEED,
   )
   mlp = MLPRegressor(**mlp_params)
   ```
2. In the verification cell, build `mlp_check = MLPRegressor(**mlp_params)`, fit it on the same `X_train` and `y_train`, and compare its predictions with `mlp.predict` on the first 40 test rows.
3. Use `np.allclose(..., rtol=1e-6, atol=1e-6)`. The same seed and the same data should give the same predictions. If it still fails, find out why (for example thread-level float differences or a different scaler input) and fix the root cause. **Do not loosen the tolerance just to make it pass.** Report what you found.
4. The seed-variability cell can reuse `mlp_params` (changing only `random_state`) so there is one source of truth.
5. Add an assertion so the notebook stops loudly if any check fails: `assert all(p for *_, p in checks), "A verification check failed"`.

**Acceptance criteria:** all rows in the verification table show `True`, and the sentence under the table matches what actually happened.

---

## Task 2: Split boundary is off by a day

**Where:** Setup cell, constants and `chronological_split`.

**Problem:** `TRAIN_END = "2016-12-31"` is parsed as `2016-12-31 00:00`, so the hours of Dec 31 2016 go into validation instead of training. The same happens with `VAL_END = "2017-12-31"`, so Dec 31 2017 goes into test. The check row shows `2016-12-31 < 2016-12-31 < 2017-12-31`, which looks like a mistake.

**Fix:**
```python
TRAIN_END = "2016-12-31 23:59:59"
VAL_END   = "2017-12-31 23:59:59"
```
Keep `chronological_split` as is. The markdown that describes the split ("train up to 2016, validation 2017, test 2018 onwards") must now be exactly true.

**Acceptance criteria:**
- Print the first and last timestamp of train, val and test.
- Make the chronological-split check display full timestamps, for example `2016-12-31 23:00 < 2017-01-01 00:00 < 2018-01-01 00:00` (use whatever the real values are).
- Use real dates in the print and check, not hard-coded text.
- Re-run everything. Metrics will shift very slightly. Do not hand-edit any number.

---

## Task 3: Notebook runtime (about 25 minutes is too long)

**Where:** C4 tuning cell and README.

**Problem:** the last Restart & Run All took about 1,516 s. The tuning grid took 333 s and the final MLP fit took 76 s (it was 9 s in an earlier run). A marker may not wait that long.

**Do this:**
1. Add a constant in the Setup cell: `QUICK_RUN = False`.
2. When `QUICK_RUN` is `True`: use a smaller grid (for example 3 configs), a lower `max_iter`, and a smaller `n_repeats` for permutation importance. When `False`: use the full settings. Both modes must run end to end.
3. Print at the top of the tuning cell which mode is active.
4. Also look for cheap wins in the **default** mode and apply them if they do not change the method: for example `n_jobs`, a smaller `max_iter` if the loss has clearly converged earlier (check the loss curve), or trimming the grid from 9 to about 6 configs. Say exactly what you changed and what it did to the runtime and to validation MAE. Do not change a setting without reporting the effect.
5. Time a full default Run All and a `QUICK_RUN = True` Run All. Report both runtimes.
6. Update the "How to run" markdown cell to mention `QUICK_RUN`, and update the README runtime line with the measured numbers.
7. Leave `QUICK_RUN = False` in the file that gets saved, and make sure the saved outputs come from the default run.

---

## Task 4: Unsupported claim in Part E (early-morning errors)

**Where:** Part E markdown, first paragraph: "Early-morning hours often combine shift workers with higher relative error..."

**Problem:** nothing in the notebook measures this.

**Fix (do both):**
1. In the Part D segment-analysis cell, add a small table and one plot of test **MAE by hour of day** (0 to 23), plus the **mean volume by hour**, and a **relative error** column (MAE divided by mean volume). Print the three hours with the highest absolute error and the three hours with the highest relative error.
2. Rewrite that Part E sentence so it states what the table actually shows, with the numbers (for example which hours have the highest relative error and how the volume there compares). If the data does not support the claim, say so honestly and describe what it does show. Keep the ethical point (do not present night-time forecasts with the same confidence as peak forecasts) only if the numbers justify it.

---

## Task 5: Docs were trimmed too much

**Where:** `VIDEO_SCRIPT.md`, `QA_PREP.md`, `README.md`.

1. `QA_PREP.md`:
   - Fix `&lt;` (should be `<` or the word "worse than").
   - Fix the escaped regex `\\\\d+` so it reads `\d+` inside the inline code.
   - Expand each answer to 2 to 4 sentences so the student can speak from it. Keep the 15 questions and add these four:
     - "Why does HistGradientBoosting beat your MLP, and why did you still implement the MLP?"
     - "Why does your reproducibility check matter, and what was wrong with the first version of it?"
     - "Why did you split on the hour boundary at 23:59:59?"
     - "What does `QUICK_RUN` do, and is the result the same?"
2. `VIDEO_SCRIPT.md`:
   - Expand into a timed script (about 6 to 7 minutes, spoken sentences, not just bullets) that walks the notebook in order: Parts A to E. Note near the top that the student must check the actual video length requirement in the coursework brief.
   - Include the key numbers from the executed notebook and one sentence on each of: the holiday bug, the duplicate-columns bug, the nowcast row-vs-time lag bug. Mention these briefly and honestly as things found and fixed during testing.
3. `README.md`: keep as is, but update the results table and runtime (Task 6).

Write the scripts in plain, natural English that the student can adapt. Do not pad with marketing language.

---

## Task 6: Final consistency pass

1. Restart kernel and Run All (default mode, `QUICK_RUN = False`). Zero errors. All verification rows `True`.
2. Update every number that changed in: the notebook markdown (Part D findings is generated from code, so check that it re-rendered), Part E, `README.md`, `VIDEO_SCRIPT.md`, `QA_PREP.md`.
3. Search the notebook for leftover `TODO`, debug prints, `Agents.md`, `agents2.md` and "build specification".
4. Confirm the C1 output still contains the image, the feature count is 54, and the energy table still reads correctly.
5. Confirm no sentence in Parts D or E contradicts a printed number.

---

## Do NOT touch (the student does these personally)

- All `[VERIFY]` references in Part A and the References cell.
- The LLM-use disclosure and the "Student actions before upload" block.
- `GITHUB_RAW_URL`.
- Recording the video, and confirming the deadline timezone.

---

## Final reply from Cursor

When done, reply with:
1. Before vs after table (naive, ridge, MLP, HGB: MAE, RMSE, R²), plus planning vs nowcast MAE.
2. The verification table (all rows) and what caused the reproducibility failure.
3. The split timestamps (first and last of train, val, test).
4. Runtimes: default and `QUICK_RUN = True`, and exactly what changed to reduce runtime.
5. The MAE-by-hour findings and the final Part E sentence.
6. A list of every number that changed in the README, video script and Q&A.