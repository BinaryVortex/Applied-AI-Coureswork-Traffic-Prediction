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
| Notebook (report + code) | `Cw1_W2052093_KahatuduwageDisanduAnukPerera.ipynb` |
| Dataset | `data/Metro_Interstate_Traffic_Volume.csv` |
| Pipeline diagram | `architecture.png` (also generated in Part D) |
| Video | Record separately per module brief |

Supporting (not for Blackboard unless useful): `VIDEO_SCRIPT.md`, `QA_PREP.md`, `Agents.md` (build spec).

---

## Results (2018 test hold-out, indicative)

| Model | Test MAE (veh/h) | Test R² |
|--------|------------------|---------|
| Naive (weekday × hour mean) | ~273 | ~0.94 |
| Ridge (calendar + weather) | ~557 | ~0.85 |
| **MLP (prototype)** | **~252** | **~0.95** |

Calendar features dominate; weather adds only a small ridge MAE gain (~1%). The MLP slightly beats the naive baseline; ridge is weaker without hour×weekday interactions. See Part D in the notebook for H1–H3 and segment errors.

---

## Repository layout

```
Applied-AI-CW-Final/
├── README.md
├── Cw1_W2052093_KahatuduwageDisanduAnukPerera.ipynb
├── architecture.png
├── data/
│   └── Metro_Interstate_Traffic_Volume.csv
├── VIDEO_SCRIPT.md          # optional — presentation script
├── QA_PREP.md               # optional — viva-style Q&A
└── Agents.md                # optional — Cursor build specification
```

---

## Dataset

- **Name:** Metro Interstate Traffic Volume  
- **Source:** [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/492/metro+interstate+traffic+volume) (ID 492)  
- **Licence:** CC BY 4.0 — cite UCI and the dataset donor in your references (see notebook Part A).  
- **Size:** ~48,204 hourly rows (Oct 2012 – Sep 2018).

The notebook loads `data/Metro_Interstate_Traffic_Volume.csv`. If the file is missing, it attempts a UCI download via `ucimlrepo` or the archive URL.

---

## Requirements

- **Python** 3.10+  
- **Packages:** `pandas`, `numpy`, `scikit-learn`, `matplotlib`, `seaborn` (optional: `ucimlrepo` for auto-download only)

```bash
pip install pandas numpy scikit-learn matplotlib seaborn ucimlrepo jupyter
```

---

## How to run

1. Clone this repository.
2. Open the project folder in Jupyter or VS Code.
3. Open `Cw1_W2052093_KahatuduwageDisanduAnukPerera.ipynb`.
4. **Kernel → Restart & Run All** (expect **~10–15 minutes** on CPU due to MLP tuning and ablation).

Outputs are pre-executed in the committed notebook; a full re-run refreshes plots and metrics.

---

## Method (short)

- **Pre-processing:** dedupe timestamps, clean bad temps/rain, holiday flags, cyclical time + one-hot hour/DOW/weather, **no lagged volume** in the main model.  
- **Split:** chronological train (≤2016), validation (2017), test (2018).  
- **Models:** naive slot means, tuned ridge, tuned MLP; ablation (calendar / weather / both); extras: walk-forward, seed stability, HistGradientBoosting, planning vs nowcasting.  
- **Parts A–E:** literature, technique comparison, implementation, evaluation, EDI & sustainability (see notebook).

---

## Before official submission

- Confirm **FYP** does not overlap this domain + technique.  
- Replace all **`[VERIFY]`** references with checked Harvard citations.  
- Edit **LLM disclosure** and written sections into your own voice.  
- Record the **5–8 minute demonstration video**.  
- Submit the **.ipynb** and video by **6 Jan 2027, 1:00pm** (module instructions).

---

## Disclaimer

This repository is for **academic coursework**. Code and text were developed with AI assistance (see notebook disclosure). The author is responsible for understanding, verifying, and demonstrating the work.