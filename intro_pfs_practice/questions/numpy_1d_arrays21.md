---
id: intro_pfs_practice.numpy_1d_arrays21
type: code
title: Ramping a furnace through target temperatures
teaches: numpy_1d_arrays
requires: lists, modules_imports, functions_basic, keyword_arguments
---
A materials lab ramps a furnace through `6` evenly spaced temperatures between
`20` and `95` degrees Celsius, including both endpoints. Import `numpy` under
its conventional alias `np`. Assign `temp_ramp` that array, passing the number
of points as a keyword argument. Print `temp_ramp`.

```starter
# your code here
```

```expected
[20. 35. 50. 65. 80. 95.]
```

```solution
import numpy as np

temp_ramp = np.linspace(20, 95, num=6)
print(temp_ramp)
```

```learn_more
For more information on basic NumPy arrays, see Sections 5.2.6,
6.2.1-6.2.3, and 9.2.2 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
