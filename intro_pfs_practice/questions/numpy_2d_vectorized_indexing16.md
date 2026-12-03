---
id: intro_pfs_practice.numpy_2d_vectorized_indexing16
type: code
title: Counting elevated methane readings in a monitoring grid
teaches: numpy_2d_vectorized_indexing
requires: numpy_2d_indexing, numpy_2d_vectorized_ops
---
A climatologist records atmospheric methane (in ppb above baseline) at
`9` stations arranged in a `3`-row, `3`-column grid: `[[12, 35, 48],
[20, 55, 30], [40, 18, 52]]`. Import `numpy` under its conventional
alias `np`. Assign `methane` the array built from that nested list, then
print how many entries are above `40`, with no explicit loop.

```starter
# your code here
```

```expected
3
```

```solution
import numpy as np

methane = np.array([[12, 35, 48], [20, 55, 30], [40, 18, 52]])
print((methane > 40).sum())
```

```learn_more
For more information on boolean arrays and indexing and
operations using array syntax in two-dimensional NumPy arrays,
see Sections 7.2.4 and 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
