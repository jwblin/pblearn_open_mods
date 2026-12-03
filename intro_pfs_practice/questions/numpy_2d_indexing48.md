---
id: intro_pfs_practice.numpy_2d_indexing48
type: mc
title: Predicting the shape printed by a nested loop over a grid
teaches: numpy_2d_indexing
requires: numpy_2d_arrays
choices:
  - 6
  - 2
  - 3
  - 5
answer: a
---
Without running any code, what does the following program print?

```
import numpy as np

grid = np.array([[1, 2], [3, 4], [5, 6]])
count = 0
for i in range(len(grid)):
    for j in range(len(grid[i])):
        count += 1
print(count)
```

```learn_more
For more information on two-dimensional NumPy array indexing,
see Sections 7.2.1-7.2.3 and 7.2.5 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
