# Part 1 — Data Audit, EDA \& Business Understanding

Subodh Raut

## How to Run

```bash
pip install -r requirements.txt
jupyter notebook eda\_audit.ipynb
```

Kernel → Restart \& Run All

## Outputs

* `eda\_audit.ipynb` — 7 charts, full audit + EDA
* `data\_quality\_report.md`
* `business\_memo.md`

## Key Findings

* 47% churn rate (balanced dataset)
* Recency >90d → 83% churn
* 12 `\_DUP` orders found
* 1,872 post-snapshot orders must NOT be used as features

