# Dataset: Wine Reviews (WineEnthusiast) — Task B2

- **Source**: Kaggle (`zynicide/wine-reviews`, file `winemag-data-130k-v2.csv`)
- **URL**: https://www.kaggle.com/datasets/zynicide/wine-reviews
- **Collector**: Zack Thoutt (scraped from WineEnthusiast, 2017)
- **Size**: 129,971 raw reviews × 14 columns (~120k unique after deduplication); target `points` (80–100)

## How to Download
Using `kagglehub`:
```python
import kagglehub
path = kagglehub.dataset_download("zynicide/wine-reviews")
```
Or using the Kaggle CLI:
```bash
kaggle datasets download -d zynicide/wine-reviews --unzip -p data/
```
