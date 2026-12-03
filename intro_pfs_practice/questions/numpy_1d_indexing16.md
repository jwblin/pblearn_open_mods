---
id: intro_pfs_practice.numpy_1d_indexing16
type: code
title: Selecting cave-survey readings up to a point
teaches: numpy_1d_indexing
requires: numpy_1d_arrays
---
A speleologist records `6` passage-width measurements (in meters) along a cave
survey line: `[1.5, 2.0, 1.8, 2.5, 3.0, 2.2]`. Import `numpy` under its
conventional alias `np`. Assign `widths` the array built from that list, then
print just the first `4` measurements, up to (but not including) the fifth.

```starter
# your code here
```

```expected
[1.5 2.  1.8 2.5]
```

```solution
import numpy as np

widths = np.array([1.5, 2.0, 1.8, 2.5, 3.0, 2.2])
print(widths[:4])
```

```learn_more
For more information on accessing elements in NumPy arrays, see
Sections 5.2.6, 6.2.1, and 6.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
