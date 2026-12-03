---
id: intro_pfs_practice.numpy_2d_indexing32
type: code
title: Finding the highest coolant-temperature reading in a grid with a loop
teaches: numpy_2d_indexing
requires: numpy_2d_arrays, for_nested_loops
---
A mechanical engineer records coolant temperature (in Celsius) from `3`
test runs, each measured at `2` points: `[[85.2, 88.5], [83.8, 90.1],
[86.0, 84.4]]`. Import `numpy` under its conventional alias `np`. Assign
`coolant_temp` the array built from that nested list. Using a nested for
loop, find the single highest reading anywhere in the grid and print it.

```starter
# your code here
```

```expected
90.1
```

```solution
import numpy as np

coolant_temp = np.array([[85.2, 88.5], [83.8, 90.1], [86.0, 84.4]])
highest = coolant_temp[0, 0]
for i in range(len(coolant_temp)):
    for j in range(len(coolant_temp[i])):
        if coolant_temp[i, j] > highest:
            highest = coolant_temp[i, j]
print(highest)
```

```learn_more
For more information on two-dimensional NumPy array indexing,
see Sections 7.2.1-7.2.3 and 7.2.5 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
