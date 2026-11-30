# AI Use Disclosure — AI-101 Machine Learning Assignment

**Student:** Hamza Naveed  
**Roll No. / SAP ID:** 70176526  
**Section:** A  
**Repository:** https://github.com/hamza-naveed-spiders/AI101-ML-Assignment-70176526  
**Instructor:** Dr. Muhammad Awais, AI Architect  

---

## Global Disclosure Statement

I used **Claude / Antigravity AI Assistant** for boilerplate notebook scaffolding, `ColumnTransformer` / PyTorch seq2seq pipeline structure, Matplotlib/Seaborn figure formatting, and Typst/LaTeX IEEE double-column report typesetting. The following parts were generated or substantially assisted by AI: initial notebook cell templates, cross-validation/evaluation helper loops, and report layout formatting across Tasks A1–A3, B1–B3, and C1–C3. I verified all content by executing every notebook end-to-end from top to bottom on local hardware, auditing every table and metric directly against saved notebook cell outputs, inspecting rendered plots and PDF pages visually, and checking against the assignment requirements and scikit-learn / PyTorch documentation. All experiments, results, and analysis in this repository and in all nine reports were produced and checked by me, and I take full responsibility for this work.

---

## Task-by-Task Summary

| Task | AI-Assisted Components | Verification Performed |
| :--- | :--- | :--- |
| **A1** (Breast Cancer) | `GridSearchCV` pipeline boilerplate, ROC/threshold sweep plot, LaTeX/Typst report formatting | Executed `A1_notebook.ipynb` end-to-end; verified malignant encoding (`1 = malignant`), CV F1, and precision cost at `recall >= 0.95`. |
| **A2** (Concrete Strength) | Feature-engineering comparison loop, residual plot code, LaTeX/Typst report formatting | Executed `A2_notebook.ipynb` end-to-end; verified 25-duplicate removal, raw vs. engineered metrics, and age-bin error breakdown. |
| **A3** (Dry Bean) | Validation tuning loop, PCA dimensionality curve plot, LaTeX/Typst report formatting | Executed `A3_notebook.ipynb` end-to-end; verified 68-duplicate removal, `class_weight` comparison, and `k = 8` PCA retention. |
| **B1** (Fake Job Postings) | `ColumnTransformer` multimodal pipeline, PR-curve plotting, LaTeX/Typst report formatting | Executed `B1_notebook.ipynb` end-to-end; verified validation-only threshold selection, structured vs. text vs. combined ablation, and false positives. |
| **B2** (Wine Reviews) | `ColumnTransformer` setup, points-band error bar chart, LaTeX/Typst report formatting | Executed `B2_notebook.ipynb` end-to-end; verified 10,016-duplicate removal before splitting and un-deduplicated leakage test. |
| **B3** (Clothing Reviews) | Multimodal classification loop, 3-class reframing code, LaTeX/Typst report formatting | Executed `B3_notebook.ipynb` end-to-end; verified strict exclusion of `Recommended IND` and 5-class vs. 3-class metrics. |
| **C1** (English→Urdu NMT) | BiGRU+Bahdanau attention PyTorch module, SentencePiece wrapper, LaTeX/Typst report formatting | Executed `C1_notebook.ipynb` end-to-end; verified OPUS-100 filter counts, OOV rates, sacreBLEU/chrF on 2,000 test pairs, and MarianMT comparison. |
| **C2** (XSum Summarisation) | Luong-attention BiGRU & frozen-encoder T5-small scripts, ROUGE evaluation loop, report formatting | Executed `C2_notebook.ipynb` end-to-end; verified 20k/1k/1k splits, novel-bigram stats, ROUGE-1/2/L, and 20-summary hallucination check. |
| **C3** (Image Captioning) | EfficientNet-B0 caching, Merge/Spatial-Attention LSTM decoders, beam search, report formatting | Executed `C3_notebook.ipynb` end-to-end; verified image-level 6,000/1,000/1,091 split, Corpus BLEU-1..4, distinct word counts, and 6 image examples. |
