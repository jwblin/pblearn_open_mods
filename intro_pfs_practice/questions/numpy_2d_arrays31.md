---
id: intro_pfs_practice.numpy_2d_arrays31
type: code
title: Recording reactor coolant flows from a tuple of tuples
teaches: numpy_2d_arrays
requires: numpy_1d_arrays
---
A nuclear engineer records coolant flow rates (in L/s) from `2` loops, each
measured at `3` checkpoints, recorded as the tuple of tuples `((40.0, 42.0,
41.0), (38.0, 37.0, 39.0))`. Import `numpy` under its conventional alias `np`.
Assign `flow_rates` the array built from that data, then print `flow_rates`.

```starter
# your code here
```

```expected
[[40. 42. 41.]
 [38. 37. 39.]]
```

```solution
import numpy as np

flow_rates = np.array(((40.0, 42.0, 41.0), (38.0, 37.0, 39.0)))
print(flow_rates)
```

```learn_more
For more information on creating basic two-dimensional NumPy
arrays, see Sections 7.2.1-7.2.2 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
