---
id: intro_pfs_practice.numpy_1d_arrays3
type: code
title: Recording soil moisture across field plots
teaches: numpy_1d_arrays
requires: lists, modules_imports, functions_basic
---
An agronomist records soil moisture (as a percentage) at `6` field plots:
`[22.5, 18.0, 25.3, 19.8, 21.1, 23.6]`. Import `numpy` under its conventional
alias `np`. Assign `moisture` the array built from that list, then print
`moisture`.

```starter
# your code here
```

```expected
[22.5 18.  25.3 19.8 21.1 23.6]
```

```solution
import numpy as np

moisture = np.array([22.5, 18.0, 25.3, 19.8, 21.1, 23.6])
print(moisture)
```

```learn_more
For more information on basic NumPy arrays, see Sections 5.2.6,
6.2.1-6.2.3, and 9.2.2 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
