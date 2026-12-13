# CURSOR PROJECT SPEC: 6COSC020W Applied AI, Coursework 1

> Put this file in the project root (rename to `AGENTS.md` or paste into `.cursorrules` if you like).
> Work through the phases IN ORDER. After each phase, stop and summarise what you did in plain English so the student can follow it.

---

## QUICK START: paste this into Cursor (Agent mode)

> Read `CURSOR_PROJECT_SPEC.md` fully. Complete the ENTIRE coursework in one run: build the single notebook `Cw1_<StudentNumber>_<FullName>.ipynb` containing Parts A, B, C, D and E, with all code executed and outputs saved. Follow Phases 1 to 8 in order without stopping to ask for confirmation, except where a student action is required. Include the stretch analyses (ablation, seed variability, walk-forward validation, tree-based comparison, planning vs nowcasting). Write all written sections in full, within the word limits, using the real numbers from the executed notebook. Do not invent references: use `[VERIFY]` where unsure. When finished, run Restart and Run All to confirm it executes cleanly, then give me a summary of results, a list of anything I must do myself, and a list of `[VERIFY]` items. Also write `VIDEO_SCRIPT.md` (a 5-8 minute speaking script matching the notebook) and `QA_PREP.md` (15 likely examiner questions with short answers based on this project).

**Before running it, the student must:** (1) confirm the FYP does not overlap, (2) download the CSV into `data/`, (3) tell Cursor their student number and full name.

**After it finishes, the student must:** read the notebook, replace every `[VERIFY]` with a real checked source, edit the written parts into their own voice, record the video, and keep the LLM-use disclosure accurate.

---

## 0. Ground rules for the assistant

1. **The student must be able to explain every line.** Prefer simple, readable code with comments explaining *why*. No clever one-liners.
2. **Never invent references.** Only cite sources you are certain exist. If unsure, write `[VERIFY: description]` so the student can look it up. Fabricated citations lose marks and count as misconduct.
3. **Disclose LLM use.** The brief requires stating how an LLM was used. Add the disclosure block (Section 9) to the notebook.
4. **Do not overclaim.** Report the real numbers the code produces. If the neural network does not beat the baseline, say so and explain why. Honest critical evaluation scores higher than inflated results.
5. **Self-contained notebook.** The marker must run it with no modification: fixed random seeds, relative paths, data included (see Section 3).
6. Final file name: `Cw1_<StudentNumber>_<FullName>.ipynb` (e.g. `Cw1_w123456_HamzaAbada.ipynb`). Ask the student for the number and name.
7. Use Python 3.10+, `pandas`, `numpy`, `scikit-learn`, `matplotlib`, `seaborn` (optional). Avoid heavy dependencies.

---

## 1. Assignment summary (from the brief)

- **Module:** 6COSC020W Applied AI, University of Westminster. 50% of module. Due **6 Jan 2027, 1:00pm**.
- **Deliverables:** (a) Jupyter notebook `.ipynb` report + implementation, (b) presentation video demonstrating it and justifying technique choice. **50% penalty if the student cannot demonstrate the work.**
- **Technique rule:** implement one technique *taught in the module* (Neural Networks, clustering, regression, search, minimax, agentic systems, deep learning, CNNs, RL). Extras only if justified in addition.
- **FYP rule:** domain AND technique must differ from the student's FYP, otherwise self-plagiarism. **Student must confirm this before starting.**
- **Data rule:** include input data in the notebook, with >1000 data points for ML.

### Mark scheme
| Part | Marks | Content |
|---|---|---|
| A | 10 | Literature review, 500-1000 words, how AI is applied in the domain, with references and LLM-use statement |
| B | 12 | Compare 3 techniques, 4 marks each, 200-400 words per technique |
| C | 48 | Diagram [5], input data description [4], pre-processing [4], prototype: data handling [5], code quality [5], technique implementation [20], output and visualisation [5] |
| D | 20 | Testing methods and expected-vs-actual [5], interpretation and insights [10], strengths and limitations [5] |
| E | 10 | EDI: bias, fairness, accessibility, ethics [5]; environmental sustainability: compute, storage, reduction suggestions [5] |

---

## 2. Chosen project

- **Domain:** Transportation / Traffic control
- **Goal statement (use verbatim in the notebook):**
  > *Predict hourly traffic volume on a major interstate highway from calendar and weather information, by comparing Regression, Neural Networks and Clustering, and implementing a Neural Network (MLP) prototype evaluated against a regression baseline.*
- **Research question (state it right after the goal, and answer it explicitly in Part D):**
  > *How much of hourly highway traffic volume can be predicted from the calendar alone versus calendar plus weather, does a neural network add measurable value over a simple regression baseline, and where does the model fail?*
- **Sub-questions / hypotheses (write these before running experiments, then confirm or reject them with evidence):**
  - H1: Calendar features (hour, day of week, holiday) explain most of the variance; weather adds only a small improvement.
  - H2: The MLP beats linear/ridge regression, because hour and weekday interact non-linearly, but the gain may be small relative to its cost.
  - H3: Errors are largest at rush hours, on holidays and in snow/heavy rain.
  - Report honestly if a hypothesis is rejected. A rejected hypothesis with good evidence scores well.
- **Three techniques compared in Part B:** (1) Regression (linear/ridge), (2) Neural Network (MLP), (3) Clustering (K-means).
- **Technique implemented in Part C:** Neural Network (MLP regressor) with Regression and a naive baseline as comparison points.
- **Clustering framing:** clustering does not predict values by itself. In Part B, present it as *unsupervised pattern discovery* (rush-hour / weekend / holiday traffic profiles) and as a way to engineer a "traffic regime" feature. Optionally run a small K-means analysis in Part D to interpret results.

---

## 3. Data

- **Dataset:** *Metro Interstate Traffic Volume*, UCI Machine Learning Repository. Hourly westbound traffic volume on I-94 between Minneapolis and St Paul, Minnesota, with weather and holiday data, Oct 2012 to Sep 2018. About 48,000 rows.
- **Licence:** CC BY 4.0, so cite the UCI repository and the dataset donor in the references. `[VERIFY: exact citation text on the UCI page]`
- **Columns (verify on load):** `holiday`, `temp` (Kelvin), `rain_1h`, `snow_1h`, `clouds_all`, `weather_main`, `weather_description`, `date_time`, `traffic_volume` (target).
- **Download step:** first try to fetch the dataset yourself with the terminal, from the UCI repository page "Metro Interstate Traffic Volume" (dataset id 492 `[VERIFY]`), either via the `ucimlrepo` package (`pip install ucimlrepo`, then `fetch_ucirepo(id=492)`) or by downloading the zip from the UCI site. Save the CSV to `data/Metro_Interstate_Traffic_Volume.csv`. Check that the row count is about 48,000 and the columns match. Only if the download fails, ask the student to download it manually and place it in `data/`.
- **Making the notebook self-contained:** the CSV is small (a few MB). Ship it next to the notebook and load via relative path, AND add a fallback cell that downloads from the UCI URL if the file is missing. If the marker needs a single file only, embed the CSV as a compressed base64 string in a cell and decode it to a DataFrame. Explain this choice in a markdown cell.
- **Known data quirks (handle and document each; this earns the pre-processing marks):**
  - Duplicate `date_time` rows (multiple weather descriptions per hour): aggregate or keep one, and justify.
  - Missing hours in the time series: check and report the gaps; do not silently interpolate the target.
  - Impossible values: `temp == 0` Kelvin rows and a very large `rain_1h` outlier. Detect, show, and treat them (drop or cap), and justify.
  - `holiday` is mostly "None" with the holiday name on one row only: convert to a binary `is_holiday` flag for the whole day.
  - Temperature in Kelvin: convert to Celsius for readability.

---

## 4. Phase plan

### Phase 1: Notebook skeleton
Create a notebook with headed sections matching the marking scheme: Title and student details, Part A, Part B, Part C (C1 diagram, C2 input data, C3 pre-processing, C4 prototype), Part D, Part E, References, LLM-use disclosure. Add a short intro and the goal statement.

### Phase 2: Data loading and exploration (Part C2)
- Load, show shape, dtypes, head, `describe()`, missing values, date range.
- Plots: traffic volume over time, average volume by hour of day (weekday vs weekend), by month, by weather type, by holiday vs non-holiday.
- Markdown cell describing the input format: tabular time series, one row per hour, input features vs target, units, and source. (4 marks.)

### Phase 3: Pre-processing (Part C3)
Each step gets a markdown justification (4 marks).
1. Parse `date_time`, sort chronologically, handle duplicates and gaps.
2. Clean impossible values (see quirks).
3. Feature engineering: `hour`, `day_of_week`, `month`, `is_weekend`, `is_holiday`, **cyclical encoding** (sin/cos) for hour, day of week and month, Celsius temperature, one-hot of `weather_main`.
4. **Do NOT use lagged traffic volume as an input** in the main model, because the goal is prediction from calendar and weather only. Mention lag features as future work (and note the leakage and availability trade-off).
5. **Chronological split:** train = 2012 to 2016, validation = 2017, test = 2018 (adjust to the actual dates, and keep roughly 70/15/15). **Never use a random split on time-series data.** Add an `assert` that `train.date.max() < val.date.min() < test.date.min()`.
6. Scale numeric features with `StandardScaler` **fit on the training set only**, then apply to validation and test.

### Phase 4: Models (Part C4)
Set `RANDOM_SEED = 42` everywhere.
1. **Naive baseline:** mean traffic by (day_of_week, hour) computed on training data only.
2. **Regression baseline:** `LinearRegression` and `Ridge` (tune alpha on validation).
3. **Main model: MLP** (`sklearn.neural_network.MLPRegressor`). Start with something like two hidden layers (64, 32), ReLU, Adam, `early_stopping=True`. Tune a small grid (layer sizes, alpha, learning rate) on the **validation** set only, and show the results as a table. Plot the loss curve.
4. Evaluate every model on validation during tuning and on the **test set once** at the end.
5. **Feature ablation study (answers the research question):** train and evaluate Ridge and the MLP on three feature sets, using identical splits and seeds:
   - (a) calendar features only (hour, day of week, month, is_weekend, is_holiday, cyclical encodings)
   - (b) weather features only (temp, rain, snow, clouds, weather_main)
   - (c) calendar + weather
   Present a 2x3 results table (model x feature set) with MAE, RMSE, R², and a bar chart. Compute the % improvement of (c) over (a) to quantify how much weather adds.
6. Record for each model: MAE, RMSE, R², training time, prediction time (per 1,000 predictions), number of parameters (for the MLP).
7. Visualisations: actual vs predicted over a one-to-two-week window of the test set, scatter of predicted vs actual, residual histogram, metrics comparison bar chart, model-comparison table.

### Phase 5: Diagram (Part C1)
Create a high-level architecture/data-flow diagram **inside the notebook** (matplotlib boxes and arrows, or `graphviz` if available). Flow: UCI CSV -> cleaning -> feature engineering -> chronological split -> scaling (fit on train) -> {Naive, Ridge, MLP} -> evaluation (MAE/RMSE/R2/time) -> fairness and sustainability analysis -> insights. Also save as `architecture.png`.

### Phase 6: Testing and evaluation (Part D)
Write these as clearly labelled cells:
- **Correctness tests (5 marks):** `assert` checks (no NaNs after pre-processing, expected columns/shape, no train/test time overlap, scaler fit only on train, predictions non-negative or clipped, sanity check with a hand-computed MAE on a small sample). Compare expected vs produced results in a small table.
- **Validation methods:** compare against the baselines, `TimeSeriesSplit` cross-validation, repeat the MLP over 5 random seeds and report mean and standard deviation, residual analysis.
- **Interpretation (10 marks):** where does the model do well and badly (rush hours, holidays, snow/rain, extreme weather)? Use error-by-segment tables and plots. Explain the insights in domain terms (e.g. calendar effects dominate weather effects; what this means for traffic management, signal timing, or driver information). Optional: K-means on daily 24-hour profiles to show traffic regimes and link them to where the model errs. Optional: permutation feature importance.
- **Answer the research question explicitly (part of the 10 insight marks):** write a short "Findings" section that revisits H1 to H3 one by one: supported or rejected, with the numbers that show it. Then state the practical conclusion (e.g. is a cheap model good enough? when is the MLP worth its extra cost?).
- **Stretch analyses for higher marks (do these in priority order, only as time allows; each should be short and well explained):**
  1. **Walk-forward validation:** train on years 1..k, test on year k+1, repeated. Plot error per year to look for concept drift.
  2. **Seed variability:** report mean and standard deviation of MAE/RMSE for the MLP over at least 5 seeds, and say whether the MLP's advantage over ridge is larger than that variation.
  3. **Stronger-baseline check (clearly justified extra technique):** one tree-based model (e.g. `RandomForestRegressor` or `HistGradientBoostingRegressor`) as a comparison point, with a justification paragraph that this is in addition to the module techniques, as the brief requires. Tabular data often favours tree models, so discuss honestly whether the MLP is the best choice.
  4. **Two forecasting scenarios, clearly labelled:** (i) the main model with no lagged volume (planning scenario: future calendar and forecast weather); (ii) an extra model that adds the previous hour's volume (nowcasting scenario). Compare and explain that (ii) is more accurate but only usable when live sensor data is available.
  5. **Permutation feature importance** on the test set to show which features drive the predictions.
  6. **Prediction intervals** (e.g. empirical residual quantiles by hour) to show uncertainty, not just point predictions.
- **Strengths and limitations (5 marks):** single sensor location, 2012 to 2018 data, no incidents/accidents/events, no lag features, weather simplification, one season structure, concept drift (post-2018 changes such as COVID-era travel patterns).

### Phase 7: EDI and sustainability (Part E)
- **EDI (5):** use the real results where possible. Error by hour, weekday/weekend, holiday/non-holiday and weather condition (does the model perform worse in exactly the situations when people most need accurate information, e.g. snow, early-morning shift workers?). Discuss single-sensor coverage bias (one highway segment does not represent neighbourhoods without sensors), possible diversion of traffic onto residential streets, accessibility of outputs (colour-blind-friendly plots, alt text, plain-language summaries), privacy (aggregate counts, no individuals) and responsible use.
- **Sustainability (5):** report actual training time, prediction time, parameter count, and file sizes. Estimate energy using a stated assumption (e.g. CPU wattage x time) and show the arithmetic; `codecarbon` is optional and only if it installs cleanly. Compare the energy cost of ridge vs MLP and discuss the accuracy gain per cost. Data storage: size of the dataset and how it would scale to many sensors. Reduction suggestions: smaller models, retrain only when drift is detected, model reuse, efficient hardware, scheduled low-carbon-grid training, quantisation or pruning.

### Phase 8: Written parts (A and B): student must review these
- **Part A (500-1000 words):** how AI is applied in transport and traffic management: traffic flow forecasting with regression/time series (ARIMA), neural networks (MLP, LSTM, graph neural networks such as DCRNN/STGCN-style models), signal control with reinforcement learning, incident detection, route guidance, and intelligent transport systems. Cover the notable results and the limits. **Use only real sources.** Suggested places for the student to find them: Google Scholar, IEEE Xplore, ScienceDirect (search "traffic flow prediction deep learning survey"). Mark every uncertain reference with `[VERIFY]`. Use Harvard referencing. Include the LLM-use statement.
- **Part B (200-400 words per technique):** for each of Regression, Neural Networks and Clustering: how it applies to hourly traffic prediction, input data needed, expected output, strengths, weaknesses, data availability, setup time, time to produce results. End with a justification for choosing the Neural Network for implementation, noting that it is taught in the module and why it suits non-linear interactions between hour, weekday and weather, while being honest that ridge regression is a strong, cheap baseline.

---

## 5. Code quality checklist (5 marks)
- Functions for repeated steps (`clean_data()`, `make_features()`, `evaluate_model()`), with docstrings.
- Constants at the top (seed, split dates, paths).
- No hard-coded absolute paths.
- Markdown explanation before every code section; short comment on non-obvious lines.
- Restart-and-run-all must pass with no errors before submission.

## 6. Output and visualisation checklist (5 marks)
- Every plot has a title, axis labels with units, and a legend where needed.
- Final comparison table of all models.
- One summary cell stating the key results in words.

## 7. Presentation video: outline for the student
Student records this personally (the brief requires a demonstration). Suggested structure, about 5 to 8 minutes:
1. Goal and domain (30s)
2. Why these three techniques and why the MLP (1 min)
3. Data and pre-processing, including the chronological split and why (1.5 min)
4. Live run through the notebook: model results and plots (2 min)
5. Key findings, limitations and EDI/sustainability (1.5 min)

Student should be ready to answer: Why a chronological split? Why scale only on train? Why does the baseline do so well/badly? What would you change with more time?

## 8. Final pre-submission checklist
- [ ] FYP overlap checked (domain and technique differ)
- [ ] Research question and H1 to H3 stated up front, and each answered in Part D with evidence
- [ ] Ablation table (calendar / weather / both x Ridge / MLP) included
- [ ] Notebook runs top to bottom with a fresh kernel
- [ ] Data included or loads with a fallback
- [ ] All references real and in Harvard format; no `[VERIFY]` left
- [ ] LLM-use disclosure included
- [ ] File name format correct
- [ ] Word counts: A 500-1000, B 200-400 per technique
- [ ] Video recorded; submitted before 1:00pm on 6 Jan 2027

## 9. LLM-use disclosure (template, student to edit so it is accurate)
> *An LLM (Claude / Cursor) was used to help plan the project structure, generate and debug code, and draft sections of the text. The student reviewed, ran and understood all code, verified all references independently, and is responsible for the final content. [Student: describe exactly what you did yourself.]*
