---
id: intro_pfs_practice.numpy_2d_indexing34
type: code
title: Finding the highest launch-acceleration reading in a grid with a loop
teaches: numpy_2d_indexing
requires: numpy_2d_arrays, for_nested_loops
---
An aerospace engineer records launch acceleration (in g) from `3` test
flights, each measured at `2` points: `[[3.2, 4.5], [2.8, 5.1], [3.0,
3.4]]`. Import `numpy` under its conventional alias `np`. Assign
`launch_accel` the array built from that nested list. Using a nested for
loop, find the single highest reading anywhere in the grid and print it.

```starter
# your code here
```

```expected
5.1
```

```solution
import numpy as np

launch_accel = np.array([[3.2, 4.5], [2.8, 5.1], [3.0, 3.4]])
highest = launch_accel[0, 0]
for i in range(len(launch_accel)):
    for j in range(len(launch_accel[i])):
        if launch_accel[i, j] > highest:
            highest = launch_accel[i, j]
print(highest)
```

```learn_more
For more information on two-dimensional NumPy array indexing,
see Sections 7.2.1-7.2.3 and 7.2.5 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
