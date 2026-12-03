---
id: intro_pfs_practice.numerical_precision34
type: code
title: Comparing a tracking-motor loop total to a direct multiplication safely
teaches: numerical_precision
requires: numeric_types, arithmetic, modules_imports, for_loops_basic
---
A telescope's tracking motor adds `0.3` arcseconds to a running total on each of `7` steps. Assign `total` the value `0`, then use a `for` loop that runs `7` times to add `0.3` to `total` on each pass. Import `numpy` under its conventional alias `np`. Print whether `total` is close enough to call equal to `7 * 0.3`, computed directly, using numpy's dedicated function for that comparison.

```starter
# your code here
```

```expected
True
```

```solution
import numpy as np

total = 0
for _ in range(7):
    total += 0.3
print(np.isclose(total, 7 * 0.3))
```
