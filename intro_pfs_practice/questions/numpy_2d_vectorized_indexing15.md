---
id: intro_pfs_practice.numpy_2d_vectorized_indexing15
type: code
title: Counting heavy-runoff points in a catchment grid
teaches: numpy_2d_vectorized_indexing
requires: numpy_2d_indexing, numpy_2d_vectorized_ops
---
A hydrologist measures surface runoff (in mm) at `9` catchment points
arranged in a `3`-row, `3`-column grid after a storm: `[[2.1, 8.5, 3.0],
[9.2, 1.8, 7.4], [4.0, 10.1, 2.5]]`. Import `numpy` under its
conventional alias `np`. Assign `runoff` the array built from that
nested list, then print how many entries are above `5.0`, with no
explicit loop.

```starter
# your code here
```

```expected
4
```

```solution
import numpy as np

runoff = np.array([[2.1, 8.5, 3.0], [9.2, 1.8, 7.4], [4.0, 10.1, 2.5]])
print((runoff > 5.0).sum())
```

```learn_more
For more information on boolean arrays and indexing and
operations using array syntax in two-dimensional NumPy arrays,
see Sections 7.2.4 and 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
