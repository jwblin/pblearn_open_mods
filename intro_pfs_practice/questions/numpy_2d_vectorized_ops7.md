---
id: intro_pfs_practice.numpy_2d_vectorized_ops7
type: code
title: Computing total rent owed across a grid of tenants
teaches: numpy_2d_vectorized_ops
requires: numpy_2d_arrays, numpy_1d_vectorized_ops
---
A property manager tracks `2` buildings' unit counts across `3` floors,
recording units per floor: `[[4, 4, 3], [5, 5, 4]]`, and the rent per unit on
each floor (in $): `[[900, 950, 1000], [850, 900, 950]]`. Import `numpy` under
its conventional alias `np`. Assign `units` and `rent` the arrays built from
those nested lists. Compute the total rent collected at every position,

$$\text{total} = \text{units} \times \text{rent}$$

applied to both arrays at once, with no explicit loop. Assign `total` the
result and print it.

```starter
# your code here
```

```expected
[[3600 3800 3000]
 [4250 4500 3800]]
```

```solution
import numpy as np

units = np.array([[4, 4, 3], [5, 5, 4]])
rent = np.array([[900, 950, 1000], [850, 900, 950]])
total = units * rent
print(total)
```

```learn_more
For more information on boolean arrays and indexing and
operations using array syntax in two-dimensional NumPy arrays,
see Sections 7.2.4 and 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
