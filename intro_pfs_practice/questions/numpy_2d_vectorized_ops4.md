---
id: intro_pfs_practice.numpy_2d_vectorized_ops4
type: code
title: Computing error across a grid of gene-expression trials
teaches: numpy_2d_vectorized_ops
requires: numpy_2d_arrays, numpy_1d_vectorized_ops
---
A geneticist runs `2` expression assays across `3` genes, recording the
expected level: `[[10.0, 20.0, 30.0], [15.0, 25.0, 35.0]]`, and the measured
level: `[[9.0, 22.0, 28.0], [16.0, 23.0, 38.0]]`. Import `numpy` under its
conventional alias `np`. Assign `expected` and `measured` the arrays built from
those nested lists. Compute the error at every position,

$$\text{error} = \text{measured} - \text{expected}$$

applied to both arrays at once, with no explicit loop. Assign `error` the
result and print it.

```starter
# your code here
```

```expected
[[-1.  2. -2.]
 [ 1. -2.  3.]]
```

```solution
import numpy as np

expected = np.array([[10.0, 20.0, 30.0], [15.0, 25.0, 35.0]])
measured = np.array([[9.0, 22.0, 28.0], [16.0, 23.0, 38.0]])
error = measured - expected
print(error)
```

```learn_more
For more information on boolean arrays and indexing and
operations using array syntax in two-dimensional NumPy arrays,
see Sections 7.2.4 and 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
