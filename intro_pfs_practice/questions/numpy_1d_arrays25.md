---
id: intro_pfs_practice.numpy_1d_arrays25
type: code
title: Counting how many yield samples were collected
teaches: numpy_1d_arrays
requires: lists, modules_imports, functions_basic
---
An agronomist collected the following crop-yield samples (in tons/hectare) from
a field: `[4.2, 3.8, 4.5, 5.0, 4.1, 3.9, 4.4]`. Import `numpy` under its
conventional alias `np`. Assign `sample_yields` the array created from that
list, then print how many samples it contains.

```starter
# your code here
```

```expected
7
```

```solution
import numpy as np

sample_yields = np.array([4.2, 3.8, 4.5, 5.0, 4.1, 3.9, 4.4])
print(len(sample_yields))
```

```learn_more
For more information on basic NumPy arrays, see Sections 5.2.6,
6.2.1-6.2.3, and 9.2.2 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
