# Dataset: Real or Fake Job Postings (EMSCAD) — Task B1

- **Source**: Kaggle (`shivamb/real-or-fake-fake-jobposting-prediction`)
- **URL**: https://www.kaggle.com/datasets/shivamb/real-or-fake-fake-jobposting-prediction
- **Original Study**: S. Vidros, C. Kolias, G. Kambourakis, and L. Akoglu (2017), Employment Scam Aegean Dataset (EMSCAD)
- **Size**: 17,880 job postings × 18 columns (866 fraudulent, ~4.84%)

## How to Download
Using `kagglehub`:
```python
import kagglehub
path = kagglehub.dataset_download("shivamb/real-or-fake-fake-jobposting-prediction")
```
Or using the Kaggle CLI:
```bash
kaggle datasets download -d shivamb/real-or-fake-fake-jobposting-prediction --unzip -p data/
```
