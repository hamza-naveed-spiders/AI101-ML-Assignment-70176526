# Dataset: XSum (BBC Extreme Summarisation) — Task C2

- **Source**: Hugging Face Datasets (`EdinburghNLP/xsum`)
- **URL**: https://huggingface.co/datasets/EdinburghNLP/xsum
- **Authors**: Shashi Narayan, Shay B. Cohen, Mirella Lapata (EMNLP 2018)
- **Size**: 226,711 BBC articles with single-sentence summaries (204,045 train / 11,332 val / 11,334 test); sampled 20,000 / 1,000 / 1,000 with seed 42.

## How to Load
```python
from datasets import load_dataset
xsum = load_dataset("EdinburghNLP/xsum")
```
