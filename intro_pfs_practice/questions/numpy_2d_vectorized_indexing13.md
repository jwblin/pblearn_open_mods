---
id: intro_pfs_practice.numpy_2d_vectorized_indexing13
type: code
title: Counting at-risk wells in a water-table depth grid
teaches: numpy_2d_vectorized_indexing
requires: numpy_2d_indexing, numpy_2d_vectorized_ops
---
A hydrologist records water-table depth (in meters below the surface) at
`9` monitoring wells arranged in a `3`-row, `3`-column grid: `[[3.2,
9.8, 2.5], [11.0, 4.1, 8.5], [10.2, 3.8, 9.0]]`. Import `numpy` under
its conventional alias `np`. Assign `depth_to_water` the array built
from that nested list, then print how many entries are above `8.0`, with
no explicit loop.

```starter
# your code here
```

```expected
5
```

```solution
import numpy as np

depth_to_water = np.array([[3.2, 9.8, 2.5], [11.0, 4.1, 8.5], [10.2, 3.8, 9.0]])
print((depth_to_water > 8.0).sum())
```

```learn_more
For more information on boolean arrays and indexing and
operations using array syntax in two-dimensional NumPy arrays,
see Sections 7.2.4 and 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
