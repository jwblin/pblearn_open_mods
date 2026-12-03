---
id: intro_pfs_practice.numpy_1d_indexing17
type: code
title: Looping over every satellite signal-strength reading
teaches: numpy_1d_indexing
requires: numpy_1d_arrays, for_loops_basic
---
A ground station records `5` satellite signal-strength readings (in dB): `[-80,
-75, -90, -82, -78]`. Import `numpy` under its conventional alias `np`. Assign
`signal` the array built from that list. Using a for loop, print each reading
on its own line, in order.

```starter
# your code here
```

```expected
-80
-75
-90
-82
-78
```

```solution
import numpy as np

signal = np.array([-80, -75, -90, -82, -78])
for i in range(len(signal)):
    print(signal[i])
```

```learn_more
For more information on accessing elements in NumPy arrays, see
Sections 5.2.6, 6.2.1, and 6.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
