# Dataset: Women's E-Commerce Clothing Reviews — Task B3

- **Source**: Kaggle (`nicapotato/womens-ecommerce-clothing-reviews`)
- **URL**: https://www.kaggle.com/datasets/nicapotato/womens-ecommerce-clothing-reviews
- **Size**: 23,486 reviews × 10 columns; target `Rating` (1–5 stars)
- **Leakage Rule**: `Recommended IND` must NEVER be used as an input feature because it is submitted concurrently with the star rating.

## How to Download
Using `kagglehub`:
```python
import kagglehub
path = kagglehub.dataset_download("nicapotato/womens-ecommerce-clothing-reviews")
```
Or using the Kaggle CLI:
```bash
kaggle datasets download -d nicapotato/womens-ecommerce-clothing-reviews --unzip -p data/
```
