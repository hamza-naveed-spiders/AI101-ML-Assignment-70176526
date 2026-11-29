# Dataset: Concrete Compressive Strength — Task A2

- **Source**: UCI Machine Learning Repository (ID 165)
- **URL**: https://archive.ics.uci.edu/dataset/165/concrete+compressive+strength
- **Author**: I-Cheng Yeh (1998)
- **Licence**: CC BY 4.0
- **Size**: 1,030 samples, 8 numeric mix-design and age features, continuous target (compressive strength in MPa)

## How to Load
```python
from ucimlrepo import fetch_ucirepo
concrete = fetch_ucirepo(id=165)
X = concrete.data.features
y = concrete.data.targets
```
