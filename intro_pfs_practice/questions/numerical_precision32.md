---
id: intro_pfs_practice.numerical_precision32
type: code
title: Comparing a flow-meter loop total to a direct multiplication safely
teaches: numerical_precision
requires: numeric_types, arithmetic, modules_imports, for_loops_basic
---
A flow meter adds `0.1` to a running total on each of `10` ticks. Assign `total` the value `0`, then use a `for` loop that runs `10` times to add `0.1` to `total` on each pass. Import `numpy` under its conventional alias `np`. Print whether `total` is close enough to call equal to `10 * 0.1`, computed directly, using numpy's dedicated function for that comparison.

```starter
# your code here
```

```expected
True
```

```solution
import numpy as np

total = 0
for _ in range(10):
    total += 0.1
print(np.isclose(total, 10 * 0.1))
```
