---
id: intro_pfs_practice.numpy_1d_indexing39
type: code
title: Classifying production-line throughput swings
teaches: numpy_1d_indexing
requires: numpy_1d_arrays, for_loops_basic, conditionals
---
A manufacturing supervisor records units produced per hour over `5` hours:
`[200, 210, 190, 190, 230]`. Import `numpy` under its conventional alias `np`.
Assign `throughput` the array built from that list. Using a for loop, compare
each hour's throughput to the next. For each such pair, print `speeding up` if
it rose, `slowing down` if it fell, or `steady` if it stayed the same.

```starter
# your code here
```

```expected
speeding up
slowing down
steady
speeding up
```

```solution
import numpy as np

throughput = np.array([200, 210, 190, 190, 230])
for i in range(len(throughput) - 1):
    diff = throughput[i + 1] - throughput[i]
    if diff > 0:
        print("speeding up")
    elif diff < 0:
        print("slowing down")
    else:
        print("steady")
```

```learn_more
For more information on accessing elements in NumPy arrays, see
Sections 5.2.6, 6.2.1, and 6.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
