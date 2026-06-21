# Heart Disease Prediction

Simple notebook-based project that trains a classifier on a heart disease dataset and shows evaluation metrics and visualizations.

**Files**

**Requirements**

```bash
pip install pandas scikit-learn matplotlib numpy
```

**Usage**

```bash
# from project root
jupyter nbconvert --to notebook --execute "heart_disease_prediction.ipynb" --inplace
```

**Notes**

If you want, I can insert a short cell that prints the package versions used.

**Dataset & Project details**
- Target: `target` (binary: `1` indicates heart disease, `0` indicates healthy).
- Typical features: age, sex, chest pain type, resting blood pressure, cholesterol, fasting blood sugar, rest ECG, max heart rate, exercise-induced angina, ST depression, slope, major vessels, thal (column names may vary depending on dataset source).
- Preprocessing in the notebook: basic inspection, missing-value checks, feature/target split, train/test split (stratified), and optional scaling or encoding where needed.

**Models included**
- Logistic Regression (baseline)
- Support Vector Machine (SVM) — used for the PCA 2D visualization

**Evaluation & Visuals**
- Metrics: accuracy, precision, recall, F1-score (classification report).
- Visuals: confusion matrix, ROC/Precision-Recall curves (if probability estimates available), and PCA-based SVM decision-boundary plot.

**Reproducibility tips**
- Use the provided random seeds in the notebook (for `train_test_split` and model `random_state`) to reproduce results.
- If you change the dataset or feature ordering, update the feature preparation cell accordingly.

If you want, I can add a small cell at the top of the notebook that prints package versions and the dataset shape for easier debugging.