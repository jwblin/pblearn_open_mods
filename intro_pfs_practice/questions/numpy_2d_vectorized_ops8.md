---
id: intro_pfs_practice.numpy_2d_vectorized_ops8
type: code
title: Computing net elevation change across a survey grid
teaches: numpy_2d_vectorized_ops
requires: numpy_2d_arrays, numpy_1d_vectorized_ops
---
A surveyor records elevation (in meters) at `2` benchmark lines across `4`
points, in two separate years: `year1 = [[120, 125, 130, 128], [90, 92, 95,
93]]`, `year2 = [[119, 126, 129, 130], [91, 91, 96, 95]]`. Import `numpy` under
its conventional alias `np`. Assign `year1` and `year2` the arrays built from
those nested lists. Compute the elevation change at every position,

$$\text{change} = \text{year2} - \text{year1}$$

applied to both arrays at once, with no explicit loop. Assign `change` the
result and print it.

```starter
# your code here
```

```expected
[[-1  1 -1  2]
 [ 1 -1  1  2]]
```

```solution
import numpy as np

year1 = np.array([[120, 125, 130, 128], [90, 92, 95, 93]])
year2 = np.array([[119, 126, 129, 130], [91, 91, 96, 95]])
change = year2 - year1
print(change)
```

```learn_more
For more information on boolean arrays and indexing and
operations using array syntax in two-dimensional NumPy arrays,
see Sections 7.2.4 and 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
