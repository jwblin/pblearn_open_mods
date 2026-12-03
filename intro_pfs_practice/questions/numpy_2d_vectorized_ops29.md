---
id: intro_pfs_practice.numpy_2d_vectorized_ops29
type: code
title: Applying a per-reagent dilution factor to every sample
teaches: numpy_2d_vectorized_ops
requires: numpy_2d_arrays, numpy_1d_vectorized_ops
---
A chemist records stock concentrations (in mol/L) for `2` samples across `3`
reagents, arranged one row per sample and one column per reagent: `[[8.0, 6.0,
4.0], [10.0, 9.0, 5.0]]`. Each reagent has its own fixed dilution factor,
applied to every sample the same way: `[2.0, 3.0, 4.0]`. Import `numpy` under
its conventional alias `np`. Assign `stock` the array built from the grid, and
`dilution` the array built from the factor list. Divide each reagent's own
column by its dilution factor, in every sample, with no explicit loop. Assign
`diluted` the result and print it.

```starter
# your code here
```

```expected
[[4.   2.   1.  ]
 [5.   3.   1.25]]
```

```solution
import numpy as np

stock = np.array([[8.0, 6.0, 4.0], [10.0, 9.0, 5.0]])
dilution = np.array([2.0, 3.0, 4.0])
diluted = stock / dilution
print(diluted)
```

```learn_more
For more information on boolean arrays and indexing and
operations using array syntax in two-dimensional NumPy arrays,
see Sections 7.2.4 and 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
