---
id: intro_pfs_practice.numpy_1d_indexing28
type: code
title: Summing a range of avalanche-beacon battery readings
teaches: numpy_1d_indexing
requires: numpy_1d_arrays, for_loops_basic
---
A ski-patrol team records `5` beacon battery levels (as a percentage): `[90,
85, 70, 60, 95]`. Import `numpy` under its conventional alias `np`. Assign
`battery` the array built from that list. Using a for loop, add up just the
middle `3` levels and print the total.

```starter
# your code here
```

```expected
215
```

```solution
import numpy as np

battery = np.array([90, 85, 70, 60, 95])
total = 0
for i in range(1, 4):
    total += battery[i]
print(total)
```

```learn_more
For more information on accessing elements in NumPy arrays, see
Sections 5.2.6, 6.2.1, and 6.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
