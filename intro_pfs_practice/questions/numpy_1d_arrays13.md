---
id: intro_pfs_practice.numpy_1d_arrays13
type: code
title: Starting streamflow weights at baseline
teaches: numpy_1d_arrays
requires: lists, modules_imports, functions_basic
---
A hydrologist tracks a weighting factor for `3` stream gauges, each starting
out equally weighted before any gauge-specific correction is applied. Import
`numpy` under its conventional alias `np`. Assign `flow_weights` an array
holding that baseline weight for each of the `3` gauges, then print
`flow_weights`.

```starter
# your code here
```

```expected
[1. 1. 1.]
```

```solution
import numpy as np

flow_weights = np.ones(3)
print(flow_weights)
```

```learn_more
For more information on basic NumPy arrays, see Sections 5.2.6,
6.2.1-6.2.3, and 9.2.2 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
