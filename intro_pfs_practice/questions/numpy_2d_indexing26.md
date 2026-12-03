---
id: intro_pfs_practice.numpy_2d_indexing26
type: code
title: Looping over every wellhead-pressure reading
teaches: numpy_2d_indexing
requires: numpy_2d_arrays, for_nested_loops
---
A petroleum engineer measures wellhead pressure (in psi) at `2` wells
across `3` checks each, arranging readings one row per well and one
column per check: `[[1200, 1180, 1220], [980, 1000, 960]]`. Import
`numpy` under its conventional alias `np`. Assign `wellhead_pressure`
the array built from that nested list. Using a nested for loop, print
every reading along with its row and column numbers, both starting at
`0`, in the form `row I col J : VALUE`.

```starter
# your code here
```

```expected
row 0 col 0 : 1200
row 0 col 1 : 1180
row 0 col 2 : 1220
row 1 col 0 : 980
row 1 col 1 : 1000
row 1 col 2 : 960
```

```solution
import numpy as np

wellhead_pressure = np.array([[1200, 1180, 1220], [980, 1000, 960]])
for i in range(len(wellhead_pressure)):
    for j in range(len(wellhead_pressure[i])):
        print("row", i, "col", j, ":", wellhead_pressure[i, j])
```

```learn_more
For more information on two-dimensional NumPy array indexing,
see Sections 7.2.1-7.2.3 and 7.2.5 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
