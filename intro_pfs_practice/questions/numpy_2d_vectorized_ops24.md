---
id: intro_pfs_practice.numpy_2d_vectorized_ops24
type: code
title: Totaling classroom attendance across every school
teaches: numpy_2d_vectorized_ops
requires: numpy_2d_arrays, numpy_1d_vectorized_ops
---
A district administrator records student attendance at `2` schools over `3`
days, arranged one row per school and one column per day: `[[180, 175, 190],
[220, 215, 225]]`. Import `numpy` under its conventional alias `np`. Assign
`attendance` the array built from that nested list. Compute the total
attendance on each day, added up across every school, with no explicit loop.
Assign `day_totals` the result and print it.

```starter
# your code here
```

```expected
[400 390 415]
```

```solution
import numpy as np

attendance = np.array([[180, 175, 190], [220, 215, 225]])
day_totals = attendance.sum(axis=0)
print(day_totals)
```

```learn_more
For more information on boolean arrays and indexing and
operations using array syntax in two-dimensional NumPy arrays,
see Sections 7.2.4 and 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
