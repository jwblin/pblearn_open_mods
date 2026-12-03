---
id: intro_pfs_practice.numpy_1d_arrays12
type: code
title: Starting engine thrust weights at baseline
teaches: numpy_1d_arrays
requires: lists, modules_imports, functions_basic
---
An aerospace engineer tracks a thrust-calibration weight for `4` engines, each
starting out equally weighted before any engine-specific correction is applied.
Import `numpy` under its conventional alias `np`. Assign `thrust_weights` an
array holding that baseline weight for each of the `4` engines, then print
`thrust_weights`.

```starter
# your code here
```

```expected
[1. 1. 1. 1.]
```

```solution
import numpy as np

thrust_weights = np.ones(4)
print(thrust_weights)
```

```learn_more
For more information on basic NumPy arrays, see Sections 5.2.6,
6.2.1-6.2.3, and 9.2.2 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
