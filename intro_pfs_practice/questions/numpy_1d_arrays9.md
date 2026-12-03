---
id: intro_pfs_practice.numpy_1d_arrays9
type: code
title: Initializing a joint-torque placeholder log
teaches: numpy_1d_arrays
requires: lists, modules_imports, functions_basic
---
A robot arm has `4` joints, each of which will log a torque reading once motion
begins, before any motion has happened. Import `numpy` under its conventional
alias `np`. Assign `torque_log` an array holding `4` placeholder zeros, one per
joint, then print `torque_log`.

```starter
# your code here
```

```expected
[0. 0. 0. 0.]
```

```solution
import numpy as np

torque_log = np.zeros(4)
print(torque_log)
```

```learn_more
For more information on basic NumPy arrays, see Sections 5.2.6,
6.2.1-6.2.3, and 9.2.2 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
