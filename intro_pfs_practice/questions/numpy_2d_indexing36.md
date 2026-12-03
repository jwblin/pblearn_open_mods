---
id: intro_pfs_practice.numpy_2d_indexing36
type: code
title: Counting noisy factory readings above a threshold with a loop
teaches: numpy_2d_indexing
requires: numpy_2d_arrays, for_nested_loops, conditionals
---
An acoustics engineer records factory noise (in decibels above baseline)
from `3` floor zones, each checked at `3` times of day: `[[5, 12, 3],
[15, 6, 9], [4, 14, 7]]`. Import `numpy` under its conventional alias
`np`. Assign `noise_grid` the array built from that nested list. Using a
nested for loop, count how many readings in the grid are above `10`, and
print that count.

```starter
# your code here
```

```expected
3
```

```solution
import numpy as np

noise_grid = np.array([[5, 12, 3], [15, 6, 9], [4, 14, 7]])
count = 0
for i in range(len(noise_grid)):
    for j in range(len(noise_grid[i])):
        if noise_grid[i, j] > 10:
            count += 1
print(count)
```

```learn_more
For more information on two-dimensional NumPy array indexing,
see Sections 7.2.1-7.2.3 and 7.2.5 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
