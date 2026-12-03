---
id: intro_pfs_practice.numpy_2d_indexing9
type: code
title: Selecting one blade's full vibration profile
teaches: numpy_2d_indexing
requires: numpy_2d_arrays
---
A mechanical engineer measures vibration amplitude (in mm) from `3`
turbine blades across `3` RPM settings, arranging readings one row per
blade and one column per setting: `[[0.8, 1.1, 1.5], [0.6, 0.9, 1.2],
[1.0, 1.3, 1.8]]`. Import `numpy` under its conventional alias `np`.
Assign `vibration` the array built from that nested list, then print the
full set of readings, across every column, for the first row.

```starter
# your code here
```

```expected
[0.8 1.1 1.5]
```

```solution
import numpy as np

vibration = np.array([[0.8, 1.1, 1.5], [0.6, 0.9, 1.2], [1.0, 1.3, 1.8]])
print(vibration[0])
```

```learn_more
For more information on two-dimensional NumPy array indexing,
see Sections 7.2.1-7.2.3 and 7.2.5 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
