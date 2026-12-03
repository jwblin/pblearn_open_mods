---
id: intro_pfs_practice.numpy_2d_indexing25
type: code
title: Looping over every crustal-density reading
teaches: numpy_2d_indexing
requires: numpy_2d_arrays, for_nested_loops
---
A geophysicist measures crustal density (in g/cm^3) at `2` boreholes
across `3` depths each, arranging readings one row per borehole and one
column per depth: `[[2.6, 2.7, 2.8], [2.5, 2.65, 2.75]]`. Import `numpy`
under its conventional alias `np`. Assign `crust_density` the array
built from that nested list. Using a nested for loop, print every
reading along with its row and column numbers, both starting at `0`, in
the form `row I col J : VALUE`.

```starter
# your code here
```

```expected
row 0 col 0 : 2.6
row 0 col 1 : 2.7
row 0 col 2 : 2.8
row 1 col 0 : 2.5
row 1 col 1 : 2.65
row 1 col 2 : 2.75
```

```solution
import numpy as np

crust_density = np.array([[2.6, 2.7, 2.8], [2.5, 2.65, 2.75]])
for i in range(len(crust_density)):
    for j in range(len(crust_density[i])):
        print("row", i, "col", j, ":", crust_density[i, j])
```

```learn_more
For more information on two-dimensional NumPy array indexing,
see Sections 7.2.1-7.2.3 and 7.2.5 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
