# Applied AI — Coursework 1 (6COSC020W)

**Student:** Kahatuduwage Disandu Anuk Perera · **ID:** W2052093  
**Module:** 6COSC020W Applied AI, University of Westminster  

---

## Project summary

Predict **hourly traffic volume** on westbound **I-94** (Minneapolis–St Paul) from **calendar and weather**, comparing regression, MLP, and clustering, with an **MLP prototype** vs **naive** and **ridge** baselines.

| Deliverable | File |
|-------------|------|
| Notebook | `Cw1_w2052093_KahatuduwageDisanduAnukPerera.ipynb` |
| Dataset | `data/Metro_Interstate_Traffic_Volume.csv` |
| Pipeline diagram | Part C1 (inline in notebook + `architecture.png`) |

Supporting: `VIDEO_SCRIPT.md`, `QA_PREP.md`, `agents2.md` (review checklist — not for upload).

---

## Results (2018+ test hold-out, last Run All)

| Model | MAE (veh/h) | RMSE | R² |
|--------|------------:|-----:|---:|
| Naive (dow×hour) | 273.0 | 472.8 | 0.943 |
| Ridge | 554.8 | 753.7 | 0.854 |
| **MLP** | **239.8** | 405.2 | **0.958** |
| HistGradientBoosting (extra) | 230.8 | 380.4 | 0.963 |

**Planning vs nowcast (MLP):** planning MAE **239.8** (calendar + weather only) vs nowcast with true **t−1 h** volume **167.6** (hour-based lag; ~2,591 rows dropped without a previous hour).

**Features:** 54 unique columns (cyclical `dow_*` no longer duplicated in one-hot list).

**Runtime:** full **Restart & Run All** ≈ **1,516 s (~25 min)** on this machine (MLP tuning grid dominates).

---

## Run

```bash
pip install pandas numpy scikit-learn matplotlib seaborn ucimlrepo jupyter
```

Open `Cw1_w2052093_KahatuduwageDisanduAnukPerera.ipynb` → **Kernel → Restart & Run All** (allow ~25+ min on CPU).

Data: `data/` or UCI fallbacks; optional `GITHUB_RAW_URL` in Setup.

**Due:** 6 Jan 2027, 1:00 pm (confirm timezone with module leader).