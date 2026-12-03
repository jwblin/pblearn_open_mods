---
id: intro_pfs_practice.numerical_precision13
type: code
title: Comparing two arrays of computed irrigation totals safely
teaches: numerical_precision
requires: numeric_types, arithmetic, modules_imports
---
A farm computes the same two irrigation totals two different ways. The first way gives `[0.1 + 0.6, 0.5 + 0.2]`; the second way gives `[0.7, 0.7]`. Import `numpy` under its conventional alias `np`. Assign `computed` and `expected` the arrays built from those lists. Print whether every corresponding pair of values is close enough to call equal, using numpy's dedicated function for comparing two whole arrays this way at once, with no explicit loop.

```starter
# your code here
```

```expected
True
```

```solution
import numpy as np

computed = np.array([0.1 + 0.6, 0.5 + 0.2])
expected = np.array([0.7, 0.7])
print(np.allclose(computed, expected))
```
