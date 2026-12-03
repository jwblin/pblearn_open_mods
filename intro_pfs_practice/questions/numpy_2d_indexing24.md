---
id: intro_pfs_practice.numpy_2d_indexing24
type: code
title: Looping over every runway-friction reading
teaches: numpy_2d_indexing
requires: numpy_2d_arrays, for_nested_loops
---
An aerospace engineer measures runway friction coefficients at `2`
airfields across `3` runway segments each, arranging readings one row
per airfield and one column per segment: `[[0.65, 0.6, 0.7], [0.58,
0.62, 0.55]]`. Import `numpy` under its conventional alias `np`. Assign
`runway_friction` the array built from that nested list. Using a nested
for loop, print every reading along with its row and column numbers,
both starting at `0`, in the form `row I col J : VALUE`.

```starter
# your code here
```

```expected
row 0 col 0 : 0.65
row 0 col 1 : 0.6
row 0 col 2 : 0.7
row 1 col 0 : 0.58
row 1 col 1 : 0.62
row 1 col 2 : 0.55
```

```solution
import numpy as np

runway_friction = np.array([[0.65, 0.6, 0.7], [0.58, 0.62, 0.55]])
for i in range(len(runway_friction)):
    for j in range(len(runway_friction[i])):
        print("row", i, "col", j, ":", runway_friction[i, j])
```

```learn_more
For more information on two-dimensional NumPy array indexing,
see Sections 7.2.1-7.2.3 and 7.2.5 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
