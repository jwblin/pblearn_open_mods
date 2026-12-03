---
id: intro_pfs_practice.numpy_1d_arrays8
type: code
title: Initializing a buoy temperature placeholder log
teaches: numpy_1d_arrays
requires: lists, modules_imports, functions_basic
---
An oceanographic buoy will log a water temperature reading at each of `7` time
slots during the day, before any readings come in. Import `numpy` under its
conventional alias `np`. Assign `buoy_temps` an array holding `7` placeholder
zeros, then print `buoy_temps`.

```starter
# your code here
```

```expected
[0. 0. 0. 0. 0. 0. 0.]
```

```solution
import numpy as np

buoy_temps = np.zeros(7)
print(buoy_temps)
```

```learn_more
For more information on basic NumPy arrays, see Sections 5.2.6,
6.2.1-6.2.3, and 9.2.2 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
