# Water Quality Prediction and Analysis

**Author:** Sujitha S – Sri Krishna College of Technology
**AICTE Student ID:** STU68692708a0e511751721736
**Program:** VOIS for Tech x AICTE – AI/ML Internship (Batch 2, 2026–2027)

## Overview
Machine-learning workflow that predicts water potability (0 = non-potable, 1 = potable) from nine water-quality measurements: pH, Hardness, Solids, Chloramines, Sulfate, Conductivity, Organic_carbon, Trihalomethanes and Turbidity.

## Project structure
```
Water_Quality_Prediction.ipynb   # full documented analysis (outputs included)
data/water_potability.xlsx       # provided dataset (3,276 rows x 10 columns)
models/                          # saved pipelines (.joblib) + model_info.json
images/                          # charts used in the notebook and presentation
requirements.txt
```

## Workflow
1. Inspect data: shape, missing values (pH 491, Sulfate 781, Trihalomethanes 162), duplicates (0), class counts (1,998 non-potable / 1,278 potable).
2. Visualize: class balance, missing values, distributions, correlation heatmap, box plots.
3. Prepare: stratified 80/20 split; pipelines with median imputation (fitted on training data only) and scaling for Logistic Regression.
4. Train: Logistic Regression, Decision Tree, Random Forest (class-weighted).
5. Evaluate: accuracy, precision, recall, F1, confusion matrices, 5-fold CV, feature importance.
6. Sample prediction and saved models.

## Results (test set, 656 samples)
| Model | Accuracy | Precision | Recall | F1 |
|---|---|---|---|---|
| Logistic Regression | 0.524 | 0.415 | 0.531 | 0.466 |
| Decision Tree | 0.627 | 0.552 | 0.227 | 0.321 |
| **Random Forest** | **0.652** | **0.567** | **0.461** | **0.509** |

The majority-class baseline accuracy is 0.61. Random Forest is the best model by F1. Top features: pH, Sulfate, Hardness.

## Limitations
- Classes overlap heavily and no feature correlates strongly with potability (|r| < 0.05), so performance is modest.
- Many missing values were imputed; the dataset lacks source, time, location and lab-method details, and lacks bacterial and heavy-metal measurements.
- **Predictions are not laboratory safety proof.** Drinking water must be certified by official testing.

## How to run
```bash
pip install -r requirements.txt
jupyter notebook Water_Quality_Prediction.ipynb
```
Load a saved model:
```python
import joblib, pandas as pd
model = joblib.load("models/best_model.joblib")
model.predict(pd.DataFrame([{"ph": 7.2, "Hardness": 190, "Solids": 18000, "Chloramines": 7,
  "Sulfate": 330, "Conductivity": 420, "Organic_carbon": 14, "Trihalomethanes": 66, "Turbidity": 3.9}]))
```
