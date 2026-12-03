---
id: intro_pfs_practice.numpy_1d_arrays6
type: code
title: Initializing a strain-gauge placeholder log
teaches: numpy_1d_arrays
requires: lists, modules_imports, functions_basic
---
A structural test rig has `6` strain gauges that will each log one reading,
none of which have fired yet. Import `numpy` under its conventional alias `np`.
Assign `strain` an array holding `6` placeholder zeros, one per gauge, then
print `strain`.

```starter
# your code here
```

```expected
[0. 0. 0. 0. 0. 0.]
```

```solution
import numpy as np

strain = np.zeros(6)
print(strain)
```

```learn_more
For more information on basic NumPy arrays, see Sections 5.2.6,
6.2.1-6.2.3, and 9.2.2 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
