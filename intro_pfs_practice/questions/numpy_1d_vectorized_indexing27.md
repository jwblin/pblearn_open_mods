---
id: intro_pfs_practice.numpy_1d_vectorized_indexing27
type: code
title: Printing the boolean array a comparison produces for turbidity
teaches: numpy_1d_vectorized_indexing
requires: numpy_1d_indexing, numpy_1d_vectorized_ops
---
An environmental scientist logs five turbidity readings (in NTU) from a
stream. Import `numpy` under its conventional alias `np`. Assign
`turbidity` the array `np.array([4, 12, 25, 8, 30])`. Assign `mask` the
result of `turbidity > 15` -- don't use it to filter anything yet. Print
`mask` itself, so you can see exactly what a comparison on a whole array
produces.

```starter
# your code here
```

```expected
[False False  True False  True]
```

```solution
import numpy as np

turbidity = np.array([4, 12, 25, 8, 30])
mask = turbidity > 15
print(mask)
```

```learn_more
For more information on boolean arrays and indexing using array
syntax, see Sections 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
