# Applied AI — Coursework 1 (6COSC020W)

**Student:** Kahatuduwage Disandu Anuk Perera · **W2052093**

Notebook: **`Cw1_w2052093_KahatuduwageDisanduAnukPerera.ipynb`** · Data: `data/Metro_Interstate_Traffic_Volume.csv`

---

## Results (2018+ test, last Run All)

| Model | MAE | RMSE | R² |
|--------|-----|------|-----|
| Naive | 272.9 | 473.1 | 0.943 |
| Ridge | 554.2 | 752.5 | 0.855 |
| **MLP** | **239.9** | 407.2 | **0.957** |
| HistGradientBoosting | 231.3 | 379.6 | 0.963 |

**Planning MLP:** 239.9 MAE · **Nowcast** (t−1 h lag): **164.5** MAE · **54** unique features  

**Runtime:** `QUICK_RUN = False` — roughly **10–20 minutes** on a laptop CPU (last Run All **1051 s**, ~18 min; varies with machine load). `QUICK_RUN = True` is a much shorter smoke test for development (metrics differ slightly). Submit with **`QUICK_RUN = False`**.

**Tuning:** 6-config MLP grid, `max_iter` 80/100 — tuning ~**270 s** on last Run All (varies with machine load).

---

## Run

```bash
pip install pandas numpy scikit-learn matplotlib seaborn ucimlrepo jupyter
```

**Kernel → Restart & Run All.** See **How to run** in the notebook for `QUICK_RUN` and `GITHUB_RAW_URL`.

Supporting: `VIDEO_SCRIPT.md`, `QA_PREP.md`, `agents*.md` (local checklists, not for upload).

**Due:** 6 Jan 2027, 1:00 pm — confirm timezone with module leader.