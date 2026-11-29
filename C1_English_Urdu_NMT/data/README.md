# Dataset: OPUS-100 English–Urdu — Task C1

- **Source**: Hugging Face Datasets (`Helsinki-NLP/opus-100`, config `en-ur`)
- **URL**: https://huggingface.co/datasets/Helsinki-NLP/opus-100
- **Pretrained Comparison Model**: `Helsinki-NLP/opus-mt-en-ur` (MarianMT)
- **Size**: 753,913 raw training pairs; 2,000 validation pairs; 2,000 test pairs (cleaned 50,000 training subset used)

## How to Load
```python
from datasets import load_dataset
ds = load_dataset("Helsinki-NLP/opus-100", "en-ur")
```
