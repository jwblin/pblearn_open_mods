---
id: intro_pfs_practice.numpy_1d_indexing15
type: code
title: Selecting the last few glacier-melt measurements
teaches: numpy_1d_indexing
requires: numpy_1d_arrays
---
A glaciologist records `6` days of glacier melt (in cm): `[1.2, 1.5, 1.8, 2.0,
2.4, 2.1]`. Import `numpy` under its conventional alias `np`. Assign `melt` the
array built from that list, then print just the last `3` days' melt amounts.

```starter
# your code here
```

```expected
[2.  2.4 2.1]
```

```solution
import numpy as np

melt = np.array([1.2, 1.5, 1.8, 2.0, 2.4, 2.1])
print(melt[-3:])
```

```learn_more
For more information on accessing elements in NumPy arrays, see
Sections 5.2.6, 6.2.1, and 6.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
