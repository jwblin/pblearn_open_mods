---
id: intro_pfs_practice.numpy_2d_vectorized_indexing14
type: code
title: Counting hard alloy samples in a hardness grid
teaches: numpy_2d_vectorized_indexing
requires: numpy_2d_indexing, numpy_2d_vectorized_ops
---
A materials scientist measures hardness (in Brinell units) of `9` alloy
samples arranged in a `3`-row, `3`-column grid: `[[180, 95, 210], [140,
230, 90], [200, 150, 110]]`. Import `numpy` under its conventional alias
`np`. Assign `hardness` the array built from that nested list, then
print how many entries are at or above `180`, with no explicit loop.

```starter
# your code here
```

```expected
4
```

```solution
import numpy as np

hardness = np.array([[180, 95, 210], [140, 230, 90], [200, 150, 110]])
print((hardness >= 180).sum())
```

```learn_more
For more information on boolean arrays and indexing and
operations using array syntax in two-dimensional NumPy arrays,
see Sections 7.2.4 and 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
