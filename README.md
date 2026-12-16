# Hourly I-94 traffic forecasting (6COSC020W CW1)

**Kahatuduwage Disandu Anuk Perera** · **W2052093**  
Module: **6COSC020W Applied AI** · University of Westminster

This repository supports Coursework 1: predict **hourly westbound traffic volume** on Minneapolis–St Paul **I-94** from **calendar** and **weather** features, compare **regression**, **MLP**, and **K-means** interpretation, and evaluate an **MLP prototype** against honest baselines.

> **Blackboard upload:** only `Cw1_w2052093_KahatuduwageDisanduAnukPerera.ipynb` (with outputs from a full Run All). Other files here are for reproducibility and viva prep.

---

## Research question

*How much of hourly highway traffic can be predicted from the calendar alone versus calendar plus weather? Does a neural network add measurable value over a simple regression baseline, and where does the model fail?*

**Hypotheses (tested in Part D):**  
**H1** — calendar dominates weather · **H2** — MLP beats ridge with modest gain vs naive · **H3** — largest errors at rush, holidays, and bad weather.

---

## Main results (test set: Jan–Sep 2018+)

| Model | MAE (veh/h) | RMSE | R² |
|--------|-------------|------|-----|
| Naive (weekday × hour mean) | 272.9 | 473.1 | 0.943 |
| Ridge | 554.2 | 752.5 | 0.855 |
| **MLP (planning)** | **239.9** | 407.2 | **0.957** |
| HistGradientBoosting | **231.3** | 379.6 | **0.963** |

- **54** engineered features (calendar cyclical, hour/dow dummies, weather one-hots).  
- **Planning MLP** (no live volume): **239.9** MAE. **Nowcast** (true previous-hour volume, time-based lag): **164.5** MAE.  
- **HistGradientBoosting** has the lowest MAE here; the **MLP** is the module neural-network prototype and still beats ridge and the naive baseline.

Split: train ≤ 2016, validation 2017, test 2018+ (chronological; scaler fit on train only).

---

## What is in the notebook?

| Part | Content |
|------|---------|
| **A** | Literature review (ITS forecasting, regression, deep learning, clustering, RL) |
| **B** | Three techniques applied to this problem (ridge, MLP, K-means) |
| **C** | Data pipeline, preprocessing, **6-config MLP tuning**, models, plots |
| **D** | Verification tests, segment errors, agency insights, strengths/limitations |
| **E** | EDI and environmental sustainability (energy table, runtime) |

The notebook is **self-contained**: it can load data from `data/`, **ucimlrepo**, or UCI; optional `GITHUB_RAW_URL` in the Setup cell for a raw GitHub CSV link.

---

## Quick start

**Requirements:** Python 3.10+, Jupyter.

```bash
pip install pandas numpy scikit-learn matplotlib seaborn ucimlrepo jupyter
```

1. Clone this repo (or download the notebook + `data/`).  
2. Open `Cw1_w2052093_KahatuduwageDisanduAnukPerera.ipynb`.  
3. **Kernel → Restart & Run All** with `QUICK_RUN = False` in the Setup cell.

**Runtime:** default run is roughly **10–20 minutes** on a laptop CPU (last full run **~1051 s**; MLP tuning **~270 s** — both vary with load). Set `QUICK_RUN = True` only for a faster smoke test (metrics differ slightly).

If `data/Metro_Interstate_Traffic_Volume.csv` is missing, enable internet so UCI / `ucimlrepo` fallbacks can run, or set `GITHUB_RAW_URL` to a raw link to the CSV.

---

## Repository layout

```
Applied-AI-CW-Final/
├── Cw1_w2052093_KahatuduwageDisanduAnukPerera.ipynb   # coursework deliverable
├── data/
│   └── Metro_Interstate_Traffic_Volume.csv            # UCI dataset (local copy)
├── README.md
├── VIDEO_SCRIPT.md                                    # demo script (not for upload)
└── QA_PREP.md                                         # examiner Q&A notes (not for upload)
```

`architecture.png` is created when the C1 pipeline diagram cell runs (gitignored).

---

## Dataset

[Metro Interstate Traffic Volume](https://archive.ics.uci.edu/dataset/492/metro+interstate+traffic+volume) (UCI id **492**): hourly volumes for westbound I-94 (ATR 301), 2012–2018, with weather and holiday fields.

Citation: Hogue, J. (2019) *Metro Interstate Traffic Volume* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5X60B

---

## Supporting materials

- **`VIDEO_SCRIPT.md`** — spoken walkthrough (Parts A–E) for the recorded demo.  
- **`QA_PREP.md`** — short answers for common viva questions (metrics, bugs fixed, split, EDI).

---

## Deadline

**6 January 2027, 1:00 pm** — confirm timezone (IST vs UK) with the module leader before submitting.