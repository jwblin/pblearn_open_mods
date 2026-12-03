---
id: intro_pfs_practice.numpy_2d_indexing1
type: code
title: Accessing a single titration endpoint by row and column
teaches: numpy_2d_indexing
requires: numpy_2d_arrays
---
A chemist titrates `3` samples against `3` indicators, arranging the
endpoint volume (in mL) one row per sample and one column per indicator:
`[[12.5, 14.0, 13.2], [11.8, 13.5, 12.0], [15.1, 14.8, 13.9]]`. Import
`numpy` under its conventional alias `np`. Assign `titer` the array
built from that nested list, then print the reading from the second
row's third column.

```starter
# your code here
```

```expected
12.0
```

```solution
import numpy as np

titer = np.array([[12.5, 14.0, 13.2], [11.8, 13.5, 12.0], [15.1, 14.8, 13.9]])
print(titer[1, 2])
```

```learn_more
For more information on two-dimensional NumPy array indexing,
see Sections 7.2.1-7.2.3 and 7.2.5 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
