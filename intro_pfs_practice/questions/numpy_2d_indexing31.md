---
id: intro_pfs_practice.numpy_2d_indexing31
type: code
title: Totaling every reading in a nutrient-concentration grid with a loop
teaches: numpy_2d_indexing
requires: numpy_2d_arrays, for_nested_loops
---
A hydroponics researcher records nutrient concentration (in ppm) from
`3` grow trays, each sampled at `2` points: `[[210, 195], [230, 205],
[220, 198]]`. Import `numpy` under its conventional alias `np`. Assign
`nutrient_grid` the array built from that nested list. Using a nested
for loop, add up every reading in the grid and print the total.

```starter
# your code here
```

```expected
1258
```

```solution
import numpy as np

nutrient_grid = np.array([[210, 195], [230, 205], [220, 198]])
total = 0
for i in range(len(nutrient_grid)):
    for j in range(len(nutrient_grid[i])):
        total += nutrient_grid[i, j]
print(total)
```

```learn_more
For more information on two-dimensional NumPy array indexing,
see Sections 7.2.1-7.2.3 and 7.2.5 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
