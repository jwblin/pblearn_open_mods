---
id: intro_pfs_practice.numerical_precision12
type: code
title: Comparing two arrays of computed load totals safely
teaches: numerical_precision
requires: numeric_types, arithmetic, modules_imports
---
A structural lab computes the same two load totals two different ways. The first way gives `[0.4 + 0.4, 0.3 + 0.3]`; the second way gives `[0.8, 0.6]`. Import `numpy` under its conventional alias `np`. Assign `computed` and `expected` the arrays built from those lists. Print whether every corresponding pair of values is close enough to call equal, using numpy's dedicated function for comparing two whole arrays this way at once, with no explicit loop.

```starter
# your code here
```

```expected
True
```

```solution
import numpy as np

computed = np.array([0.4 + 0.4, 0.3 + 0.3])
expected = np.array([0.8, 0.6])
print(np.allclose(computed, expected))
```
