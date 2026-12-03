---
id: intro_pfs_practice.numpy_2d_vectorized_ops22
type: code
title: Totaling production-line defects across a shift
teaches: numpy_2d_vectorized_ops
requires: numpy_2d_arrays, numpy_1d_vectorized_ops
---
A quality engineer records defect counts from `2` production lines across `4`
inspection rounds, arranged one row per line and one column per round: `[[3, 1,
2, 0], [5, 4, 3, 2]]`. Import `numpy` under its conventional alias `np`. Assign
`defects` the array built from that nested list. Compute the total defects on
each line, added up across every round, with no explicit loop. Assign
`line_totals` the result and print it.

```starter
# your code here
```

```expected
[ 6 14]
```

```solution
import numpy as np

defects = np.array([[3, 1, 2, 0], [5, 4, 3, 2]])
line_totals = defects.sum(axis=1)
print(line_totals)
```

```learn_more
For more information on boolean arrays and indexing and
operations using array syntax in two-dimensional NumPy arrays,
see Sections 7.2.4 and 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
