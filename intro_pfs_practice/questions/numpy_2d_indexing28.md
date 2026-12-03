---
id: intro_pfs_practice.numpy_2d_indexing28
type: code
title: Looping over every seed count in a plot grid
teaches: numpy_2d_indexing
requires: numpy_2d_arrays, for_nested_loops
---
An agronomist catalogs seed counts per pod arranged on a `2`-row,
`3`-column plot layout: `[[8, 10, 12], [9, 11, 7]]`. Import `numpy`
under its conventional alias `np`. Assign `seed_count` the array built
from that nested list. Using a nested for loop, print every value in the
grid, one per line, row by row.

```starter
# your code here
```

```expected
8
10
12
9
11
7
```

```solution
import numpy as np

seed_count = np.array([[8, 10, 12], [9, 11, 7]])
for i in range(len(seed_count)):
    for j in range(len(seed_count[i])):
        print(seed_count[i, j])
```

```learn_more
For more information on two-dimensional NumPy array indexing,
see Sections 7.2.1-7.2.3 and 7.2.5 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
