---
id: intro_pfs_practice.numerical_precision4
type: code
title: Comparing two dose volumes for closeness, not exact equality
teaches: numerical_precision
requires: numeric_types, arithmetic, modules_imports
---
A pharmacy wants to check whether two computed dose volumes are close enough to call equal, rather than relying on exact equality, which floating-point roundoff can break. Import `numpy` under its conventional alias `np`. Assign `a` the value `0.1 + 0.5` and `b` the value `0.6`. Print whether `a` and `b` are close enough to call equal, using numpy's dedicated function for that comparison.

```starter
# your code here
```

```expected
True
```

```solution
import numpy as np

a = 0.1 + 0.5
b = 0.6
print(np.isclose(a, b))
```
