---
id: intro_pfs_practice.numpy_2d_indexing38
type: code
title: Totaling each bus route's weekly ridership with a loop
teaches: numpy_2d_indexing
requires: numpy_2d_arrays, for_nested_loops
---
A transportation planner records daily ridership (in thousands) for `3`
bus routes across `3` days each, arranging counts one row per route and
one column per day: `[[2, 4, 6], [1, 3, 5], [3, 3, 3]]`. Import `numpy`
under its conventional alias `np`. Assign `fare_grid` the array built
from that nested list. Using a nested for loop, print the total for each
row, one total per line, in row order.

```starter
# your code here
```

```expected
12
9
9
```

```solution
import numpy as np

fare_grid = np.array([[2, 4, 6], [1, 3, 5], [3, 3, 3]])
for i in range(len(fare_grid)):
    row_total = 0
    for j in range(len(fare_grid[i])):
        row_total += fare_grid[i, j]
    print(row_total)
```

```learn_more
For more information on two-dimensional NumPy array indexing,
see Sections 7.2.1-7.2.3 and 7.2.5 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
