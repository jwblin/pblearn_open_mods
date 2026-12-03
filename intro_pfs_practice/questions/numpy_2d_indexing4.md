---
id: intro_pfs_practice.numpy_2d_indexing4
type: code
title: Accessing a single ore-grade assay reading
teaches: numpy_2d_indexing
requires: numpy_2d_arrays
---
A metallurgist assays ore grade (percent metal by mass) from `3` drill
cores across `3` depths each, arranging readings one row per core and
one column per depth: `[[1.2, 1.5, 1.1], [0.9, 1.0, 1.3], [1.6, 1.4,
1.2]]`. Import `numpy` under its conventional alias `np`. Assign
`ore_grade` the array built from that nested list, then print the
reading from the third row's third column.

```starter
# your code here
```

```expected
1.2
```

```solution
import numpy as np

ore_grade = np.array([[1.2, 1.5, 1.1], [0.9, 1.0, 1.3], [1.6, 1.4, 1.2]])
print(ore_grade[2, 2])
```

```learn_more
For more information on two-dimensional NumPy array indexing,
see Sections 7.2.1-7.2.3 and 7.2.5 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
