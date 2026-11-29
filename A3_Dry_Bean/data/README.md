# Dataset: Dry Bean Dataset — Task A3

- **Source**: UCI Machine Learning Repository (ID 602)
- **URL**: https://archive.ics.uci.edu/dataset/602/dry+bean+dataset
- **Authors**: Murat Koklu, Ilker Ali Ozkan (2020)
- **Licence**: CC BY 4.0
- **Size**: 13,611 samples, 16 numeric shape/dimensional features, 7 bean varieties

## How to Load
```python
from ucimlrepo import fetch_ucirepo
dry_bean = fetch_ucirepo(id=602)
X = dry_bean.data.features
y = dry_bean.data.targets
```
