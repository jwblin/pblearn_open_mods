---
id: intro_pfs_practice.numerical_precision11
type: code
title: Comparing two arrays of computed rainfall totals safely
teaches: numerical_precision
requires: numeric_types, arithmetic, modules_imports
---
A lab computes the same two totals two different ways. The first way gives `[0.1 + 0.2, 0.2 + 0.1]`; the second way gives `[0.3, 0.3]`. Import `numpy` under its conventional alias `np`. Assign `computed` and `expected` the arrays built from those lists. Print whether every corresponding pair of values is close enough to call equal, using numpy's dedicated function for comparing two whole arrays this way at once, with no explicit loop.

```starter
# your code here
```

```expected
True
```

```solution
import numpy as np

computed = np.array([0.1 + 0.2, 0.2 + 0.1])
expected = np.array([0.3, 0.3])
print(np.allclose(computed, expected))
```
