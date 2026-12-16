# CURSOR FIX SPEC, ROUND 2 (6COSC020W CW1)

> Put this file in the project root next to `Cw1_w2052093_KahatuduwageDisanduAnukPerera.ipynb`.
> Paste into Cursor (Agent mode): *"Read CURSOR_FIX_SPEC_ROUND2.md fully and complete every task in order. After each task, stop and summarise what you changed and why."*

Round 1 is done. The holiday bug is fixed, Part B and Part A are within the word limits, and the tests exist. A second review found the remaining problems below. Fix them **in place**. Do not restructure the notebook or change the topic.

---

## 0. Ground rules

1. **Never invent references or numbers.** Leave `[VERIFY]` tags alone. All numbers in markdown, `README.md`, `VIDEO_SCRIPT.md` and `QA_PREP.md` must come from the freshly executed notebook.
2. Keep `RANDOM_SEED = 42`, relative paths and the notebook filename.
3. Keep code simple and commented. The student must explain every line in a live demo.
4. Finish with **Restart & Run All**, confirm zero errors, and confirm the saved outputs are in the file.

---

## Task 1: Nowcast bug (lag feature shifts by row, not by hour)

**Where:** Part D, cell starting `# Seed variability (MLP)`, block `# Planning vs nowcasting`.

**Problem:** `feat["traffic_volume"].shift(1)` shifts by *row position*. About 22.8% of hours are missing from the data, so the "previous row" is often several hours old. The result is `Nowcast MLP+lag1 MAE: 701.0`, which is worse than the planning MLP (238.2) and contradicts the notebook's own insight text ("lagged volume reduces error"). A correct one-hour lag gives roughly 168 MAE.

**Fix:**
```python
f2 = feat.set_index("date_time").copy()
f2["vol_lag1"] = f2["traffic_volume"].shift(1, freq="h").reindex(f2.index)
f2 = f2.dropna(subset=["vol_lag1"]).reset_index()
```
Use `f2` in place of `feat_lag`. Keep the chronological split, the scaler fitted on train only, and the same MLP settings. Rows without a real previous hour are dropped.

**Acceptance criteria:**
- Print how many rows were dropped for lacking a true previous hour, and the resulting n for train, val and test.
- The nowcast MAE should come out well below the planning MAE (expect roughly 150 to 200). Report the real number.
- Add a one-line comment explaining why the shift is time-based.
- Update the "Insights for a transport agency" text so it quotes both numbers (planning MAE vs nowcast MAE) and explains the difference: the planning model forecasts without knowing current traffic, and the nowcast uses the previous hour.

---

## Task 2: Duplicate feature columns

**Where:** Setup cell, function `feature_columns`.

**Problem:** `dow_cols = [c for c in df.columns if c.startswith("dow_")]` also matches the cyclical columns `dow_sin` and `dow_cos`, which are already in `CALENDAR_FEATURES`. The list has **56 entries but only 54 unique**. On newer scikit-learn versions, passing a DataFrame with duplicate column names to `StandardScaler` raises a `DuplicateError`, so the notebook can crash on a marker's machine.

**Fix:** make the one-hot filters strict:
```python
hr_cols  = [c for c in df.columns if re.fullmatch(r"hr_\d+", c)]
dow_cols = [c for c in df.columns if re.fullmatch(r"dow_\d+", c)]
wx_cols  = [c for c in df.columns if c.startswith("wx_")]
```
(`import re` if it is not already imported.) Then wrap the return value, or the places that build `cols_all`, so that duplicates are impossible: `list(dict.fromkeys(cols))`.

**Acceptance criteria:**
- Add `assert len(cols_all) == len(set(cols_all))` right after the columns are built.
- Print the new feature count (it should be 54).
- Re-run everything. Metrics will change slightly. Update every quoted number everywhere (see Task 9).

---

## Task 3: C1 diagram does not display

**Where:** cell `draw_architecture_diagram(Path("architecture.png"))`.

**Problem:** the function saves the PNG and calls `plt.close(fig)`, so the cell output is only a text line. Only the `.ipynb` is uploaded, so the marker will never see the diagram.

**Fix:** after saving, display it inline in the notebook:
```python
from IPython.display import Image, display
draw_architecture_diagram(Path("architecture.png"))
display(Image("architecture.png"))
```

**Acceptance criteria:**
- The cell output contains an `image/png`, so the diagram is visible in the saved notebook.
- The box labels still read: raw CSV, clean and dedupe, features, chronological split, scaler (train only), models (naive, ridge, MLP), evaluation, error analysis.
- Keep the one-line caption in the C1 markdown.

---

## Task 4: Part E text and the sustainability metric do not match

**Problems (in the sustainability code cell and the Part E markdown):**
1. Markdown says it compares *"test-set MAE improvement per watt-hour"*, but the code computes `test_MAE / train_Wh`. That quantity is meaningless (ridge shows 3.3 million, and a higher number is worse, not better).
2. Markdown says the MLP's MAE gain over naive is "only a few vehicles per hour". It is about 35 vehicles per hour (roughly 13%).
3. Markdown says "Ridge and naive dominate accuracy per joule". Ridge is *worse* than naive (MAE about 555 vs 273), so this is false.

**Fix (code):**
```python
naive_mae = m_naive["MAE"]
sust["MAE_gain_vs_naive"] = naive_mae - sust["test_MAE"]
sust["gain_per_Wh"] = sust["MAE_gain_vs_naive"] / sust["train_Wh"].replace(0, np.nan)
```
- For the MLP, add a row **"MLP incl. tuning"** whose Wh is final fit + tuning grid, and compute its gain per Wh from that total.
- Naive has zero energy and zero gain, so show it as the reference (`—`), not infinity.
- Ridge's gain is negative. Show it as is.

**Fix (markdown):** rewrite the sustainability paragraph so every claim is read off the new table. Quote the real figures: MLP gain over naive in veh/h and %, total MLP energy including tuning in Wh, HistGradientBoosting's gain and its much lower energy. State plainly what the numbers imply (for example that HGB gives more accuracy per Wh than the MLP, and that the MLP's tuning dominates its energy use). Keep the assumption (65 W CPU, energy = power × time) and the formula. Keep the reduction suggestions.

**Acceptance criteria:** no sentence in Part E contradicts the printed table.

---

## Task 5: Part D findings must quote their numbers (and live in markdown)

**Where:** the findings block currently printed by code in the Part D cell.

**Problems:**
- H3 says the holiday and bad-weather segments are "printed above". It must state the numbers.
- H1 should say that adding weather slightly *hurts* the MLP (-1.33%) and barely helps ridge (0.58%).
- The findings are in print output, which is hard for a marker to read.

**Fix:**
1. Keep the code cell that computes the numbers, but store them in variables (`holiday_mae`, `nonholiday_mae`, `bad_wx_mae`, `other_wx_mae`, `weekend_mae`, `weekday_mae`, `rush_mae`, `offpeak_mae`, and so on).
2. Add a **markdown cell** after it with the findings written out. Fill the numbers in from the executed outputs. (If you want them dynamic, render them with `IPython.display.Markdown(f"...")`, but the saved output must show the final text.)
3. H3 must include at minimum: rush hours vs off-peak, holiday vs non-holiday (state n), weekend vs weekday, bad weather vs other. Mention that holiday results use validation + test and why.
4. H2 must state: MLP vs ridge (%), MLP vs naive (%), HGB's result, and one sentence on whether the MLP's extra cost is justified.
5. Keep the "Insights for a transport agency" and "Strengths and limitations" sections, now in markdown, and update them with the Task 1 numbers.

---

## Task 6: Clean up the tests table

**Where:** Part D test table.

**Problems:**
- Row "Rush weekday pred > Sunday early": expected `>702`, actual `5564` mixes a threshold with a raw prediction. Make it readable: expected `rush pred > Sunday-early pred`, actual `rush=<value>, early=<value>`.
- Row "Chronological split": the actual column shows `2016-12-31`, which is not an actual result. Make it show `train max < val min < test min` with the three dates.
- Add a table caption line above it explaining that each row is an expected-vs-actual check.
- Add one short paragraph below it saying what each check proves.

---

## Task 7: Part A leftovers

- Delete the paragraph **"LLM use (Part A drafting)... the student must verify every [VERIFY] citation..."** from inside the Part A body. That belongs only in the final LLM disclosure.
- Do **not** touch the `[VERIFY]` tags. The student will replace them with real, checked references.
- Do not add new citations. If a claim in Part A has no `[VERIFY]` tag and states a specific statistic or result, soften it to a general statement.

---

## Task 8: Documentation consistency

After the re-run in Tasks 1 and 2:
- `README.md`: update the results table. The MLP R² currently says `~0.94`, but the notebook shows about 0.96. Use the real numbers from the executed notebook for every row (MAE, R²), and update the "~13%" and "0.6%" statements if they moved.
- `VIDEO_SCRIPT.md` and `QA_PREP.md`: update every number. Add the nowcast result to the video script (one sentence) and add a Q&A entry: *"Why did your nowcast model get worse before you fixed it?"* Answer: row-based shift across missing hours; fixed with a time-based shift.
- Mention the duplicate-column fix in the Q&A (one line).
- `README.md`: remove the claim "Expect ~15 to 20 minutes" unless it is true for the current notebook. Replace it with the measured total runtime (time the full Run All and quote it).

---

## Task 9: Final checks

1. Restart kernel and Run All. Zero errors, and every cell has saved output.
2. Search the notebook for leftover text such as `TODO`, `Agents.md`, "build specification" and debug prints.
3. Confirm `len(cols_all) == len(set(cols_all))`.
4. Confirm the C1 cell output contains an image.
5. Confirm no sentence in Parts D or E contradicts a printed number.

---

## Do NOT touch (the student does these personally)

- The `[VERIFY]` references in Part A and the References cell.
- The LLM-use disclosure and the "Student actions before upload" block.
- `GITHUB_RAW_URL` (the student fills in the link).
- The demonstration video and the deadline-timezone check.

---

## Final reply from Cursor

When done, reply with:
1. **Before vs after** table: naive, ridge, MLP, HGB (MAE, RMSE, R²), plus planning MAE vs nowcast MAE.
2. The new feature count and confirmation that duplicates are gone.
3. Total Run All runtime.
4. The final text of the Part D findings and the Part E sustainability paragraph.
5. A list of every number in README, VIDEO_SCRIPT and QA_PREP that changed.