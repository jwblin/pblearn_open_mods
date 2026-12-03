---
id: intro_pfs_practice.numpy_2d_indexing27
type: code
title: Looping over every fuse rating in a panel grid
teaches: numpy_2d_indexing
requires: numpy_2d_arrays, for_nested_loops
---
An electrical inspector catalogs fuse ratings (in amps) arranged on a
`2`-row, `3`-column panel layout: `[[15, 20, 30], [40, 50, 60]]`. Import
`numpy` under its conventional alias `np`. Assign `fuse_rating` the
array built from that nested list. Using a nested for loop, print every
value in the grid, one per line, row by row.

```starter
# your code here
```

```expected
15
20
30
40
50
60
```

```solution
import numpy as np

fuse_rating = np.array([[15, 20, 30], [40, 50, 60]])
for i in range(len(fuse_rating)):
    for j in range(len(fuse_rating[i])):
        print(fuse_rating[i, j])
```

```learn_more
For more information on two-dimensional NumPy array indexing,
see Sections 7.2.1-7.2.3 and 7.2.5 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
