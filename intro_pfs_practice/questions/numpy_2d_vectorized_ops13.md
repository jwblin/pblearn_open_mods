---
id: intro_pfs_practice.numpy_2d_vectorized_ops13
type: code
title: Converting a grid of warehouse weights to kilograms
teaches: numpy_2d_vectorized_ops
requires: numpy_2d_arrays, numpy_1d_vectorized_ops
---
A logistics manager records pallet weights (in pounds) at `3` loading docks
across `2` shipments, arranged one row per dock and one column per shipment:
`[[220, 180], [300, 260], [160, 200]]`. Import `numpy` under its conventional
alias `np`. Assign `pounds` the array built from that nested list. Convert
every weight in the grid to kilograms,

$$\text{kg} = \text{pounds} \times 0.5$$

applied to the whole grid at once, with no explicit loop. Assign `kg` the
result and print it.

```starter
# your code here
```

```expected
[[110.  90.]
 [150. 130.]
 [ 80. 100.]]
```

```solution
import numpy as np

pounds = np.array([[220, 180], [300, 260], [160, 200]])
kg = pounds * 0.5
print(kg)
```

```learn_more
For more information on boolean arrays and indexing and
operations using array syntax in two-dimensional NumPy arrays,
see Sections 7.2.4 and 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
