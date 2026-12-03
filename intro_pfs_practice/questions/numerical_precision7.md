---
id: intro_pfs_practice.numerical_precision7
type: code
title: Comparing two streamflow totals for closeness, not exact equality
teaches: numerical_precision
requires: numeric_types, arithmetic, modules_imports
---
A lab wants to check whether two computed streamflow totals are close enough to call equal, rather than relying on exact equality, which floating-point roundoff can break. Import `numpy` under its conventional alias `np`. Assign `a` the value `0.9 + 0.1` and `b` the value `1.0`. Print whether `a` and `b` are close enough to call equal, using numpy's dedicated function for that comparison.

```starter
# your code here
```

```expected
True
```

```solution
import numpy as np

a = 0.9 + 0.1
b = 1.0
print(np.isclose(a, b))
```
