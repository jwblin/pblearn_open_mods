---
id: intro_pfs_practice.numerical_precision6
type: code
title: Comparing two sound-intensity totals for closeness, not exact equality
teaches: numerical_precision
requires: numeric_types, arithmetic, modules_imports
---
A lab wants to check whether two computed sound-intensity totals are close enough to call equal, rather than relying on exact equality, which floating-point roundoff can break. Import `numpy` under its conventional alias `np`. Assign `a` the value `0.4 + 0.4` and `b` the value `0.8`. Print whether `a` and `b` are close enough to call equal, using numpy's dedicated function for that comparison.

```starter
# your code here
```

```expected
True
```

```solution
import numpy as np

a = 0.4 + 0.4
b = 0.8
print(np.isclose(a, b))
```
