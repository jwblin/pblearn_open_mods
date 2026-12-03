---
id: intro_pfs_practice.numerical_precision27
type: code
title: Finding genuine mismatches among computed yield totals
teaches: numerical_precision
requires: numeric_types, arithmetic, modules_imports, numpy_1d_vectorized_indexing
---
An agriculture co-op computes `4` totals two different ways. The first way gives `[0.1 + 0.4, 0.2 + 0.6, 0.5 + 0.5, 0.3 + 0.4]`; the second way, which should match except for an actual data-entry error somewhere, gives `[0.5, 0.8, 1.0, 0.7]`. Import `numpy` under its conventional alias `np`. Assign `computed` and `expected` the arrays built from those lists. Print only the values in `computed` that differ from their counterpart in `expected` by more than `1e-6` -- too large a gap to blame on ordinary floating-point roundoff, so these are the genuine mismatches.

```starter
# your code here
```

```expected
[]
```

```solution
import numpy as np

computed = np.array([0.1 + 0.4, 0.2 + 0.6, 0.5 + 0.5, 0.3 + 0.4])
expected = np.array([0.5, 0.8, 1.0, 0.7])
print(computed[abs(computed - expected) > 1e-6])
```
