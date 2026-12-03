---
id: intro_pfs_practice.numpy_2d_indexing7
type: code
title: Selecting one site's full soil-pH profile
teaches: numpy_2d_indexing
requires: numpy_2d_arrays
---
An environmental scientist measures soil pH at `3` sites across `3`
depths, arranging readings one row per site and one column per depth:
`[[6.2, 6.5, 6.8], [5.5, 5.8, 6.0], [7.1, 7.0, 6.9]]`. Import `numpy`
under its conventional alias `np`. Assign `ph_profile` the array built
from that nested list, then print the full set of readings, across every
column, for the second row.

```starter
# your code here
```

```expected
[5.5 5.8 6. ]
```

```solution
import numpy as np

ph_profile = np.array([[6.2, 6.5, 6.8], [5.5, 5.8, 6.0], [7.1, 7.0, 6.9]])
print(ph_profile[1])
```

```learn_more
For more information on two-dimensional NumPy array indexing,
see Sections 7.2.1-7.2.3 and 7.2.5 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
