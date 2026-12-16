# CURSOR FIX SPEC, ROUND 4 (6COSC020W CW1): Part D/E polish

> Put this file in the project root next to `Cw1_w2052093_KahatuduwageDisanduAnukPerera.ipynb`.
> Paste into Cursor (Agent mode): *"Read CURSOR_FIX_SPEC_ROUND4.md fully and complete every task in order. After each task, stop and summarise what you changed and why."*

Rounds 1 to 3 are done. The code, numbers, tests and docs are consistent. This round improves the **written quality** of Part D (20 marks) and tidies Part E and a few cosmetic items. Edit **in place**. Do not change any model, split, feature or hyperparameter. The metrics must stay the same.

---

## 0. Ground rules

1. **No new modelling.** Do not retrain, retune or change any setting. Every number you write must come from variables already computed in the notebook (or from the saved outputs). Do not type numbers from memory.
2. **Never invent references or statistics.** Do not touch `[VERIFY]` tags, the LLM disclosure, the "Student actions" block, or `GITHUB_RAW_URL`.
3. Write in plain, natural English that a student could say aloud in a demo. No marketing language, no buzzwords.
4. Keep `QUICK_RUN = False` in the saved file. Finish with **Restart & Run All**, zero errors, all verification rows `True`, and confirm the metrics are unchanged (naive 272.9, ridge 554.2, MLP 239.9, HGB 231.3, nowcast 164.5, 54 features).

---

## Task 1: Expand "Insights for a transport agency" (Part D)

**Where:** the Part D findings cell (the code cell that renders the `### Part D — Findings` markdown with `display(Markdown(...))`).

**Problems:**
- The current insights are only two lines.
- They half-contradict the numbers: "Routine weekday peaks are most predictable" sits next to a rush-hour MAE of about 338 vs about 207 off-peak. Peaks are predictable only in **relative** terms (about 5 to 7% error); in **absolute** terms they have the biggest errors.

**Rewrite this section as 4 to 6 short, concrete recommendations.** Fill every number from existing variables (the per-segment MAEs, the hour table, the planning vs nowcast MAEs). Cover:
1. **Where forecasts can be trusted:** daytime weekday hours, where relative error is lowest (state the range, taken from the hour table). Clarify that absolute error is still largest at the rush peaks (state hours and MAE), and why both views matter.
2. **Where to be careful:** holidays (MAE vs non-holiday, with n), bad weather (MAE vs other, with n), weekends (MAE vs weekday), and low-volume night hours (high relative error because the denominator is small).
3. **Planning vs live operation:** the planning model (calendar + weather only) vs the nowcast with true previous-hour volume. State both MAEs and the percentage improvement (compute it from the variables). Say what that means: use the planning model for scheduling and roadworks, and use a nowcast when live loop data is available.
4. **Communicating uncertainty:** recommend showing wider bands or a confidence warning on holidays, storms and night hours, rather than a single number.
5. **What data to add next** (as suggestions, not claims): incident and event feeds, lagged volume, more sensors, post-2018 data.
6. One sentence stating which model the agency should actually use and why. Be honest: HistGradientBoosting has the lowest MAE here and is far cheaper to train, while the MLP meets the module's neural-network requirement and still beats ridge and the naive baseline.

Keep it to about 200 to 300 words.

---

## Task 2: Expand "Strengths and limitations" (Part D)

**Problems:** only 3 bullets, and one ("Split ends at 23:59:59...") is a method note, not a limitation.

**Replace with two clearly labelled lists:**

**Strengths** (3 to 4 bullets, with numbers from variables): strict chronological split with the scaler fit on train only; a verification table where every check passes; ablations (calendar vs weather) and a seed-variability check (mean and std from the existing variables); honest comparison against a naive baseline and an extra HGB benchmark; the data-quality problems found and fixed during testing (holiday flag, duplicate columns, row-based lag).

**Limitations** (6 to 8 bullets, each stated plainly):
- Single sensor on one corridor; 2012 to 2018 only, so it may not generalise to other places or later traffic patterns.
- About 22.8% of hours are missing (state the exact figure from the cleaning log). The model was not trained on those hours, and no values were interpolated.
- The test year is only 9 months (Jan to Sep 2018), so seasonal coverage is incomplete.
- Few holiday hours in the test set alone (state the count from the variable), so holiday results use validation + test and are less reliable.
- Only 6 MLP configurations were tuned; the final model uses one seed (state the std across seeds).
- No incident, event or road-works data, and no prediction intervals.
- The MLP beats the naive baseline by about 12%, so the practical gain is modest and HGB beats it again.
- Weather barely helps (ridge 0.57%) and slightly hurts the MLP (-1.69%), so weather features may add noise.

Compute the percentages and counts from variables; do not hard-code them.

---

## Task 3: Fix the H2 wording

**Where:** the H2 sentence in the findings: *"MLP is taught-module prototype; HGB is slightly stronger on this tabular task."*

**Rewrite as natural sentences**, for example: "The MLP improves on ridge by X% and on the naive baseline by Y%. HistGradientBoosting reaches a slightly lower MAE (Z), so on this tabular problem a tree ensemble is the stronger and much cheaper model. I still implemented the MLP because it is the neural-network technique from the module and it clearly beats ridge." Keep the numbers dynamic (X, Y, Z from variables).

Also reword H1 so it reads smoothly: say the weather gain for ridge and the small loss for the MLP in one clean sentence each, then the conclusion ("calendar features explain almost all of the predictable pattern").

---

## Task 4: Label the walk-forward table

**Where:** Part D, the cell that prints the table with columns `year` and `MAE` (2015 to 2018).

**Problem:** the output has no title, so it is not clear which model or method it shows.

**Fix:**
- Print a clear header above it stating the model and method, for example `Walk-forward by year (<model name>, trained on all earlier years, tested on that year):`. Use whatever the code actually does. Read the code first, and describe it accurately.
- Rename the column to `MAE_<model>` or add the model name to the title.
- Add a one-sentence interpretation below it (is the error stable across years or not?) using the printed values. If the table shows the ridge model, say so plainly and consider adding the MLP or naive column for comparison only if it takes no retraining beyond what the code already does. If that would require new training, skip it.

---

## Task 5: Part E, rewrite in full sentences

**Where:** Part E markdown. Currently telegraphic (for example "naive/HGB defaults; `QUICK_RUN` for dev; retrain on drift; early stopping; edge CPU inference").

**Rewrite to about 350 to 450 words** while keeping all the existing facts and numbers. Structure:

**Equality, diversity, inclusion and ethics**
- Fairness across conditions: the model is less accurate for holidays, weekends, storms and low-volume night hours (quote the numbers). Explain who could be affected (night-shift workers, holiday travellers) as a *possible* concern, and state clearly that the data cannot measure this directly.
- Data bias: single sensor, one corridor, one US city, 2012 to 2018.
- Accessibility: the colour-blind palette is set in Setup; the figures have text captions; the video describes the plots verbally.
- Ethics: aggregate counts only, no personal data. The main risk is over-trusting forecasts during incidents, and what to do about it (show uncertainty, keep a human operator in the loop).

**Environmental sustainability**
- Explain the energy method in a sentence (assumed 65 W CPU, Wh = watts × seconds ÷ 3600) and what `MAE_gain_vs_naive` and `gain_per_Wh` mean.
- Quote the real numbers from the table: MLP final fit Wh, MLP including tuning Wh, HGB Wh, and the gain per Wh for each. Say plainly that HGB gives much more accuracy gain per Wh than the MLP, and that tuning dominates the MLP's energy use.
- Mention storage: CSV size and in-memory size from the printed values.
- Concrete reduction measures in full sentences: use HGB or the naive model where accuracy is enough, smaller tuning grids and early stopping, retrain only when error drifts, run inference on CPU or edge hardware, `QUICK_RUN` for development.
- Keep the measured runtime sentence (default about 5 minutes).

Do not add claims the notebook does not support.

---

## Task 6: Cosmetic fix, ridge `gain_per_Wh`

**Where:** the energy table. Ridge shows `gain_per_Wh = -245116.96`, which is technically right but looks odd.

**Fix:** keep the numeric column in the dataframe, but in the **displayed** table show `worse than naive` (or `n/a`) for rows where `MAE_gain_vs_naive <= 0`. Add a one-line note under the table explaining this. Do not change the underlying calculation.

---

## Task 7: README tidy (small)

- In `README.md`, remove the phrase "(round 3)" from the tuning line and any other mention of review rounds. Keep it factual: "6-config MLP grid, `max_iter` 80/100, tuning about 154 s".
- Keep the "not for upload" note for the `agents*.md` files.
- Update any number only if it actually changed (it should not).

---

## Task 8: Final checks

1. Restart & Run All, zero errors, all verification rows `True`.
2. Confirm the metrics are identical to before: naive 272.9, ridge 554.2, MLP 239.9, HGB 231.3, nowcast 164.5, 54 features. If any changed, stop and report why.
3. Confirm every sentence in Part D and Part E agrees with the printed tables.
4. Print the word count of Part D insights, Part D limitations, and Part E.

---

## Do NOT touch (the student does these personally)

- All `[VERIFY]` references in Part A and the References cell.
- The LLM-use disclosure and the "Student actions before upload" block.
- `GITHUB_RAW_URL`.
- The video and the deadline-timezone check.

---

## Final reply from Cursor

When done, reply with:
1. Confirmation that the metrics are unchanged (list them).
2. The final text of: Insights, Strengths and limitations, and H1/H2.
3. The final text of Part E.
4. What the walk-forward table actually shows (model and method) and the new header.
5. Word counts for the sections above.