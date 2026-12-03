---
id: intro_pfs_practice.numpy_1d_indexing25
type: code
title: Looping over the last few shipping-container weights
teaches: numpy_1d_indexing
requires: numpy_1d_arrays, for_loops_basic
---
A port logistics team records `6` container weights (in tons): `[12.0, 15.0,
10.0, 18.0, 14.0, 16.0]`. Import `numpy` under its conventional alias `np`.
Assign `container_weights` the array built from that list. Using a for loop,
print just the last `3` weights, one per line.

```starter
# your code here
```

```expected
18.0
14.0
16.0
```

```solution
import numpy as np

container_weights = np.array([12.0, 15.0, 10.0, 18.0, 14.0, 16.0])
for i in range(3, 6):
    print(container_weights[i])
```

```learn_more
For more information on accessing elements in NumPy arrays, see
Sections 5.2.6, 6.2.1, and 6.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
