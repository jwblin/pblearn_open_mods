---
id: intro_pfs_practice.numpy_2d_indexing33
type: code
title: Finding the highest radon reading in a grid with a loop
teaches: numpy_2d_indexing
requires: numpy_2d_arrays, for_nested_loops
---
An environmental scientist records radon concentration (in pCi/L) from
`3` basements, each measured at `2` points: `[[2.1, 3.5], [1.8, 4.1],
[2.0, 2.4]]`. Import `numpy` under its conventional alias `np`. Assign
`radon_grid` the array built from that nested list. Using a nested for
loop, find the single highest reading anywhere in the grid and print it.

```starter
# your code here
```

```expected
4.1
```

```solution
import numpy as np

radon_grid = np.array([[2.1, 3.5], [1.8, 4.1], [2.0, 2.4]])
highest = radon_grid[0, 0]
for i in range(len(radon_grid)):
    for j in range(len(radon_grid[i])):
        if radon_grid[i, j] > highest:
            highest = radon_grid[i, j]
print(highest)
```

```learn_more
For more information on two-dimensional NumPy array indexing,
see Sections 7.2.1-7.2.3 and 7.2.5 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
