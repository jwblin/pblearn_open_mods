---
id: intro_pfs_practice.numpy_1d_indexing3
type: code
title: Accessing a single mining-site ore grade
teaches: numpy_1d_indexing
requires: numpy_1d_arrays
---
A mining engineer records ore grade (in g/ton) at `5` boreholes: `[2.1, 4.5,
3.0, 6.2, 1.8]`. Import `numpy` under its conventional alias `np`. Assign
`grades` the array built from that list, then print the second borehole's
grade.

```starter
# your code here
```

```expected
4.5
```

```solution
import numpy as np

grades = np.array([2.1, 4.5, 3.0, 6.2, 1.8])
print(grades[1])
```

```learn_more
For more information on accessing elements in NumPy arrays, see
Sections 5.2.6, 6.2.1, and 6.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
