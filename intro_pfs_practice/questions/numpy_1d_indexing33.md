---
id: intro_pfs_practice.numpy_1d_indexing33
type: code
title: Classifying battery-charge trends on a rover
teaches: numpy_1d_indexing
requires: numpy_1d_arrays, for_loops_basic, conditionals
---
A planetary rover logs battery charge (as a percentage) at `5` checkpoints:
`[80, 85, 70, 70, 90]`. Import `numpy` under its conventional alias `np`.
Assign `charge` the array built from that list. Using a for loop, compare each
checkpoint's charge to the next. For each such pair, print `charging` if it
increased, `draining` if it decreased, or `holding` if it stayed the same.

```starter
# your code here
```

```expected
charging
draining
holding
charging
```

```solution
import numpy as np

charge = np.array([80, 85, 70, 70, 90])
for i in range(len(charge) - 1):
    diff = charge[i + 1] - charge[i]
    if diff > 0:
        print("charging")
    elif diff < 0:
        print("draining")
    else:
        print("holding")
```

```learn_more
For more information on accessing elements in NumPy arrays, see
Sections 5.2.6, 6.2.1, and 6.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
