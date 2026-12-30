# Predicting Small-Business Financial Health

Which small businesses are in good financial health, and can survey answers alone tell us? This project cleans survey data from four Southern African countries, tests which factors are linked to financial health, and compares seven classifiers that predict whether a business is in the **low**, **medium** or **high** group.

This is a self-directed portfolio project using data from the [data.org Financial Health Prediction Challenge](https://zindi.africa/competitions/dataorg-financial-health-prediction-challenge) on Zindi.

**Best accuracy: 86% (XGBoost).** Always guessing "low" would score 62%. All seven models struggle with the small "high" group, which is the main thing left to fix.

## Results

Scores on a held-out test set of 1,249 businesses:

| Model | Accuracy | Macro F1 | Recall: low | Recall: medium | Recall: high |
|---|---|---|---|---|---|
| **XGBoost** | **0.86** | 0.69 | 0.98 | **0.73** | 0.24 |
| Decision tree | 0.85 | **0.71** | 0.99 | 0.67 | **0.38** |
| Logistic regression | 0.85 | 0.69 | 0.99 | 0.70 | 0.28 |
| Gradient boosting | 0.85 | 0.69 | 0.97 | 0.71 | 0.28 |
| SVM (RBF) | 0.81 | 0.63 | 0.99 | 0.58 | 0.21 |
| Random forest | 0.81 | 0.58 | **1.00** | 0.56 | 0.11 |
| KNN (Manhattan, k=7) | 0.78 | 0.61 | 0.97 | 0.52 | 0.22 |

- **XGBoost has the best accuracy**, but the decision tree has a better macro F1 because it finds more of the "high" group.
- **The "high" group is hard to find.** Only 72 of the 1,249 test businesses belong to it, and the best model catches 38% of them.
- **Logistic regression comes within a point of XGBoost**, so the extra complexity buys little here.

## What the statistics showed

- All 31 categorical features tested were associated with financial health (chi-square, p < 0.01).
- Owner age, business age, personal income and turnover all differed across the three groups (Kruskal-Wallis, p < 0.05).
- Personal income and business turnover move together (Spearman r = 0.79).
- Multicollinearity among the numerical features was low, with every VIF below 1.3.

These are associations. They don't show that any one factor causes better financial health.

## Data

`financial_health.csv` has 9,618 survey responses and 39 columns, covering demographics, income, turnover, insurance, banking, credit, record keeping and attitudes.

| Country | Responses |
|---|---|
| Eswatini | 2,674 |
| Zimbabwe | 2,612 |
| Malawi | 2,388 |
| Lesotho | 1,944 |

The `Target` labels come from the challenge's Financial Health Index, which groups businesses by savings, debt, resilience to shocks and access to credit. The models predict that index and don't define what financial health means.

**Source and licence:** labelled data from the [data.org Financial Health Prediction Challenge](https://zindi.africa/competitions/dataorg-financial-health-prediction-challenge), hosted by Zindi and shared under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). The copy here is named `financial_health.csv`, and the notebook makes all the cleaning changes described below.

## Approach

1. **Clean:** standardise inconsistent survey answers. Columns with more than 35% missing values get an "unknown" category, and the rest are filled with the most common answer.
2. **Convert:** turn local currencies into USD using fixed rates.
3. **Filter:** keep only rows where turnover is higher than personal income, which leaves 6,242 businesses.
4. **Explore and test:** distributions, Spearman correlation, chi-square, Kruskal-Wallis and VIF.
5. **Model:** 80/20 split, one-hot encoding, robust scaling, then seven classifiers.

## Limitations

- **The filter removes about a third of the data.** That includes 258 rows with missing income or turnover, so results may not hold for the businesses left out.
- **The classes are imbalanced**, and no class weighting or resampling was used.
- **Results come from a single split.** There was no cross-validation or systematic tuning, so gaps of a point or two between models may not mean much.
- **Missing values were filled before the split**, so a little information from the test set reaches training.
- **Exchange rates are fixed**, so USD amounts are approximate.

## Next steps

- Use class weights or resampling to improve recall on the "high" group.
- Switch to stratified cross-validation, with imputation inside the pipeline.
- Add feature importance to show what drives the predictions.

## Run it

Needs Python 3.12.

```bash
git clone https://github.com/JulesInData/financial_health_ML_project.git
cd financial_health_ML_project
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook financial_wellbeing.ipynb
```

## Tools

Python, pandas, NumPy, SciPy, statsmodels, scikit-learn, XGBoost, Matplotlib, Seaborn
