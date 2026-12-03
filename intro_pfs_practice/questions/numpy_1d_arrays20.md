---
id: intro_pfs_practice.numpy_1d_arrays20
type: code
title: Sweeping a speaker through test frequencies
teaches: numpy_1d_arrays
requires: lists, modules_imports, functions_basic, keyword_arguments
---
An acoustics lab tests a speaker at `4` evenly spaced frequencies between `100`
Hz and `400` Hz, including both endpoints. Import `numpy` under its
conventional alias `np`. Assign `freq_sweep` that array, passing the number of
points as a keyword argument. Print `freq_sweep`.

```starter
# your code here
```

```expected
[100. 200. 300. 400.]
```

```solution
import numpy as np

freq_sweep = np.linspace(100, 400, num=4)
print(freq_sweep)
```

```learn_more
For more information on basic NumPy arrays, see Sections 5.2.6,
6.2.1-6.2.3, and 9.2.2 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
