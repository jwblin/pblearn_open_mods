---
id: intro_pfs_practice.numpy_2d_indexing10
type: code
title: Selecting one patient's full antibody titer profile
teaches: numpy_2d_indexing
requires: numpy_2d_arrays
---
An immunologist titers antibody levels for `3` patients across `4` weeks
post-vaccination, arranging readings one row per patient and one column
per week: `[[10, 25, 40, 55], [8, 20, 35, 48], [12, 28, 45, 60]]`.
Import `numpy` under its conventional alias `np`. Assign `antibody` the
array built from that nested list, then print the full set of readings,
across every column, for the third row.

```starter
# your code here
```

```expected
[12 28 45 60]
```

```solution
import numpy as np

antibody = np.array([[10, 25, 40, 55], [8, 20, 35, 48], [12, 28, 45, 60]])
print(antibody[2])
```

```learn_more
For more information on two-dimensional NumPy array indexing,
see Sections 7.2.1-7.2.3 and 7.2.5 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
