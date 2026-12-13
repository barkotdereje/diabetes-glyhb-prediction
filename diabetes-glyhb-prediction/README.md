# Diabetes Data: Glycosylated Hemoglobin Prediction

This project uses the diabetes dataset hosted by [hbiostat.org](https://hbiostat.org/data/repo/diabetes.csv) to investigate factors associated with glycosylated hemoglobin (`glyhb`) and compare regression models that predict it.

## Research questions

1. Which regression model best predicts `glyhb` percentages?
2. Which measured factors are most associated with predicted `glyhb`?
3. If a valid diabetes-status label is available, which classification model best predicts diabetes, and what factors are associated with that outcome?

## Dataset and important limitation

The CSV contains 19 columns, including `glyhb`, glucose (`stab.glu`), cholesterol, HDL, age, body measurements, blood pressure measurements, gender, and location. Some blood pressure readings are missing.

**The supplied CSV does not contain a diabetes-status/class label.** It supports the `glyhb` regression task, but cannot by itself answer the diabetes classification question. To perform classification, provide an independently observed diabetes-status label or define and justify a clinically appropriate proxy. If a proxy is derived from `glyhb`, do not include `glyhb` as an input feature; otherwise the classification target would leak directly into the predictors. Results using a proxy should be reported as proxy-label prediction, not as validated diagnosis prediction.

## Analysis workflow

The notebook is intended to:

1. Download the CSV and save a local copy.
2. Load and inspect the data, including column types, summary statistics, and missing values.
3. Separate predictors from the continuous `glyhb` target. Exclude identifiers such as `id`; document any other excluded columns.
4. Split data into training and test sets before fitting imputers, encoders, scalers, or feature-selection steps. Fit transformations on the training data only, preferably with scikit-learn pipelines.
5. Compare candidate regression models using the same split and preprocessing:
   - Linear Regression
   - Lasso, Ridge, and ElasticNet
   - K-Nearest Neighbors
   - Decision Tree and Random Forest
   - XGBoost, CatBoost, AdaBoost, and Gradient Boosting
   - Support Vector Regression (SVR)
6. Select the model using training-only cross-validation and evaluate it once on the held-out test set.
7. Interpret the selected model using suitable feature-importance or coefficient methods, noting that associations do not establish causation.

For regression, report at least **MAE**, **RMSE**, and **R²**. Lower MAE/RMSE and higher R² indicate better test-set performance. State the random seed, split proportion, preprocessing, and model-tuning method so results are reproducible.

If a suitable classification label is later supplied, use a separate classification pipeline and report metrics appropriate to the class balance (for example, ROC-AUC, precision, recall, F1, and a confusion matrix). Avoid using `glyhb` to predict a label that was defined from `glyhb`.

## Requirements and running

The attached notebook currently contains only an installation cell for XGBoost and CatBoost:

```python
!pip install -q xgboost catboost
```

The full analysis described above still needs to be implemented in notebook cells. In a notebook environment, install those optional model packages with the cell above. The analysis will also need commonly used packages such as pandas, NumPy, and scikit-learn; install any missing packages in the active notebook environment.

After adding the analysis cells, run the notebook from top to bottom. The data-download step should save `diabetes.csv` locally and subsequent steps should load that saved file, rather than relying on an unavailable local copy.

## Reporting results

Do not name a “best” model or claim specific risk factors until the notebook has been run and the held-out results are available. In the final report, include:

- The test-set metrics for every candidate model and the selection criterion.
- The selected model and its measured test performance.
- The most important predictors and how their effects were interpreted.
- Missing-data and feature-transformation choices.
- Any limitations, especially the absence of a diabetes-status label for classification.

## Data source

Hbiostat data repository: <https://hbiostat.org/data/repo/diabetes.csv>
