---
id: intro_pfs_practice.numpy_2d_vectorized_ops11
type: code
title: Converting a grid of volcanic plume heights to kilometers
teaches: numpy_2d_vectorized_ops
requires: numpy_2d_arrays, numpy_1d_vectorized_ops
---
A volcanologist records plume height (in meters) at `2` vents across `3`
eruption events, arranged one row per vent and one column per event: `[[2000,
3500, 1200], [800, 1500, 2600]]`. Import `numpy` under its conventional alias
`np`. Assign `heights_m` the array built from that nested list. Convert every
height in the grid to kilometers,

$$\text{height\_km} = \frac{\text{height\_m}}{1000}$$

applied to the whole grid at once, with no explicit loop. Assign `heights_km`
the result and print it.

```starter
# your code here
```

```expected
[[2.  3.5 1.2]
 [0.8 1.5 2.6]]
```

```solution
import numpy as np

heights_m = np.array([[2000, 3500, 1200], [800, 1500, 2600]])
heights_km = heights_m / 1000
print(heights_km)
```

```learn_more
For more information on boolean arrays and indexing and
operations using array syntax in two-dimensional NumPy arrays,
see Sections 7.2.4 and 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
