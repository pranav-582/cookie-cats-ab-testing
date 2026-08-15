# Recommendation Memo
## Cookie Cats Mobile Game — Gate Placement A/B Test

**To:** Product Leadership  
**From:** Data & Experimentation Team  
**Date:** August 2026  
**Experiment:** Should we move the first level gate from level 30 to level 40?  
**Recommendation:** ❌ **Do not move the gate. Keep it at level 30.**

---

### What We Tested

Cookie Cats is a connect-three mobile puzzle game in which players periodically hit "gates" — forced stops that require either a wait or an in-app purchase to continue. The current gate sits at level 30.

We ran a randomised controlled experiment on **90,189 players**, split near-evenly:
- **Control group (gate_30):** 44,700 players (49.56%) — gate stays at level 30 (current product)
- **Treatment group (gate_40):** 45,489 players (50.44%) — gate moved to level 40

We measured two outcomes: whether a player returned to the game **1 day after install (Day-1)** and **7 days after install (Day-7)**.

---

### What We Found

| Metric | Control (gate_30) | Treatment (gate_40) | Difference | p-value | Result |
|---|---|---|---|---|---|
| **Day-1 Retention** | 44.82% | 44.23% | −0.59 pp (−1.32% relative) | 0.0744 | ❌ Not significant |
| **Day-7 Retention** | 19.02% | 18.20% | −0.82 pp (−4.31% relative) | **0.0016** | ✅ **Statistically significant** |

**The critical finding is Day-7 retention.** Moving the gate to level 40 causes a statistically significant drop in 7-day retention (z = 3.16, p = 0.0016). We are **95% confident** this drop is real and not due to chance — the result held up in both our primary z-test and an independent bootstrap resampling analysis (10,000 simulations), which produced a nearly identical empirical CI.

Day-1 retention shows a slight decline of 0.59 percentage points, but it did not reach statistical significance (p = 0.074) — we cannot confidently attribute it to the gate change.

#### In plain terms
Think of Day-7 retention as a proxy for habit formation — a player who comes back after a week is far more likely to become a long-term, monetizable user. The gate at level 30 appears to create a natural friction point that, counterintuitively, *encourages* players to build a return habit (e.g., "I'll come back tomorrow when my lives refill"). Moving the gate further away removes this early engagement anchor.

---

### Segmentation: Who Is Most Affected?

We split players into three engagement tertiles by game rounds played in the first 14 days and re-ran the Day-7 retention test in each segment:

| Segment | Control D7 | Treatment D7 | Diff | p-value | Significant? |
|---|---|---|---|---|---|
| Low engagement | 1.54% | 1.64% | +0.09 pp | 0.497 | ❌ No |
| Medium engagement | 8.68% | 7.97% | −0.71 pp | 0.031 | ✅ Yes |
| High engagement | 47.66% | 46.38% | −1.28 pp | 0.028 | ✅ Yes |

The Day-7 retention drop is **absent in low-engagement players** (who largely churn before reaching either gate) and **significant in both medium and high engagement players**. This rules out the effect being a statistical artefact concentrated in one unusual sub-group — it holds across the two most engaged, highest-value cohorts.

---

### Confidence Level

> **We are 95% confident that moving the gate to level 40 causes a real reduction in Day-7 player retention.**

The 95% confidence interval for the Day-7 difference is **[−1.33 pp, −0.31 pp]** (analytical) and **[−1.34 pp, −0.32 pp]** (bootstrap) — both intervals sit entirely below zero. Even the most optimistic estimate shows the treatment performing worse than control.

---

### Recommendation

**Keep the gate at level 30.**

The treatment does not improve any metric we care about. Day-1 retention is essentially flat, and Day-7 retention — the more important long-term engagement signal — declines meaningfully. There is no upside to the change, and a measurable downside.

If the team's goal is to reduce friction before the gate (allowing more players to "get hooked" before being stopped), we suggest exploring:
- Adjusting the gate mechanic itself (e.g., different wait times, better UX)
- Testing a gate at an intermediate level (e.g., level 35)
- Running a follow-up study on monetisation impact at the gate, since this experiment did not capture purchase events

---

### Caveats

1. **Generalisability:** These results are specific to Cookie Cats' player base and game loop. The finding that earlier gates improve long-term retention may not transfer directly to other game genres.
2. **Observation window:** We measured 7-day retention. Longer-horizon effects (30-day, 90-day) were not captured and could differ.
3. **Monetisation not measured:** This experiment focused on retention only. A gate at a later level may affect in-app purchase timing and revenue in ways this data cannot address.

---

*Analysis performed using a two-proportion z-test (α = 0.05, two-tailed) confirmed via 10,000-iteration bootstrap resampling. Full methodology available in `notebook/ab_test_analysis.ipynb`.*
