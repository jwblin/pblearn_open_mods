---
id: intro_pfs_practice.numpy_2d_indexing14
type: code
title: Selecting one batch's yield across all reactors
teaches: numpy_2d_indexing
requires: numpy_2d_arrays
---
A chemical engineer tracks reaction yield (percent) from `3` reactors
across `5` batches, arranging readings one row per reactor and one
column per batch: `[[70, 72, 68, 74, 71], [65, 66, 64, 67, 63], [80, 82,
79, 83, 81]]`. Import `numpy` under its conventional alias `np`. Assign
`yield_curve` the array built from that nested list, then print the
reading from every row at the fifth column.

```starter
# your code here
```

```expected
[71 63 81]
```

```solution
import numpy as np

yield_curve = np.array([[70, 72, 68, 74, 71], [65, 66, 64, 67, 63], [80, 82, 79, 83, 81]])
print(yield_curve[:, 4])
```

```learn_more
For more information on two-dimensional NumPy array indexing,
see Sections 7.2.1-7.2.3 and 7.2.5 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
