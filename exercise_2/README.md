# Exercise 2 — Regression, Classification & ANOVA

**Course:** Biostatistics 2024–25, NKUA DSIT MSc  
**Author:** Vasileios-Klearchos Chatzitolios

## Overview

Five problems spanning regression analysis, two-way ANOVA, Linear Discriminant Analysis, variable selection, and observational study critique.

## Problems & methods

| # | Problem | Statistical method |
|---|---------|-------------------|
| 1 | Model surgical-glove production (pairs/day) as a function of factory temperature (n = 8) | OLS simple linear regression; assumption checks: Pearson correlation, Breusch-Pagan (homoscedasticity), Shapiro-Wilk (residual normality), Durbin-Watson (independence) |
| 2 | Analyse used-analyser prices by type (3 levels) and city (Athens, Patras) | Two-way ANOVA; assumption checks: Shapiro-Wilk per group, Levene's test for equal variances |
| 3 | Classify Egyptian skull measurements into 5 archaeological time periods | Linear Discriminant Analysis — 40% training / 60% classification split (scikit-learn) |
| 4 | Identify the best regression model for a biomedical outcome Y from predictors X1–X5 | (a) Forward stepwise selection (entry threshold α = 0.05); (b) full 5-predictor OLS; (c) overall F-test on the full model |
| 5 | Critique an observational study on internet use and mental health across 87,500 adults | Study-design analysis: hypotheses, data collected, likely statistical methods, and findings |

## Data files

| File | Description | Used in |
|------|-------------|---------|
| `biotable.csv` | 150 measurements of 4 skull features (Maximum Width, Parietal Height, Alveolar Length, Nasal Height) for Egyptian men from 5 time periods: 4000 BC, 3300 BC, 1850 BC, 200 BC, 150 AD (30 observations each) | Problem 3 |
| `biostat2.csv` | 38 observations of 5 biomedical predictors (X1–X5) and a continuous response Y | Problem 4 |

## How to run

```bash
jupyter notebook biostat2.ipynb
```

## Key results

1. Regression equation: **Y = 6012.19 − 104.25 · T**; R² = 0.893; all assumptions satisfied; slope p = 0.0004 — temperature has a statistically significant negative effect on productivity
2. Two-way ANOVA: analyzer **type** (p = 0.0065) and **location** (p = 0.0041) both significantly affect price; interaction not significant (p = 0.458)
3. LDA overall accuracy: **31.1%** (error rate 68.9%); best-classified period: 4000 BC (50% error); worst: 1850 BC (83.3% error); high misclassification reflects feature overlap across time periods
4. Stepwise selection retains **X4, X2, X3** (R² = 0.657, adj. R² = 0.627); full model R² = 0.719; overall F = 16.36, p = 5.18 × 10⁻⁸ — at least one predictor significantly explains Y
5. Study supports both hypotheses: internet users show lower depression, higher life satisfaction, and better self-reported health; social connectedness and self-reliance mediate the relationship
