# Exercise 1 — Hypothesis Testing & Estimation

**Course:** Biostatistics 2024–25, NKUA DSIT MSc  
**Author:** Vasileios-Klearchos Chatzitolios

## Overview

Five standalone problems covering parametric estimation, parametric hypothesis tests, and a non-parametric test.
All data are embedded inline in the notebook — no external files required.

## Problems & methods

| # | Problem | Statistical method |
|---|---------|-------------------|
| 1 | Estimate mean blood pressure from a sample of 14 students (normal distribution, unknown variance) | Point estimate (sample mean) + t-distribution confidence interval (α = 1%) |
| 2 | Compare fever reduction of Aspirin, Acetaminophen, and their combination across 24 patients | Bartlett's test for equal variances → one-way ANOVA → Tukey's HSD post-hoc |
| 3 | Test whether a new EEG-specialist trainer produces different trainee scores (non-normal symmetric distribution, historical median = 6) | Wilcoxon signed-rank test (α = 10%) |
| 4 | Compare the blood-type distribution of Athens blood donors to national Greek frequencies (8 categories) | Chi-square goodness-of-fit test |
| 5 | Test whether Bacterium A creates more biomass than Bacterium B on glucose (n = 12 each, normal distribution) | F-test for equality of variances → one-sided two-sample t-test (α = 10%) |

## How to run

```bash
jupyter notebook Exercise_Biostatics.ipynb
```

## Key results

1. Mean blood pressure: **13.93**; 99% CI: **(12.47, 15.39)**
2. ANOVA rejects equal group means (F = 3.70, p = 0.042); Tukey HSD identifies Aspirin vs. Aspirin+Acetaminophen as the only differing pair (p = 0.034); **Aspirin is recommended**
3. Wilcoxon W = 57.5, p = 0.89 → no evidence the new trainer's median differs from 6
4. χ² = 14.16, p = 0.048 → Athens donor distribution **differs significantly** from the national distribution
5. F = 0.996, p = 0.497 (equal variances); one-sided t = 6.35, p ≈ 0.000 → **Bacterium A produces significantly more biomass** at the 10% significance level
