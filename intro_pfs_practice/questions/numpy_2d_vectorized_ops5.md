---
id: intro_pfs_practice.numpy_2d_vectorized_ops5
type: code
title: Computing fuel economy across a grid of test vehicles
teaches: numpy_2d_vectorized_ops
requires: numpy_2d_arrays, numpy_1d_vectorized_ops
---
An automotive engineer tests `2` vehicles across `2` drive cycles, recording
distance (in km): `[[100.0, 150.0], [120.0, 90.0]]`, and fuel used (in liters):
`[[10.0, 12.5], [8.0, 7.5]]`. Import `numpy` under its conventional alias `np`.
Assign `distance` and `fuel` the arrays built from those nested lists. Compute
the fuel economy at every position,

$$\text{economy} = \frac{\text{distance}}{\text{fuel}}$$

applied to both arrays at once, with no explicit loop. Assign `economy` the
result and print it.

```starter
# your code here
```

```expected
[[10. 12.]
 [15. 12.]]
```

```solution
import numpy as np

distance = np.array([[100.0, 150.0], [120.0, 90.0]])
fuel = np.array([[10.0, 12.5], [8.0, 7.5]])
economy = distance / fuel
print(economy)
```

```learn_more
For more information on boolean arrays and indexing and
operations using array syntax in two-dimensional NumPy arrays,
see Sections 7.2.4 and 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
