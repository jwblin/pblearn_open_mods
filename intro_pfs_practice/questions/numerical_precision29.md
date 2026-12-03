---
id: intro_pfs_practice.numerical_precision29
type: code
title: Finding genuine mismatches in a grid of computed energy totals
teaches: numerical_precision
requires: numeric_types, arithmetic, modules_imports, numpy_2d_vectorized_indexing
---
A seismology team computes `4` totals two different ways, arranged in a `2`-row, `2`-column grid. The first way gives `[[0.1 + 0.2, 0.2 + 0.4], [0.4 + 0.5, 0.3 + 0.8]]`; the second way, which should match except for an actual data-entry error somewhere, gives `[[0.3, 0.6], [1.0, 2.1]]`. Import `numpy` under its conventional alias `np`. Assign `computed` and `expected` the arrays built from those nested lists. Print only the values in `computed` that differ from their counterpart in `expected` by more than `1e-6` -- too large a gap to blame on ordinary floating-point roundoff, so these are the genuine mismatches.

```starter
# your code here
```

```expected
[0.9 1.1]
```

```solution
import numpy as np

computed = np.array([[0.1 + 0.2, 0.2 + 0.4], [0.4 + 0.5, 0.3 + 0.8]])
expected = np.array([[0.3, 0.6], [1.0, 2.1]])
print(computed[abs(computed - expected) > 1e-6])
```
