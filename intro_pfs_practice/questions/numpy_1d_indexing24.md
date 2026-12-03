---
id: intro_pfs_practice.numpy_1d_indexing24
type: code
title: Looping over the first few vineyard sugar readings
teaches: numpy_1d_indexing
requires: numpy_1d_arrays, for_loops_basic
---
A viticulturist records `6` grape sugar-content readings (in Brix): `[18.0,
19.5, 21.0, 20.5, 22.0, 23.0]`. Import `numpy` under its conventional alias
`np`. Assign `sugar` the array built from that list. Using a for loop, print
just the first `3` readings, one per line.

```starter
# your code here
```

```expected
18.0
19.5
21.0
```

```solution
import numpy as np

sugar = np.array([18.0, 19.5, 21.0, 20.5, 22.0, 23.0])
for i in range(3):
    print(sugar[i])
```

```learn_more
For more information on accessing elements in NumPy arrays, see
Sections 5.2.6, 6.2.1, and 6.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
