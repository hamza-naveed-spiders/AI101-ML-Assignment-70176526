# Dataset: Breast Cancer Wisconsin (Diagnostic) — Task A1

- **Source**: UCI Machine Learning Repository (ID 17) / `sklearn.datasets.load_breast_cancer()`
- **URL**: https://archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic
- **Authors**: William H. Wolberg, W. Nick Street, Olvi L. Mangasarian (1995)
- **Licence**: CC BY 4.0
- **Size**: 569 samples, 30 real-valued numeric features, binary target (212 malignant, 357 benign)

## How to Load
No manual download is required when using `scikit-learn`:
```python
from sklearn.datasets import load_breast_cancer
data = load_breast_cancer(as_frame=True)
```
Alternatively, via `ucimlrepo`:
```python
from ucimlrepo import fetch_ucirepo
dataset = fetch_ucirepo(id=17)
```

## Reproducibility Notes
- Random seed: `42` (`RANDOM_STATE = 42`).
- Label convention: re-encoded so `1 = malignant`, `0 = benign`.

