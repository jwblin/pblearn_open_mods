---
id: intro_pfs_practice.numpy_2d_vectorized_ops3
type: code
title: Computing circuit power across a grid of test boards
teaches: numpy_2d_vectorized_ops
requires: numpy_2d_arrays, numpy_1d_vectorized_ops
---
An electrical engineer tests `2` circuit boards at `3` settings each, recording
voltage (in V): `[[10.0, 12.0, 14.0], [20.0, 22.0, 24.0]]`, and current (in A):
`[[2.0, 2.5, 3.0], [1.0, 1.2, 1.5]]`. Import `numpy` under its conventional
alias `np`. Assign `voltage` and `current` the arrays built from those nested
lists. Compute the power drawn at every position,

$$\text{power} = \text{voltage} \times \text{current}$$

applied to both arrays at once, with no explicit loop. Assign `power` the
result and print it.

```starter
# your code here
```

```expected
[[20.  30.  42. ]
 [20.  26.4 36. ]]
```

```solution
import numpy as np

voltage = np.array([[10.0, 12.0, 14.0], [20.0, 22.0, 24.0]])
current = np.array([[2.0, 2.5, 3.0], [1.0, 1.2, 1.5]])
power = voltage * current
print(power)
```

```learn_more
For more information on boolean arrays and indexing and
operations using array syntax in two-dimensional NumPy arrays,
see Sections 7.2.4 and 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
