---
id: intro_pfs_practice.numerical_precision33
type: code
title: Comparing a dosing-pump loop total to a direct multiplication safely
teaches: numerical_precision
requires: numeric_types, arithmetic, modules_imports, for_loops_basic
---
A dosing pump adds `0.2` to a running total on each of `5` cycles. Assign `total` the value `0`, then use a `for` loop that runs `5` times to add `0.2` to `total` on each pass. Import `numpy` under its conventional alias `np`. Print whether `total` is close enough to call equal to `5 * 0.2`, computed directly, using numpy's dedicated function for that comparison.

```starter
# your code here
```

```expected
True
```

```solution
import numpy as np

total = 0
for _ in range(5):
    total += 0.2
print(np.isclose(total, 5 * 0.2))
```
