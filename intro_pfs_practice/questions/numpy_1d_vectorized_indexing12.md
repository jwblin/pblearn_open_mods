---
id: intro_pfs_practice.numpy_1d_vectorized_indexing12
type: code
title: Counting dry wells in a hydrology survey
teaches: numpy_1d_vectorized_indexing
requires: numpy_1d_indexing, numpy_1d_vectorized_ops
---
A hydrologist records the water-table depth (in meters below the
surface) at `6` monitoring wells: `[3.2, 9.8, 2.5, 11.0, 4.1, 8.5]`.
Import `numpy` under its conventional alias `np`. Assign
`depth_to_water` the array built from that list, then print how many
wells are deeper than `8.0` meters, considered at risk of running dry,
with no explicit loop.

```starter
# your code here
```

```expected
3
```

```solution
import numpy as np

depth_to_water = np.array([3.2, 9.8, 2.5, 11.0, 4.1, 8.5])
print((depth_to_water > 8.0).sum())
```

```learn_more
For more information on boolean arrays and indexing using array
syntax, see Sections 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
