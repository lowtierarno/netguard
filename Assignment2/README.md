# Assignment 2 — Phishing URL Detection

## Task 1: URL Baseline

In this task, we developed a phishing URL detection baseline using the PhiUSIIL dataset.

### Implemented steps
- Dataset loading and preprocessing.
- Exploratory Data Analysis.
- Domain-based train, validation and test splitting.
- Domain leakage checking.
- Character-level TF-IDF feature extraction.
- Logistic Regression training.
- Threshold selection using Validation F1.
- Model evaluation using AP, Precision, Recall, F1 and FPR.
- URL normalization comparison.

### Technologies
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Joblib

### Project files
- `notebooks/` — Task 1 notebook.
- `models/` — trained model, TF-IDF vectorizer and threshold.
- `requirements.txt` — required Python libraries.
