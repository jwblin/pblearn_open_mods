---
id: intro_pfs_practice.numpy_1d_indexing13
type: code
title: Selecting wind-turbine output from a point onward
teaches: numpy_1d_indexing
requires: numpy_1d_arrays
---
A wind-farm operator records `6` hours of turbine output (in kW): `[80.0, 95.0,
110.0, 105.0, 90.0, 85.0]`. Import `numpy` under its conventional alias `np`.
Assign `output` the array built from that list, then print the output from the
fourth hour onward, through the end of the record.

```starter
# your code here
```

```expected
[105.  90.  85.]
```

```solution
import numpy as np

output = np.array([80.0, 95.0, 110.0, 105.0, 90.0, 85.0])
print(output[3:])
```

```learn_more
For more information on accessing elements in NumPy arrays, see
Sections 5.2.6, 6.2.1, and 6.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
