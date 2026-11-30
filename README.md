# AI101-ML-Assignment-70176526

**Introduction to Artificial Intelligence (AI-101) — Fall 2026**  
**Department of Intelligent Systems, The University of Lahore**

| Field | Details |
| :--- | :--- |
| **Student Name** | Hamza Naveed |
| **Roll No. / SAP ID** | 70176526 |
| **Section** | A |
| **Instructor** | Dr. Muhammad Awais, AI Architect |
| **Repository** | https://github.com/hamza-naveed-spiders/AI101-ML-Assignment-70176526 |
| **Graded Tasks (1 per pool)** | **A2** (Pool A), **B1** (Pool B), **C3** (Pool C) |
| **Bonus Tasks (All 9 Attempted)** | **A1**, **A3**, **B2**, **B3**, **C1**, **C2** |

---

## Summary of All Nine Completed Tasks

### Graded Tasks (30 Marks)

| Pool | Task ID | Title & Dataset | Best Model & Headline Test Metric | Notebook | Report PDF |
| :---: | :---: | :--- | :--- | :--- | :--- |
| **A** | **A2** | Concrete Compressive Strength (UCI 165) | Gradient Boosting (10 eng. feat.): **RMSE 4.191 MPa**, MAE 2.515, **$R^2$ 0.941** | [A2_notebook.ipynb](A2_Concrete_Strength/A2_notebook.ipynb) | [70176526_A2_Report.pdf](A2_Concrete_Strength/report/70176526_A2_Report.pdf) |
| **B** | **B1** | Fraudulent Job Postings (EMSCAD) | LogReg (Oversampled): **F1 0.8583**, ROC-AUC 0.9942; LinearSVC **PR-AUC 0.9271** | [B1_notebook.ipynb](B1_Fake_Job_Postings/B1_notebook.ipynb) | [70176526_B1_Report.pdf](B1_Fake_Job_Postings/report/70176526_B1_Report.pdf) |
| **C** | **C3** | Image Captioning (Flickr8k) | Spatial Attention LSTM (Beam $k=3$): **BLEU-1 62.41**, **BLEU-4 19.80** | [C3_notebook.ipynb](C3_Image_Captioning/C3_notebook.ipynb) | [70176526_C3_Report.pdf](C3_Image_Captioning/report/70176526_C3_Report.pdf) |

### Bonus Tasks (+5 Bonus Marks)

| Pool | Task ID | Title & Dataset | Best Model & Headline Test Metric | Notebook | Report PDF |
| :---: | :---: | :--- | :--- | :--- | :--- |
| **A** | **A1** | Breast Cancer Diagnosis (UCI 17) | Random Forest / SVM-RBF: **Acc 97.37%**, **F1 0.9630**, AUC 0.9950 (Recall 0.9524 @ $t=0.26$) | [A1_notebook.ipynb](A1_Breast_Cancer/A1_notebook.ipynb) | [70176526_A1_Report.pdf](A1_Breast_Cancer/report/70176526_A1_Report.pdf) |
| **A** | **A3** | Dry Bean Varieties (UCI 602) | MLPClassifier: **Acc 92.37%**, **Macro-F1 0.9363**; PCA $k=8$ retains 99.98% | [A3_notebook.ipynb](A3_Dry_Bean/A3_notebook.ipynb) | [70176526_A3_Report.pdf](A3_Dry_Bean/report/70176526_A3_Report.pdf) |
| **B** | **B2** | Wine Critic Scores (WineEnthusiast) | Ridge ($\alpha=3.0$): **MAE 1.1535**, **RMSE 1.4715**, **$R^2$ 0.7741** (deduped) | [B2_notebook.ipynb](B2_Wine_Reviews/B2_notebook.ipynb) | [70176526_B2_Report.pdf](B2_Wine_Reviews/report/70176526_B2_Report.pdf) |
| **B** | **B3** | Clothing Review Ratings (Kaggle) | LogReg (Balanced, $C=2.0$): **5-Class Macro-F1 0.4923**, MAE 0.4413; **3-Class Acc 82.07%** | [B3_notebook.ipynb](B3_Clothing_Reviews/B3_notebook.ipynb) | [70176526_B3_Report.pdf](B3_Clothing_Reviews/report/70176526_B3_Report.pdf) |
| **C** | **C1** | English→Urdu NMT (OPUS-100) | BiGRU+Bahdanau (Beam $k=4$): **BLEU 2.64**, chrF 15.68; MarianMT **BLEU 24.00**, chrF 41.18 | [C1_notebook.ipynb](C1_English_Urdu_NMT/C1_notebook.ipynb) | [70176526_C1_Report.pdf](C1_English_Urdu_NMT/report/70176526_C1_Report.pdf) |
| **C** | **C2** | BBC News Summarisation (XSum) | Fine-tuned `t5-small`: **ROUGE-1 18.51**, **ROUGE-2 2.83**, **ROUGE-L 14.22** | [C2_notebook.ipynb](C2_News_Summarisation/C2_notebook.ipynb) | [70176526_C2_Report.pdf](C2_News_Summarisation/report/70176526_C2_Report.pdf) |

---

## Repository Structure

```
AI101-ML-Assignment-70176526/
├── README.md
├── AI_DISCLOSURE.md
├── requirements.txt
├── .gitignore
├── A1_Breast_Cancer/        # A1_notebook.ipynb, figures/, data/README.md, report/
├── A2_Concrete_Strength/    # A2_notebook.ipynb, figures/, data/README.md, report/
├── A3_Dry_Bean/             # A3_notebook.ipynb, figures/, data/README.md, report/
├── B1_Fake_Job_Postings/    # B1_notebook.ipynb, figures/, data/README.md, report/
├── B2_Wine_Reviews/         # B2_notebook.ipynb, figures/, data/README.md, report/
├── B3_Clothing_Reviews/     # B3_notebook.ipynb, figures/, data/README.md, report/
├── C1_English_Urdu_NMT/     # C1_notebook.ipynb, figures/, data/README.md, report/
├── C2_News_Summarisation/   # C2_notebook.ipynb, figures/, data/README.md, report/
└── C3_Image_Captioning/     # C3_notebook.ipynb, figures/, data/README.md, report/
```

---

## How to Run the Code

1. **Create and activate a Python environment** (Python 3.11+ recommended):
   ```bash
   python -m venv venv
   source venv/bin/activate   # Windows: venv\Scripts\activate
   pip install -r requirements.txt
   ```
2. **Download datasets**: Follow the `data/README.md` instructions inside each task folder (`ucimlrepo` for A1–A3, `kagglehub` or Kaggle CLI for B1–B3 & C3, Hugging Face `datasets` for C1–C2). Datasets and large model checkpoints (`> 50 MB`) are excluded from version control via `.gitignore`.
3. **Execute any notebook** top-to-bottom:
   ```bash
   cd A2_Concrete_Strength
   jupyter nbconvert --to notebook --execute --inplace A2_notebook.ipynb
   ```
   Every notebook fixes `RANDOM_STATE = 42` and avoids train/test leakage by fitting all scalers, encoders, imputers, vectorisers, and vocabularies exclusively on the training split.

---

## AI Use Disclosure

All generative AI assistance across all nine tasks is documented in [AI_DISCLOSURE.md](AI_DISCLOSURE.md) and at the end of every two-page report.
