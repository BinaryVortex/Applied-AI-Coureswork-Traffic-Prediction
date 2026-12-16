# Applied AI — Coursework 1 (6COSC020W)

**Student:** Kahatuduwage Disandu Anuk Perera · **ID:** W2052093  
**Module:** 6COSC020W Applied AI, University of Westminster  
**Repository:** coursework backup and submission artefacts for CW1.

---

## Project summary

This project **predicts hourly traffic volume** on westbound **I-94** (Minneapolis–St Paul) using **calendar and weather** inputs. It compares **regression**, **neural networks (MLP)**, and **clustering** (interpretation), and implements an **MLP regressor** evaluated against **naive** and **ridge** baselines.

**Research question:** How much volume can be explained by calendar alone vs calendar + weather, does an MLP beat a simple regression baseline, and where does the model fail?

| Deliverable | File |
|-------------|------|
| Notebook (report + code) | `Cw1_w2052093_KahatuduwageDisanduAnukPerera.ipynb` |
| Dataset | `data/Metro_Interstate_Traffic_Volume.csv` |
| Pipeline diagram | `architecture.png` (generated under Part C1) |
| Video | Record separately per module brief |

Supporting (not for Blackboard unless useful): `VIDEO_SCRIPT.md`, `QA_PREP.md`, `Agents.md` (fix checklist).

---

## Results (2018+ test hold-out)

*From last successful **Restart & Run All** (holiday-flag fix applied).*

| Model | Test MAE (veh/h) | Test R² (see notebook) |
|--------|------------------|-------------------------|
| Naive (weekday × hour mean) | 273.0 | ~0.94 |
| Ridge (calendar + weather) | 554.8 | ~0.85 |
| **MLP (prototype)** | **238.2** | ~0.94 |
| HistGradientBoosting (extra) | 230.8 | ~0.95 |

Calendar features dominate; ridge weather ablation gain ≈**0.6%** MAE. The MLP beats ridge strongly and naive by ~**13%** MAE, but **HistGradientBoosting** is slightly best on this tabular setup. Expect **~15–20 minutes** CPU time for the full MLP tuning grid + ablation.

---

## Repository layout

```
Applied-AI-CW-Final/
├── README.md
├── Cw1_w2052093_KahatuduwageDisanduAnukPerera.ipynb
├── architecture.png
├── data/
│   └── Metro_Interstate_Traffic_Volume.csv
├── VIDEO_SCRIPT.md
├── QA_PREP.md
└── Agents.md
```

---

## Dataset

- **Name:** Metro Interstate Traffic Volume  
- **Source:** [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/492/metro+interstate+traffic+volume) (ID 492)  
- **Licence:** CC BY 4.0 — cite UCI and the dataset donor in your references (see notebook Part A).  
- **Size:** ~48,204 hourly rows (Oct 2012 – Sep 2018).

The notebook loads `data/Metro_Interstate_Traffic_Volume.csv`. If the file is missing, it attempts `ucimlrepo`, the archive gzip URL, or `GITHUB_RAW_URL` (optional constant in Setup).

---

## Requirements

- **Python** 3.10+  
- **Packages:** `pandas`, `numpy`, `scikit-learn`, `matplotlib`, `seaborn` (optional: `ucimlrepo` for auto-download only)

```bash
pip install pandas numpy scikit-learn matplotlib seaborn ucimlrepo jupyter
```

---

## How to run

1. Open the project folder in Jupyter or VS Code.
2. Open `Cw1_w2052093_KahatuduwageDisanduAnukPerera.ipynb`.
3. **Kernel → Restart & Run All** (allow time for MLP tuning).

---

## Student checklist before submission

- [ ] FYP does not overlap domain + technique  
- [ ] Replace all `[VERIFY]` references in the notebook  
- [ ] Complete the LLM-use disclosure honestly  
- [ ] Record the demonstration video  
- [ ] Upload only the `.ipynb` (with embedded outputs) if that is what the brief requires  

**Due:** 6 January 2027, 1:00 pm (confirm timezone with module leader).