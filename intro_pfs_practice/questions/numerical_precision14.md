---
id: intro_pfs_practice.numerical_precision14
type: code
title: Comparing two arrays of computed calibration totals safely
teaches: numerical_precision
requires: numeric_types, arithmetic, modules_imports
---
A robotics lab computes the same two calibration totals two different ways. The first way gives `[0.9 + 0.05, 0.5 + 0.45]`; the second way gives `[0.95, 0.95]`. Import `numpy` under its conventional alias `np`. Assign `computed` and `expected` the arrays built from those lists. Print whether every corresponding pair of values is close enough to call equal, using numpy's dedicated function for comparing two whole arrays this way at once, with no explicit loop.

```starter
# your code here
```

```expected
True
```

```solution
import numpy as np

computed = np.array([0.9 + 0.05, 0.5 + 0.45])
expected = np.array([0.95, 0.95])
print(np.allclose(computed, expected))
```
