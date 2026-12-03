---
id: intro_pfs_practice.numpy_2d_indexing40
type: code
title: Totaling each field's weekly harvest with a loop
teaches: numpy_2d_indexing
requires: numpy_2d_arrays, for_nested_loops
---
An agronomist records weekly harvest weight (in kg) across `3` weeks for
`3` fields, arranging weights one row per week and one column per field:
`[[10, 20, 15], [12, 18, 14], [11, 19, 16]]`. Import `numpy` under its
conventional alias `np`. Assign `harvest_grid` the array built from that
nested list. Using a nested for loop, print the total for each column,
added up across every row, one total per line, in column order.

```starter
# your code here
```

```expected
33
57
45
```

```solution
import numpy as np

harvest_grid = np.array([[10, 20, 15], [12, 18, 14], [11, 19, 16]])
for j in range(len(harvest_grid[0])):
    column_total = 0
    for i in range(len(harvest_grid)):
        column_total += harvest_grid[i, j]
    print(column_total)
```

```learn_more
For more information on two-dimensional NumPy array indexing,
see Sections 7.2.1-7.2.3 and 7.2.5 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
