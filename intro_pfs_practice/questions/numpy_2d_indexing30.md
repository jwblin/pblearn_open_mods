---
id: intro_pfs_practice.numpy_2d_indexing30
type: code
title: Totaling every reading in a payload grid with a loop
teaches: numpy_2d_indexing
requires: numpy_2d_arrays, for_nested_loops
---
An aerospace engineer records payload mass (in kg) from `3` cargo bays,
each holding `2` crates: `[[120, 95], [110, 130], [105, 115]]`. Import
`numpy` under its conventional alias `np`. Assign `payload_grid` the
array built from that nested list. Using a nested for loop, add up every
reading in the grid and print the total.

```starter
# your code here
```

```expected
675
```

```solution
import numpy as np

payload_grid = np.array([[120, 95], [110, 130], [105, 115]])
total = 0
for i in range(len(payload_grid)):
    for j in range(len(payload_grid[i])):
        total += payload_grid[i, j]
print(total)
```

```learn_more
For more information on two-dimensional NumPy array indexing,
see Sections 7.2.1-7.2.3 and 7.2.5 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
