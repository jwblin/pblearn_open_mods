---
id: intro_pfs_practice.numpy_1d_indexing23
type: code
title: Looping over a range of borehole gas readings
teaches: numpy_1d_indexing
requires: numpy_1d_arrays, for_loops_basic
---
A mining engineer records `5` gas-concentration readings (in ppm): `[12.0,
25.0, 30.0, 18.0, 15.0]`. Import `numpy` under its conventional alias `np`.
Assign `gas` the array built from that list. Using a for loop, print just the
middle `3` readings, one per line -- leaving out the first and last.

```starter
# your code here
```

```expected
25.0
30.0
18.0
```

```solution
import numpy as np

gas = np.array([12.0, 25.0, 30.0, 18.0, 15.0])
for i in range(1, 4):
    print(gas[i])
```

```learn_more
For more information on accessing elements in NumPy arrays, see
Sections 5.2.6, 6.2.1, and 6.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
