# Data Quality Report — Part 1
**Student:** Subodh Raut | **Snapshot:** 2025-09-30

## Dataset Overview
| Dataset | Rows | Cols |
|---------|------|------|
| customers.csv | 2,400 | 9 |
| orders.csv | 10,009 | 10 |
| support_tickets.csv | 1,921 | 8 |
| web_events_snapshot.csv | 2,400 | 9 |
| churn_labels.csv | 2,400 | 4 |
| intervention_history.csv | 2,400 | 5 |
| rfm_modeling_snapshot.csv | 2,400 | 29 |

## Missing Values
| Column | Missing | % | Treatment |
|--------|---------|---|-----------|
| customers.loyalty_tier | 1,386 | 57.8% | Fill with 'None' — meaningful category (not enrolled) |
| customers.skin_type | 401 | 16.7% | Fill with 'Unknown' or drop from features |
| orders.rating | ~80 | ~0.8% | Impute with median (3.0) before averaging |

## Duplicate-Like Records
12 order IDs end in `_DUP` — intentional duplicate simulation. **Action: remove before analysis.**

## Leakage Risk (Critical)
- Pre-snapshot orders (safe): 8,137
- Post-snapshot orders (LABEL WINDOW ONLY): 1,872
- **These 1,872 rows must NEVER be used as model features.**

## Outliers
orders.gross_amount range: ₹149 – ₹24,789. A small number of high-value orders (>₹10,000) are legitimate multi-category bulk orders. Recommend log-transform for monetary features.

## Foreign Key Integrity
All joins clean — 0 orphan rows across orders, tickets, web_events, labels, intervention vs customers.

## Class Balance
Churn rate: 47.0% (1,128 churned / 1,272 retained) — nearly balanced. Train/val/test splits maintain consistent ~47% rate.

## Treatment Summary
1. Remove `_DUP` orders (12 rows)
2. Exclude post-snapshot orders from features
3. Fill loyalty_tier nulls with 'None'
4. Fill skin_type nulls with 'Unknown'
5. Impute rating nulls with median
6. Log-transform monetary features
7. class_weight='balanced' as precaution despite near-balanced data
