---
id: intro_pfs_practice.numerical_precision31
type: code
title: Finding genuine mismatches in a grid of computed hardness totals
teaches: numerical_precision
requires: numeric_types, arithmetic, modules_imports, numpy_2d_vectorized_indexing
---
A materials lab computes `4` totals two different ways, arranged in a `2`-row, `2`-column grid. The first way gives `[[0.6 + 0.3, 0.2 + 0.7], [0.4 + 0.1, 0.5 + 0.5]]`; the second way, which should match except for an actual data-entry error somewhere, gives `[[0.9, 0.9], [0.5, 0.0]]`. Import `numpy` under its conventional alias `np`. Assign `computed` and `expected` the arrays built from those nested lists. Print only the values in `computed` that differ from their counterpart in `expected` by more than `1e-6` -- too large a gap to blame on ordinary floating-point roundoff, so these are the genuine mismatches.

```starter
# your code here
```

```expected
[1.]
```

```solution
import numpy as np

computed = np.array([[0.6 + 0.3, 0.2 + 0.7], [0.4 + 0.1, 0.5 + 0.5]])
expected = np.array([[0.9, 0.9], [0.5, 0.0]])
print(computed[abs(computed - expected) > 1e-6])
```
