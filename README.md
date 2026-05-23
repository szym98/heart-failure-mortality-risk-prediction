# Heart Failure Mortality Risk Prediction

This project presents an end-to-end machine learning workflow for predicting mortality risk in patients with heart failure.

The goal was to compare several machine learning models, tune the decision threshold for high-risk patient detection, and interpret the model using SHAP.

> This project is educational and portfolio-oriented. It is not a clinically validated medical decision support system.

## Project objective

The target variable is `DEATH_EVENT`, where `1` means that the patient experienced a death event.

Because the project focuses on detecting high-risk patients, recall and F2-score were treated as especially important metrics. In this context, missing a high-risk patient is more serious than incorrectly flagging a lower-risk patient.

## Dataset

The dataset contains clinical features such as age, anaemia, diabetes, ejection fraction, serum creatinine, serum sodium, smoking status and follow-up time.

## Time feature and clinical interpretation

The dataset includes a `time` feature, which represents follow-up duration.

This feature is highly predictive, but it may indirectly encode outcome-related information. For this reason, the project compares two scenarios:

| Scenario | Description |
|---|---|
| `full_with_time` | Uses all available features, including `time` |
| `clinical_no_time` | Excludes `time` and is treated as the more conservative variant |

The `full_with_time` scenario shows the strongest predictive performance, while the `clinical_no_time` scenario is more realistic from a clinical modelling perspective.

## Models compared

The following models were compared:

- Dummy Classifier
- Logistic Regression
- Support Vector Machine
- Random Forest
- Extra Trees
- Gradient Boosting

The dummy classifier was used only as a baseline reference.

## Results

Final model comparison focused mainly on F2-score and recall, because the project prioritizes detection of high-risk patients and aims to reduce false negatives.

| Scenario | Best model | Threshold | Recall | Precision | F2-score | ROC-AUC | FN |
|---|---|---:|---:|---:|---:|---:|---:|
| `full_with_time` | Extra Trees | 0.236 | 0.895 | 0.654 | 0.833 | 0.882 | 2 |
| `clinical_no_time` | Gradient Boosting | 0.245 | 0.842 | 0.533 | 0.755 | 0.816 | 3 |

The best overall experimental model was **Extra Trees** in the `full_with_time` scenario.

The best conservative clinical model was **Gradient Boosting** in the `clinical_no_time` scenario. This model achieved high recall while avoiding reliance on the potentially problematic `time` variable.

## Model interpretation

The project includes model interpretation using permutation importance and SHAP.

SHAP analysis was performed for the conservative `clinical_no_time` model, because this scenario is more appropriate for clinical interpretation.

## Key takeaways

The strongest performance was achieved when the `time` feature was included.

However, the model without `time` is more conservative and easier to justify from a clinical perspective.

The project shows that model quality should not be judged only by the highest score. Feature meaning, possible leakage, threshold choice and interpretability are also important.

## Limitations

The dataset is small, so the results should be interpreted as exploratory.

For real clinical use, the model would require external validation, clinical review, calibration analysis and testing on a larger dataset.