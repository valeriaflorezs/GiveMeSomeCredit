# Give Me Some Credit: Credit Risk EDA and Classification

**English** · [Español](README.es.md)

First phase of a credit-risk classification project on the public [Give Me Some Credit](https://www.kaggle.com/c/GiveMeSomeCredit) dataset (Kaggle; 150,000 clients, 11 financial and behavioral variables): ETL, an in-depth exploratory data analysis, a first logistic regression model and a written report in scientific-article format. Universidad del Norte (Barranquilla, Colombia).

## Results

- **Cleaning:** median imputation of two variables with missing values and removal of one record with an invalid age, leaving 149,999 rows with no nulls.
- **EDA findings:** strong class imbalance (93.32 % no serious delinquency vs. 6.68 %), marked positive skew in most numeric variables, a special code (96/98) in the three past-due count variables that is not a real count, and a `DebtRatio` anomaly explained by records with unreported income.
- **Statistical approach:** with N ≈ 150,000, formal normality tests were avoided (excess power); instead, shape diagnostics plus the Mann–Whitney U test with a tie-corrected effect size (Rosenthal's r) and univariate AUC for eight numeric variables.
- **First model:** logistic regression, with the train/test split made before imputing and scaling to avoid leakage. Accuracy ≈ 93.6 % and ROC-AUC ≈ 0.821, but only 16 % recall on clients with serious delinquency: the default threshold does not use the model's ranking ability on such imbalanced data.

**Next steps:** close the recall gap (class weights, resampling or threshold tuning) and rescale `RevolvingUtilizationOfUnsecuredLines` as was done for `DebtRatio`.

## Contents

| Path | Content |
|---|---|
| `docs/intro.md` | Book landing page and summary |
| `docs/analisis_exploratorio.ipynb` | Full EDA and logistic regression, step by step |
| `docs/paper.md`, `docs/paper.pdf` | Progress report (Springer Nature template) |
| `docs/Tarea1.ipynb` | Course exercise on Lending Club data: EDA, preprocessing and models in scikit-learn and PySpark, including a real data-leakage case (`loan_status` among the predictors) |
| `paper/` | LaTeX source and figures |

## Tech stack

Python · pandas · NumPy · SciPy · statsmodels · scikit-learn · SHAP · PySpark · Matplotlib · Seaborn · Plotly · Jupyter Book · LaTeX

## Getting started

```bash
pip install -r docs/requirements.txt
jupyter-book build docs/
```

Or open `docs/analisis_exploratorio.ipynb` in Jupyter.

## Related project

[GiveMeSomeCredit_R](https://github.com/valeriaflorezs/GiveMeSomeCredit_R): the same EDA in R as a Bookdown book, with a Random Forest explained with SHAP.

## Authors

- **Valeria Florez Sarmiento** · [GitHub](https://github.com/valeriaflorezs)
- Katherin Barrera López
