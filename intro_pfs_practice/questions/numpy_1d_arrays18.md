---
id: intro_pfs_practice.numpy_1d_arrays18
type: code
title: Sweeping a power supply through fixed voltages
teaches: numpy_1d_arrays
requires: lists, modules_imports, functions_basic, keyword_arguments
---
An electrical engineer sweeps a power supply through `5` evenly spaced voltages
between `0` V and `10` V, including both endpoints. Import `numpy` under its
conventional alias `np`. Assign `voltage_sweep` that array, passing the number
of points as a keyword argument. Print `voltage_sweep`.

```starter
# your code here
```

```expected
[ 0.   2.5  5.   7.5 10. ]
```

```solution
import numpy as np

voltage_sweep = np.linspace(0, 10, num=5)
print(voltage_sweep)
```

```learn_more
For more information on basic NumPy arrays, see Sections 5.2.6,
6.2.1-6.2.3, and 9.2.2 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
