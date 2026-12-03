---
id: intro_pfs_practice.numpy_2d_indexing22
type: code
title: Looping over every circuit-board voltage reading
teaches: numpy_2d_indexing
requires: numpy_2d_arrays, for_nested_loops
---
An electronics lab measures voltage (in volts) across `2` circuit boards
and `3` test points each, arranging readings one row per board and one
column per test point: `[[3.3, 5.0, 3.3], [5.1, 3.2, 4.9]]`. Import
`numpy` under its conventional alias `np`. Assign `circuit_v` the array
built from that nested list. Using a nested for loop, print every
reading along with its row and column numbers, both starting at `0`, in
the form `row I col J : VALUE`.

```starter
# your code here
```

```expected
row 0 col 0 : 3.3
row 0 col 1 : 5.0
row 0 col 2 : 3.3
row 1 col 0 : 5.1
row 1 col 1 : 3.2
row 1 col 2 : 4.9
```

```solution
import numpy as np

circuit_v = np.array([[3.3, 5.0, 3.3], [5.1, 3.2, 4.9]])
for i in range(len(circuit_v)):
    for j in range(len(circuit_v[i])):
        print("row", i, "col", j, ":", circuit_v[i, j])
```

```learn_more
For more information on two-dimensional NumPy array indexing,
see Sections 7.2.1-7.2.3 and 7.2.5 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
