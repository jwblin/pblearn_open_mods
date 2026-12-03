---
id: intro_pfs_practice.numpy_1d_arrays2
type: code
title: Recording seismic P-wave arrival times
teaches: numpy_1d_arrays
requires: lists, modules_imports, functions_basic
---
A seismograph network records the arrival time of a P-wave (in seconds after
the trigger) at `4` stations: `[3.2, 5.6, 4.1, 6.8]`. Import `numpy` under its
conventional alias `np`. Assign `arrivals` the array built from that list, then
print `arrivals`.

```starter
# your code here
```

```expected
[3.2 5.6 4.1 6.8]
```

```solution
import numpy as np

arrivals = np.array([3.2, 5.6, 4.1, 6.8])
print(arrivals)
```

```learn_more
For more information on basic NumPy arrays, see Sections 5.2.6,
6.2.1-6.2.3, and 9.2.2 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
