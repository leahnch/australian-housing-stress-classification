# Australian Housing Stress Classification

Predicting household housing stress from socioeconomic and housing-condition survey data, using the 2022 Australian Housing Conditions Dataset (AHCD).

**Live report:** https://leahnch.github.io/australian-housing-stress-classification/

## Problem

Australia has some of the least affordable housing among advanced economies. The standard measure of housing affordability — the 30%-of-income threshold ("housing stress") — depends on income and rent data that is sensitive and often incomplete.

This project asks: **can households be reliably classified as experiencing housing stress using socioeconomic characteristics and housing conditions alone, without relying on income-cost ratios?** A reliable proxy model would let government services target housing and mental-health support faster than income-based measures allow, using data that's already collected through routine housing surveys.

## Data

AHCD 2022 surveyed 22,550 Australian households (private renters, social renters, and mortgage holders) between August and October 2022, covering 158 variables on housing profile, conditions, affordability, health, and demographics.

The dataset is confidential and distributed under a restricted-use agreement by the Australian Data Archive — it is **not included in this repository**. See [`data/README.md`](data/README.md) for how to request access.

## Method

- **Feature engineering & cleaning:** derived the binary target (`housing_stress`, 30%-of-income convention), removed leakage columns, handled 158→reduced feature space, zero-variance screening.
- **Missingness analysis:** MCAR/MAR testing to characterize why data was missing (survey branching logic vs. non-response) before choosing an imputation strategy.
- **Dimensionality reduction:** correspondence analysis / t-SNE to explore structure in a high-dimensional, mostly categorical feature space.
- **Classification models**, each tuned with 5×5 nested cross-validation to get an unbiased performance estimate:
  - Logistic regression (LASSO-regularized)
  - Random forest
  - XGBoost
  - AdaBoost
  - **Support vector machine** (linear kernel, class-weighted, with decision-boundary visualization on the top CA dimensions)
- **Evaluation:** primary metrics (balanced accuracy, sensitivity/specificity given class imbalance) plus ROC/AUC per fold.

## Repo structure

```
├── analysis.Rmd          # full source: EDA, cleaning, all 5 models
├── docs/index.html        # knitted report, served via GitHub Pages
├── figures/                # SVM ROC curve, feature importance, decision boundary
├── results/                # top-20 feature importance (decoded + report)
├── data/README.md          # data access instructions (data itself excluded)
├── styles.css, apa.csl, references.bib   # knit dependencies
```

## Authorship

Group project for STAT5003 (University of Sydney). I (Leah) authored the problem framing, data description, data cleaning, EDA, dimensionality reduction, the SVM model, and evaluation/write-up. Logistic regression, random forest, XGBoost, and AdaBoost were contributed by teammates as part of the group submission.

## Reproducing

Requires R with `tidyr`, `dplyr`, `ggplot2`, `caret`, `mice`, `kernlab`, `e1071`, `FactoMineR`, `xgboost`, and related packages (see the top of `analysis.Rmd`). Place the AHCD restricted CSV in `data/` (see above), then knit `analysis.Rmd`.

## Limitations

- Findings are specific to the AHCD 2022 sample and the 30%-of-income housing stress definition; they may not generalize to other affordability thresholds or survey years.
- High dimensionality and missingness required imputation and feature reduction choices that could not be fully validated against income-verified ground truth.
