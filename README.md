# DIABETES DATA ANALYSIS USING MACHINE LEARNING

## 1. Background

Diabetes is a health condition associated with problems in controlling blood glucose levels. Machine learning can help analyze health-related data, identify patterns, and predict important measurements.

This research uses machine-learning algorithms to analyze a diabetes dataset. It focuses on predicting Glycosylated Hemoglobin (GlyHb), comparing classification models, and identifying important variables.

## 2. Objectives

The main objectives of this research are:

- To predict GlyHb concentration using machine-learning models.
- To identify the most important factors associated with GlyHb.
- To compare different classification algorithms.
- To identify important factors for diabetes-group classification.

### Research Questions

1. Which machine-learning model best predicts GlyHb concentration?
2. Which factors are most important for predicting GlyHb?
3. Which classification model performs best in distinguishing the two GlyHb-based groups?
4. Which factors are most important for classification?

### Dataset Description

The dataset contains **403 observations and 19 columns**. It includes variables such as:

- Age
- Gender
- Cholesterol
- Stabilized glucose
- HDL cholesterol
- Weight
- Height
- Waist circumference
- Blood pressure
- Glycosylated Hemoglobin (GlyHb)

The target variable for regression is `glyhb`.

## 3. Data Preprocessing

The following preprocessing activities were performed:

1. Loaded and inspected the dataset.
2. Checked missing values and data types.
3. Removed the `id` column because it is only an identifier.
4. Removed `bp.2s` and `bp.2d` because they contained a large number of missing values.
5. Removed records with missing GlyHb values, leaving 390 records.
6. Replaced missing numerical values using the median.
7. Replaced missing categorical values using the most frequent category.
8. Converted categorical variables into numerical format.
9. Standardized numerical variables where required.

## 4. Model Training and Evaluation

The dataset was divided into:

- **80% Training Data**
- **20% Testing Data**

### Regression Evaluation Metrics

The following metrics were used:

- **MAE (Mean Absolute Error):** Measures the average absolute prediction error.
- **RMSE (Root Mean Squared Error):** Measures prediction error while giving greater weight to large errors.
- **R² (Coefficient of Determination):** Measures how much variation in the target is explained by the model.

### Classification Evaluation Metrics

The following metrics were used:

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC

## 5. Research Questions and Results

### RQ1: Which machine-learning model best predicts GlyHb concentration?

Twelve regression algorithms were trained and compared.

Based on the experimental results, **Gradient Boosting** was selected as the best regression model because it achieved:

- RMSE: Approximately 1.752
- R²: 0.539

Random Forest performed almost equally well, with a slightly lower MAE. However, Gradient Boosting was selected using RMSE as the main evaluation criterion.

The R² value of 0.539 indicates that the selected model explains approximately 53.9% of the variation in GlyHb values in the test dataset.

Therefore, Gradient Boosting is the best-performing model under the selected evaluation criterion.

### RQ2: What are the key factors associated with GlyHb concentration?

Permutation feature importance was used to identify the variables that contribute most to the selected Gradient Boosting model.

The analysis identified the following important factors:

| Factor | Importance |
|---|---:|
| Stabilized glucose (`stab.glu`) | 1.2467 |
| Age | Other contributing factor |
| Cholesterol | Other contributing factor |
| Weight | Other contributing factor |
| Time after the last meal | Other contributing factor |

Stabilized glucose was the most important factor associated with GlyHb concentration and was considerably more important than the other variables.

### RQ3: Which classification model provides the best performance for predicting diabetes groups?

CatBoost and Random Forest provided the best classification performance, achieving the same results:

| Evaluation Metric | CatBoost | Random Forest |
|---|---:|---:|
| Accuracy | 88.5% | 88.5% |
| Precision | 0.667 | 0.667 |
| Recall | 0.500 | 0.500 |
| F1-score | 0.571 | 0.571 |

Therefore, CatBoost and Random Forest are jointly selected as the best classification models based on their balance between precision and recall.

### RQ4: What are the factors associated with diabetes-group classification?

The classification analysis identified the following important predictive factors:

| Factor | Importance Score |
|---|---:|
| Stabilized glucose (`stab.glu`) | 0.4574 |
| Age | 0.1101 |
| Weight | 0.0622 |
| Waist circumference | 0.0582 |

Stabilized glucose was the strongest predictive factor, followed by age, weight, and waist circumference.

These factors helped the model distinguish between the two GlyHb groups. However, they should not be interpreted as proven causes or independently confirmed clinical risk factors.

## 6. Conclusion

This study applied different machine-learning algorithms to analyze the diabetes dataset and predict Glycosylated Hemoglobin (GlyHb) concentration.

The results showed that Gradient Boosting was the best-performing regression model, achieving an RMSE of approximately 1.752 and an R² of 0.539. Random Forest also showed nearly equal performance.

The feature importance analysis identified stabilized glucose (`stab.glu`) as the most important factor associated with GlyHb concentration, followed by age, cholesterol, and weight.

For classification, CatBoost and Random Forest achieved the best overall balance between precision and recall, with an F1-score of 0.571 and an accuracy of 88.5%.

The classification analysis also identified stabilized glucose as the strongest predictive factor, followed by age, weight, and waist circumference.

In conclusion, machine learning can help identify patterns and predict GlyHb levels using health-related data.

## 7. References

1. HBiostat. (n.d.). [Diabetes Dataset](https://hbiostat.org/data/repo/diabetes.csv). Vanderbilt Department of Biostatistics.
2. CatBoost Developers. (n.d.). [CatBoost Documentation](https://catboost.ai/docs/).
