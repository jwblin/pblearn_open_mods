---
id: intro_pfs_practice.numpy_1d_indexing10
type: code
title: Accessing the most recent reactor coolant temperature
teaches: numpy_1d_indexing
requires: numpy_1d_arrays
---
A nuclear plant logs coolant temperature (in Celsius) every minute, in order:
`[285.0, 287.5, 286.0, 288.0, 289.5]`. Import `numpy` under its conventional
alias `np`. Assign `coolant_temp` the array built from that list, then print
the most recently logged temperature, without counting how many readings there
are.

```starter
# your code here
```

```expected
289.5
```

```solution
import numpy as np

coolant_temp = np.array([285.0, 287.5, 286.0, 288.0, 289.5])
print(coolant_temp[-1])
```

```learn_more
For more information on accessing elements in NumPy arrays, see
Sections 5.2.6, 6.2.1, and 6.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
