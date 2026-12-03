---
id: intro_pfs_practice.numpy_1d_arrays10
type: code
title: Starting a dosage multiplier at baseline
teaches: numpy_1d_arrays
requires: lists, modules_imports, functions_basic
---
A pharmacologist tracks a dosage multiplier for `5` drugs, each starting at a
neutral baseline before any adjustment is applied. Import `numpy` under its
conventional alias `np`. Assign `multipliers` an array holding that baseline
value for each of the `5` drugs, then print `multipliers`.

```starter
# your code here
```

```expected
[1. 1. 1. 1. 1.]
```

```solution
import numpy as np

multipliers = np.ones(5)
print(multipliers)
```

```learn_more
For more information on basic NumPy arrays, see Sections 5.2.6,
6.2.1-6.2.3, and 9.2.2 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
