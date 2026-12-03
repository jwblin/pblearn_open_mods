---
id: intro_pfs_practice.numpy_2d_vectorized_indexing22
type: code
title: Selecting off-spec resistors from a test-tray grid
teaches: numpy_2d_vectorized_indexing
requires: numpy_2d_indexing, numpy_2d_vectorized_ops
---
An electrical engineer measures the resistance (in ohms) of `9`
resistors rated at `100` ohms, arranged in a `3`-row, `3`-column test-
tray grid: `[[98, 112, 100], [85, 103, 120], [95, 108, 90]]`. Import
`numpy` under its conventional alias `np`. Assign `resistance` the array
built from that nested list, then print only the entries that are out of
range -- below `90` or above `110`.

```starter
# your code here
```

```expected
[112  85 120]
```

```solution
import numpy as np

resistance = np.array([[98, 112, 100], [85, 103, 120], [95, 108, 90]])
print(resistance[(resistance < 90) | (resistance > 110)])
```

```learn_more
For more information on boolean arrays and indexing and
operations using array syntax in two-dimensional NumPy arrays,
see Sections 7.2.4 and 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
