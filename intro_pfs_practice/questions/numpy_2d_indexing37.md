---
id: intro_pfs_practice.numpy_2d_indexing37
type: code
title: Counting out-of-spec slump readings above a threshold with a loop
teaches: numpy_2d_indexing
requires: numpy_2d_arrays, for_nested_loops, conditionals
---
A civil engineer records concrete slump test results (in cm) from `3`
batches, each sampled `3` times: `[[9, 14, 7], [16, 10, 12], [8, 15,
11]]`. Import `numpy` under its conventional alias `np`. Assign
`slump_grid` the array built from that nested list. Using a nested for
loop, count how many readings in the grid are above `12`, and print that
count.

```starter
# your code here
```

```expected
3
```

```solution
import numpy as np

slump_grid = np.array([[9, 14, 7], [16, 10, 12], [8, 15, 11]])
count = 0
for i in range(len(slump_grid)):
    for j in range(len(slump_grid[i])):
        if slump_grid[i, j] > 12:
            count += 1
print(count)
```

```learn_more
For more information on two-dimensional NumPy array indexing,
see Sections 7.2.1-7.2.3 and 7.2.5 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
