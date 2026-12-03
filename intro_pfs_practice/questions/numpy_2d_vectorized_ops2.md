---
id: intro_pfs_practice.numpy_2d_vectorized_ops2
type: code
title: Computing weight loss across a drying-oven grid
teaches: numpy_2d_vectorized_ops
requires: numpy_2d_arrays, numpy_1d_vectorized_ops
---
A food scientist weighs `2` trays of samples arranged in a `2`-row, `2`-column
grid, before and after drying (in grams): `before = [[50.0, 48.0], [52.0,
49.0]]`, `after = [[42.0, 41.0], [44.0, 40.0]]`. Import `numpy` under its
conventional alias `np`. Assign `before` and `after` the arrays built from
those nested lists. Compute the weight lost at every position,

$$\text{lost} = \text{before} - \text{after}$$

applied to both arrays at once, with no explicit loop. Assign `lost` the result
and print it.

```starter
# your code here
```

```expected
[[8. 7.]
 [8. 9.]]
```

```solution
import numpy as np

before = np.array([[50.0, 48.0], [52.0, 49.0]])
after = np.array([[42.0, 41.0], [44.0, 40.0]])
lost = before - after
print(lost)
```

```learn_more
For more information on boolean arrays and indexing and
operations using array syntax in two-dimensional NumPy arrays,
see Sections 7.2.4 and 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
