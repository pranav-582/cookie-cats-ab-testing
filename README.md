# 🎮 Cookie Cats — A/B Testing & Experimentation Analysis

> **Headline finding:** Moving the first gate from level 30 to level 40 causes a statistically significant drop in Day-7 player retention (p < 0.01). Day-1 retention is flat. The experiment provides strong evidence to **keep the gate at level 30**.

---

## Problem Statement

Cookie Cats is a connect-three mobile puzzle game that periodically places "gates" — forced stops requiring a wait or in-app purchase to continue. The product team hypothesised that moving the first gate from level 30 to level 40 would improve early-game engagement by letting players progress further before hitting a paywall.

We tested this hypothesis on ~90,500 players in a randomised controlled experiment, measuring **1-day** and **7-day** retention as primary outcomes.

---

## Dataset

| Column | Description |
|---|---|
| `userid` | Unique player ID |
| `version` | `gate_30` (control) or `gate_40` (treatment) |
| `sum_gamerounds` | Total game rounds played in first 14 days |
| `retention_1` | Did player return 1 day after install? |
| `retention_7` | Did player return 7 days after install? |

**Source:** [Cookie Cats A/B Test — Kaggle](https://www.kaggle.com/datasets/mursideyarkin/mobile-games-ab-testing-cookie-cats)  
~90,500 rows · No missing values

---

## Method Summary

1. **Sanity checks** — null audit, duplicate check, Sample Ratio Mismatch (SRM) test via chi-square goodness-of-fit
2. **EDA** — retention rates per group, game-rounds distribution (log-scale histogram), outlier analysis
3. **Hypothesis testing** — two-proportion z-test for both `retention_1` and `retention_7` (α = 0.05, two-tailed)
4. **Bootstrap confirmation** — 10,000-iteration resampling to compute empirical 95% CIs, compared to analytical CIs
5. **Effect size & practical significance** — absolute difference (pp), relative lift (%), and explicit commentary on whether the magnitude justifies a product decision
6. **Segmentation** — re-ran Day-7 test within low/medium/high engagement tertiles to identify where the effect is concentrated

---

## Key Results

| Metric | Control (gate_30) | Treatment (gate_40) | Diff | p-value | Significant? |
|---|---|---|---|---|---|
| Day-1 Retention | 44.82% | 44.23% | −0.59 pp | 0.0744 | ❌ No |
| Day-7 Retention | 19.02% | 18.20% | −0.82 pp | **0.0016** | ✅ Yes |

- The 95% CI for Day-7 sits **entirely below zero**: [−1.33 pp, −0.31 pp] analytical, [−1.34 pp, −0.32 pp] bootstrap
- Day-7 relative lift: **−4.31%** — a meaningful regression at mobile-game scale
- Segmentation: effect is **absent in low-engagement players**, and **significant in both medium (p=0.031) and high (p=0.028) engagement segments**
- Bootstrap CIs closely match analytical CIs, confirming robustness

---

## Visualisations

| Chart | Description |
|---|---|
| ![Retention Bar](viz/retention_bar.png) | Day-1 and Day-7 retention rates by group |
| ![Game Rounds Histogram](viz/gamerounds_hist.png) | Distribution of rounds played (log x-scale) |
| ![Bootstrap CI](viz/bootstrap_ci.png) | Bootstrap empirical distribution of the retention difference |
| ![Segmentation](viz/segmentation_d7.png) | Day-7 retention by engagement segment |

---

## Recommendation

**Keep the gate at level 30.** See [`report/recommendation_memo.md`](report/recommendation_memo.md) for the full one-page stakeholder memo.

---

## Repo Structure

```
project_x/
├── dataset/
│   └── cookie_cats.csv
├── notebook/
│   └── ab_test_analysis.ipynb   ← full analysis
├── report/
│   └── recommendation_memo.md   ← one-page stakeholder memo
├── viz/
│   ├── retention_bar.png
│   ├── gamerounds_hist.png
│   ├── bootstrap_ci.png
│   └── segmentation_d7.png
├── requirements.txt
└── README.md
```

---

## Setup

```bash
python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS/Linux
source .venv/bin/activate

pip install -r requirements.txt
jupyter notebook notebook/ab_test_analysis.ipynb
```

---

## Resume Claim

> *"Ran two-proportion z-test (p=0.0016) and 10,000-iteration bootstrap analysis on a 90K-user mobile A/B experiment; identified a statistically significant Day-7 retention regression (−0.82 pp, −4.31% relative lift) masked by a non-significant Day-1 result; segmented the effect by engagement tier confirming impact on medium and high engagement cohorts; authored a stakeholder memo recommending against the gate change."*
