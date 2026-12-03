---
id: intro_pfs_practice.numpy_2d_vectorized_indexing25
type: code
title: Flooring under-range pH readings across a reaction grid
teaches: numpy_2d_vectorized_indexing
requires: numpy_2d_indexing, numpy_2d_vectorized_ops
---
A chemist records the pH of `9` samples drawn from a reaction series,
arranged in a `3`-row, `3`-column grid: `[[6.8, 3.2, 7.1], [2.5, 6.5,
3.8], [7.0, 2.9, 6.2]]`. Import `numpy` under its conventional alias
`np`. Assign `ph_grid` the array built from that nested list. Raise
every entry below `4.0` up to `4.0`, in place, with no explicit loop,
then print `ph_grid`.

```starter
# your code here
```

```expected
[[6.8 4.  7.1]
 [4.  6.5 4. ]
 [7.  4.  6.2]]
```

```solution
import numpy as np

ph_grid = np.array([[6.8, 3.2, 7.1], [2.5, 6.5, 3.8], [7.0, 2.9, 6.2]])
ph_grid[ph_grid < 4.0] = 4.0
print(ph_grid)
```

```learn_more
For more information on boolean arrays and indexing and
operations using array syntax in two-dimensional NumPy arrays,
see Sections 7.2.4 and 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
