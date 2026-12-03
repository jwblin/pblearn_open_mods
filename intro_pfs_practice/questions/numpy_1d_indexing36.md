---
id: intro_pfs_practice.numpy_1d_indexing36
type: code
title: Classifying signal-strength changes at a cell tower
teaches: numpy_1d_indexing
requires: numpy_1d_arrays, for_loops_basic, conditionals
---
A telecom engineer records signal strength (in dBm) at a tower over `5`
successive checks: `[-70, -65, -72, -72, -60]`. Import `numpy` under its
conventional alias `np`. Assign `signal` the array built from that list. Using
a for loop, compare each check to the next. For each such pair, print
`improved` if the value rose, `degraded` if it fell, or `unchanged` if it
stayed the same.

```starter
# your code here
```

```expected
improved
degraded
unchanged
improved
```

```solution
import numpy as np

signal = np.array([-70, -65, -72, -72, -60])
for i in range(len(signal) - 1):
    diff = signal[i + 1] - signal[i]
    if diff > 0:
        print("improved")
    elif diff < 0:
        print("degraded")
    else:
        print("unchanged")
```

```learn_more
For more information on accessing elements in NumPy arrays, see
Sections 5.2.6, 6.2.1, and 6.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
