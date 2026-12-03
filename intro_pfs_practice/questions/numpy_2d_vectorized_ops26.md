---
id: intro_pfs_practice.numpy_2d_vectorized_ops26
type: code
title: Totaling ticket sales across every theater
teaches: numpy_2d_vectorized_ops
requires: numpy_2d_arrays, numpy_1d_vectorized_ops
---
A venue manager records ticket sales at `3` theaters over `2` showtimes,
arranged one row per theater and one column per showtime: `[[40, 55], [30, 45],
[60, 70]]`. Import `numpy` under its conventional alias `np`. Assign `sales`
the array built from that nested list. Compute the total tickets sold for each
showtime, added up across every theater, with no explicit loop. Assign
`showtime_totals` the result and print it.

```starter
# your code here
```

```expected
[130 170]
```

```solution
import numpy as np

sales = np.array([[40, 55], [30, 45], [60, 70]])
showtime_totals = sales.sum(axis=0)
print(showtime_totals)
```

```learn_more
For more information on boolean arrays and indexing and
operations using array syntax in two-dimensional NumPy arrays,
see Sections 7.2.4 and 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
