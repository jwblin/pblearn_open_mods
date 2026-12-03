---
id: intro_pfs_practice.numpy_1d_arrays15
type: code
title: Sweeping a motor through RPM steps
teaches: numpy_1d_arrays
requires: lists, modules_imports, functions_basic, keyword_arguments
---
A mechanical test bench sweeps a motor's speed starting at `500` RPM,
increasing by `250` RPM each step, stopping before `2000` RPM. Import `numpy`
under its conventional alias `np`. Assign `rpm_steps` the array of those
speeds, passing the step size as a keyword argument. Print `rpm_steps`.

```starter
# your code here
```

```expected
[ 500  750 1000 1250 1500 1750]
```

```solution
import numpy as np

rpm_steps = np.arange(500, 2000, step=250)
print(rpm_steps)
```

```learn_more
For more information on basic NumPy arrays, see Sections 5.2.6,
6.2.1-6.2.3, and 9.2.2 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
