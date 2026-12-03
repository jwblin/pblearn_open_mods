---
id: intro_pfs_practice.numpy_1d_arrays7
type: code
title: Initializing a patient dosage placeholder log
teaches: numpy_1d_arrays
requires: lists, modules_imports, functions_basic
---
A clinic plans to log a dose (in mg) for each of `5` patients today, but none
have been dispensed yet. Import `numpy` under its conventional alias `np`.
Assign `doses` an array holding `5` placeholder zeros, one per patient, then
print `doses`.

```starter
# your code here
```

```expected
[0. 0. 0. 0. 0.]
```

```solution
import numpy as np

doses = np.zeros(5)
print(doses)
```

```learn_more
For more information on basic NumPy arrays, see Sections 5.2.6,
6.2.1-6.2.3, and 9.2.2 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
