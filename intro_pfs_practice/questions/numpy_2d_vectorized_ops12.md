---
id: intro_pfs_practice.numpy_2d_vectorized_ops12
type: code
title: Converting a grid of greenhouse gas amounts to percent
teaches: numpy_2d_vectorized_ops
requires: numpy_2d_arrays, numpy_1d_vectorized_ops
---
An environmental scientist records a trace-gas fraction at `2` monitoring
stations across `2` days, arranged one row per station and one column per day:
`[[0.004, 0.0045], [0.003, 0.0035]]`. Import `numpy` under its conventional
alias `np`. Assign `fraction` the array built from that nested list. Convert
every value in the grid to a percentage,

$$\text{percent} = \text{fraction} \times 100$$

applied to the whole grid at once, with no explicit loop. Assign `percent` the
result and print it.

```starter
# your code here
```

```expected
[[0.4  0.45]
 [0.3  0.35]]
```

```solution
import numpy as np

fraction = np.array([[0.004, 0.0045], [0.003, 0.0035]])
percent = fraction * 100
print(percent)
```

```learn_more
For more information on boolean arrays and indexing and
operations using array syntax in two-dimensional NumPy arrays,
see Sections 7.2.4 and 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
