---
id: intro_pfs_practice.numpy_2d_indexing2
type: code
title: Accessing a single satellite altitude reading
teaches: numpy_2d_indexing
requires: numpy_2d_arrays
---
An astronomer tracks `3` satellites' altitude (in km) across `3`
observation passes, arranging readings one row per satellite and one
column per pass: `[[550, 560, 545], [780, 775, 790], [410, 420, 405]]`.
Import `numpy` under its conventional alias `np`. Assign `orbit` the
array built from that nested list, then print the reading from the third
row's first column.

```starter
# your code here
```

```expected
410
```

```solution
import numpy as np

orbit = np.array([[550, 560, 545], [780, 775, 790], [410, 420, 405]])
print(orbit[2, 0])
```

```learn_more
For more information on two-dimensional NumPy array indexing,
see Sections 7.2.1-7.2.3 and 7.2.5 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
