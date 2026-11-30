# Dataset: Flickr8k Image Captioning — Task C3

- **Source**: Kaggle (`adityajn105/flickr8k`)
- **URL**: https://www.kaggle.com/datasets/adityajn105/flickr8k
- **Original Paper**: M. Hodosh, P. Young, and J. Hockenmaier (2013)
- **Size**: 8,091 images × 5 captions each (40,455 captions). Split by image into 6,000 train / 1,000 val / 1,091 test.

## How to Download
Using `kagglehub`:
```python
import kagglehub
path = kagglehub.dataset_download("adityajn105/flickr8k")
```
Or using the Kaggle CLI:
```bash
kaggle datasets download -d adityajn105/flickr8k --unzip -p data/
```
