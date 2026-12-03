---
id: intro_pfs_practice.numpy_2d_indexing19
type: code
title: Selecting a sub-grid of antenna-gain readings
teaches: numpy_2d_indexing
requires: numpy_2d_arrays
---
An electrical engineer measures antenna gain (in dB) across `4`
frequencies and `4` elevation angles, arranging readings one row per
frequency and one column per angle: `[[5.1, 6.4, 5.8, 4.9], [6.0, 6.6,
6.1, 5.2], [4.8, 5.0, 5.4, 4.5], [5.6, 6.2, 5.9, 5.0]]`. Import `numpy`
under its conventional alias `np`. Assign `antenna_gain` the array built
from that nested list, then print just the middle rows' readings from
the middle columns.

```starter
# your code here
```

```expected
[[6.6 6.1]
 [5.  5.4]]
```

```solution
import numpy as np

antenna_gain = np.array([[5.1, 6.4, 5.8, 4.9], [6.0, 6.6, 6.1, 5.2], [4.8, 5.0, 5.4, 4.5], [5.6, 6.2, 5.9, 5.0]])
print(antenna_gain[1:3, 1:3])
```

```learn_more
For more information on two-dimensional NumPy array indexing,
see Sections 7.2.1-7.2.3 and 7.2.5 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
