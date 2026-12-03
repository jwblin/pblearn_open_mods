---
id: intro_pfs_practice.numpy_1d_vectorized_ops3
type: code
title: Converting furnace temperatures from Celsius to Kelvin
teaches: numpy_1d_vectorized_ops
requires: numpy_1d_arrays, arithmetic
---
A metallurgist logs `4` furnace temperatures in Celsius: `[800.0, 950.0,
1100.0, 650.0]`. Import `numpy` under its conventional alias `np`. Assign
`celsius` the array built from that list. Convert each temperature to Kelvin,

$$\text{kelvin} = \text{celsius} + 273.15$$

applied to the whole array at once, with no explicit loop. Assign `kelvin` the
result and print it.

```starter
# your code here
```

```expected
[1073.15 1223.15 1373.15  923.15]
```

```solution
import numpy as np

celsius = np.array([800.0, 950.0, 1100.0, 650.0])
kelvin = celsius + 273.15
print(kelvin)
```

```learn_more
For more information on basic NumPy arrays, see Sections 5.2.6,
6.2.1-6.2.3, and 9.2.2 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
