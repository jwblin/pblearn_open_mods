---
id: intro_pfs_practice.numpy_1d_indexing26
type: code
title: Summing the first few hospital-bed-occupancy counts
teaches: numpy_1d_indexing
requires: numpy_1d_arrays, for_loops_basic
---
A hospital administrator records `5` daily bed-occupancy counts: `[42, 38, 45,
40, 50]`. Import `numpy` under its conventional alias `np`. Assign `occupancy`
the array built from that list. Using a for loop, add up just the first `3`
counts and print the total.

```starter
# your code here
```

```expected
125
```

```solution
import numpy as np

occupancy = np.array([42, 38, 45, 40, 50])
total = 0
for i in range(3):
    total += occupancy[i]
print(total)
```

```learn_more
For more information on accessing elements in NumPy arrays, see
Sections 5.2.6, 6.2.1, and 6.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
