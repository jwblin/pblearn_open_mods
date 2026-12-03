---
id: intro_pfs_practice.numpy_2d_vectorized_indexing32
type: code
title: Reading one column of a boolean mask of low-yield flags
teaches: numpy_2d_vectorized_indexing
requires: numpy_2d_indexing, numpy_2d_vectorized_ops
---
A chemical engineer logs reactor yield (percent) at `6` points arranged
in a `3`-row, `2`-column grid: `[[88, 92], [76, 95], [80, 85]]`. Import
`numpy` under its conventional alias `np`. Assign `yield_pct` the array
built from that nested list. Assign `mask` the result of `yield_pct <
90`. A boolean array indexes just like any other array: using numpy's
comma notation, print the second column of `mask`, in full.

```starter
# your code here
```

```expected
[False False  True]
```

```solution
import numpy as np

yield_pct = np.array([[88, 92], [76, 95], [80, 85]])
mask = yield_pct < 90
print(mask[:, 1])
```

```learn_more
For more information on boolean arrays and indexing and
operations using array syntax in two-dimensional NumPy arrays,
see Sections 7.2.4 and 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
