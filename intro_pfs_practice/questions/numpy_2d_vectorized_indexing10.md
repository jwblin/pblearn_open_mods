---
id: intro_pfs_practice.numpy_2d_vectorized_indexing10
type: code
title: Counting overdosed trial subjects in a dosage grid
teaches: numpy_2d_vectorized_indexing
requires: numpy_2d_indexing, numpy_2d_vectorized_ops
---
A pharmacologist records the blood concentration (in mg/L) of a drug in
`9` trial subjects arranged in a `3`-row, `3`-column grid: `[[2.1, 5.8,
3.4], [6.2, 4.0, 5.9], [3.0, 6.5, 4.5]]`. Import `numpy` under its
conventional alias `np`. Assign `concentration` the array built from
that nested list, then print how many entries are above `5.0`, with no
explicit loop.

```starter
# your code here
```

```expected
4
```

```solution
import numpy as np

concentration = np.array([[2.1, 5.8, 3.4], [6.2, 4.0, 5.9], [3.0, 6.5, 4.5]])
print((concentration > 5.0).sum())
```

```learn_more
For more information on boolean arrays and indexing and
operations using array syntax in two-dimensional NumPy arrays,
see Sections 7.2.4 and 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
