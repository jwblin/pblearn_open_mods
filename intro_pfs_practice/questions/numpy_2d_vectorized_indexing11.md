---
id: intro_pfs_practice.numpy_2d_vectorized_indexing11
type: code
title: Counting thrust anomalies in a static-fire test grid
teaches: numpy_2d_vectorized_indexing
requires: numpy_2d_indexing, numpy_2d_vectorized_ops
---
An aerospace engineer records thrust (in kN) at `9` moments arranged in
a `3`-row, `3`-column static-fire test grid: `[[850, 920, 780], [905,
760, 898], [810, 940, 770]]`. Import `numpy` under its conventional
alias `np`. Assign `thrust` the array built from that nested list, then
print how many entries are below `800`, with no explicit loop.

```starter
# your code here
```

```expected
3
```

```solution
import numpy as np

thrust = np.array([[850, 920, 780], [905, 760, 898], [810, 940, 770]])
print((thrust < 800).sum())
```

```learn_more
For more information on boolean arrays and indexing and
operations using array syntax in two-dimensional NumPy arrays,
see Sections 7.2.4 and 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
