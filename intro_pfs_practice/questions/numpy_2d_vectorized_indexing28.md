---
id: intro_pfs_practice.numpy_2d_vectorized_indexing28
type: code
title: Printing the boolean array from a turbidity-grid comparison
teaches: numpy_2d_vectorized_indexing
requires: numpy_2d_indexing, numpy_2d_vectorized_ops
---
An environmental scientist logs turbidity readings (in NTU) at `4`
points arranged in a `2`-row, `2`-column stream grid: `[[4, 12], [25,
8]]`. Import `numpy` under its conventional alias `np`. Assign
`turbidity` the array built from that nested list. Assign `mask` the
result of `turbidity > 15` -- don't use it to filter anything yet. Print
`mask` itself, so you can see exactly what a comparison on a whole 2-D
array produces.

```starter
# your code here
```

```expected
[[False False]
 [ True False]]
```

```solution
import numpy as np

turbidity = np.array([[4, 12], [25, 8]])
mask = turbidity > 15
print(mask)
```

```learn_more
For more information on boolean arrays and indexing and
operations using array syntax in two-dimensional NumPy arrays,
see Sections 7.2.4 and 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
