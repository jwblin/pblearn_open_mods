---
id: intro_pfs_practice.numerical_precision16
type: code
title: Comparing two grids of computed case-rate totals safely
teaches: numerical_precision
requires: numeric_types, arithmetic, modules_imports
---
An epidemiology team computes the same `4` totals two different ways, arranged in a `2`-row, `2`-column grid. The first way gives `[[0.2 + 0.3, 0.4 + 0.1], [0.6 + 0.1, 0.3 + 0.4]]`; the second way gives `[[0.5, 0.5], [0.7, 0.7]]`. Import `numpy` under its conventional alias `np`. Assign `computed` and `expected` the arrays built from those nested lists. Print whether every corresponding pair of values is close enough to call equal, using numpy's dedicated function for comparing two whole arrays this way at once, with no explicit loop.

```starter
# your code here
```

```expected
True
```

```solution
import numpy as np

computed = np.array([[0.2 + 0.3, 0.4 + 0.1], [0.6 + 0.1, 0.3 + 0.4]])
expected = np.array([[0.5, 0.5], [0.7, 0.7]])
print(np.allclose(computed, expected))
```
