# Maritime Asset Valuation Model

A multiple linear regression model that estimates the fair market value of a cargo ship from its age, size, and prevailing charter rates — and turns that estimate into a concrete buy-side recommendation.

## Overview

This case study values a Capesize dry-bulk vessel (the *Bet Performer*) to decide what a buyer should offer for it. Using a multiple linear regression model, it quantifies how age, size, and market conditions drive ship prices, validates the model against standard statistical assumptions, and translates the result into a disciplined purchasing recommendation.

**Business question:** *What is the Bet Performer worth, and what offer should a buyer make?*

## Dataset

- Historical Capesize ship transactions with price, age, size (deadweight tons / DWT), and a market charter-rate index (Capesize / Baltic Dry Index)
- Market context: the 2007–2008 shipping boom, when charter rates reached historic highs

> **Note:** The dataset is provided through coursework and is not redistributed here.

## Approach

1. **Model** — fit a multiple linear regression (OLS) of ship price on age, size, and charter-rate index using `statsmodels`.
2. **Significance testing** — an overall **F-test** plus individual **t-tests** on each coefficient, evaluated against a 0.05 significance level.
3. **Assumption checks** — residual normality (histogram + Q-Q plot), a collinearity heatmap with variance-inflation factors, and a leverage-point analysis to flag unusually large or small vessels.
4. **Prediction & recommendation** — apply the model to the Bet Performer's characteristics and frame the output as an actionable bid with a margin of safety.

## Key Results

- The model explains roughly **92% of price variation** (adjusted R² ≈ 0.915) with a root-mean-squared error of about **$9.46M** against an average ship price near $73M.
- All three predictors — age, size, and charter rate — are statistically significant; age shows a strong negative relationship with price (older ships depreciate toward scrap value).
- Predicted fair value of the Bet Performer ≈ **$125.8M**.
- **Recommendation:** open with a disciplined **~$110M** bid, building in a margin of safety against the likely mean reversion of historically anomalous charter rates, and walk away rather than overpay.

## Tech Stack

Python · statsmodels · scipy · scikit-learn · pandas · NumPy · seaborn · matplotlib

## Repository Contents

- `Capstone_Case_Study_Statistics.ipynb` — full analysis: regression, hypothesis tests, diagnostics, prediction, and recommendation

## How to Run

```bash
pip install pandas numpy statsmodels scipy scikit-learn seaborn matplotlib
```

Open the notebook, supply the ship dataset, and run the cells in order.

## Course

**Statistics case study (M.S. in Data Science).** Demonstrates regression modeling, statistical inference, model diagnostics, and translating analysis into a business decision.
