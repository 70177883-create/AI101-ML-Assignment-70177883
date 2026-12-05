# Dataset — Task A1: Breast Cancer Diagnosis (Wisconsin Diagnostic)

The raw dataset file is not committed to this repository because it is loaded directly via `scikit-learn`.

## Source

- **Dataset:** Breast Cancer Wisconsin (Diagnostic) Dataset (UCI ID: 17)
- **UCI Link:** https://archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic
- **Scikit-Learn Function:** `sklearn.datasets.load_breast_cancer(as_frame=True)`

## How to Load / Download

1. Load directly in Python using `scikit-learn` (used in the notebook):
   ```python
   from sklearn.datasets import load_breast_cancer
   data = load_breast_cancer(as_frame=True)
