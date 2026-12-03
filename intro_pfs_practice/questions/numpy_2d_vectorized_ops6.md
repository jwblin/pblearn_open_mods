---
id: intro_pfs_practice.numpy_2d_vectorized_ops6
type: code
title: Computing net snowpack change across a grid of stations
teaches: numpy_2d_vectorized_ops
requires: numpy_2d_arrays, numpy_1d_vectorized_ops
---
A snow hydrologist records snowpack depth (in cm) at `3` stations across `2`
months, before and after a melt event: `before = [[80, 65, 95], [40, 30, 50]]`,
`after = [[55, 48, 70], [25, 18, 32]]`. Import `numpy` under its conventional
alias `np`. Assign `before` and `after` the arrays built from those nested
lists. Compute the depth lost at every position,

$$\text{lost} = \text{before} - \text{after}$$

applied to both arrays at once, with no explicit loop. Assign `lost` the result
and print it.

```starter
# your code here
```

```expected
[[25 17 25]
 [15 12 18]]
```

```solution
import numpy as np

before = np.array([[80, 65, 95], [40, 30, 50]])
after = np.array([[55, 48, 70], [25, 18, 32]])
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
