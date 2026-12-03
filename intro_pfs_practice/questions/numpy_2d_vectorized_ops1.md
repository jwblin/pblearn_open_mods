---
id: intro_pfs_practice.numpy_2d_vectorized_ops1
type: code
title: Combining two fermentation batches' sugar readings
teaches: numpy_2d_vectorized_ops
requires: numpy_2d_arrays, numpy_1d_vectorized_ops
---
A food scientist runs the same fermentation test on a `2`-row, `3`-column grid
of vats twice, recording sugar content (in g/L) from each run: `run_a = [[20,
18, 16], [22, 19, 17]]`, `run_b = [[1, 2, 1], [2, 1, 2]]`. Import `numpy` under
its conventional alias `np`. Assign `run_a` and `run_b` the arrays built from
those nested lists. Compute the combined reading at every position in the grid,

$$\text{combined} = \text{run\_a} + \text{run\_b}$$

applied to both arrays at once, with no explicit loop. Assign `combined` the
result and print it.

```starter
# your code here
```

```expected
[[21 20 17]
 [24 20 19]]
```

```solution
import numpy as np

run_a = np.array([[20, 18, 16], [22, 19, 17]])
run_b = np.array([[1, 2, 1], [2, 1, 2]])
combined = run_a + run_b
print(combined)
```

```learn_more
For more information on boolean arrays and indexing and
operations using array syntax in two-dimensional NumPy arrays,
see Sections 7.2.4 and 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
