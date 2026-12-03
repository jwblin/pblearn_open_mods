---
id: intro_pfs_practice.numpy_2d_indexing41
type: code
title: Totaling each production line's weekly defects with a loop
teaches: numpy_2d_indexing
requires: numpy_2d_arrays, for_nested_loops
---
A quality engineer records weekly defect counts across `3` weeks for `3`
production lines, arranging counts one row per week and one column per
line: `[[5, 9, 7], [6, 8, 6], [4, 10, 8]]`. Import `numpy` under its
conventional alias `np`. Assign `defect_grid` the array built from that
nested list. Using a nested for loop, print the total for each column,
added up across every row, one total per line, in column order.

```starter
# your code here
```

```expected
15
27
21
```

```solution
import numpy as np

defect_grid = np.array([[5, 9, 7], [6, 8, 6], [4, 10, 8]])
for j in range(len(defect_grid[0])):
    column_total = 0
    for i in range(len(defect_grid)):
        column_total += defect_grid[i, j]
    print(column_total)
```

```learn_more
For more information on two-dimensional NumPy array indexing,
see Sections 7.2.1-7.2.3 and 7.2.5 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
