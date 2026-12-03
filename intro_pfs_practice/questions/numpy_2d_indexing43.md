---
id: intro_pfs_practice.numpy_2d_indexing43
type: code
title: Classifying river-stage changes downstream with a loop
teaches: numpy_2d_indexing
requires: numpy_2d_arrays, for_nested_loops, conditionals
---
A hydrologist records river stage height (in cm) across `3` gauge points
on `2` flood events, arranging readings one row per event and one column
per gauge, in order downstream: `[[120, 128, 119], [95, 140, 100]]`.
Import `numpy` under its conventional alias `np`. Assign `river_stage`
the array built from that nested list. Using a nested for loop, compare
each column's reading to the one right after it, within the same row.
For each such pair, print `rising` if the value rose by more than `3`,
`falling` if it dropped by more than `3`, or `steady` otherwise.

```starter
# your code here
```

```expected
rising
falling
rising
falling
```

```solution
import numpy as np

river_stage = np.array([[120, 128, 119], [95, 140, 100]])
for i in range(len(river_stage)):
    for j in range(len(river_stage[i]) - 1):
        diff = river_stage[i, j + 1] - river_stage[i, j]
        if diff > 3:
            print("rising")
        elif diff < -3:
            print("falling")
        else:
            print("steady")
```

```learn_more
For more information on two-dimensional NumPy array indexing,
see Sections 7.2.1-7.2.3 and 7.2.5 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
