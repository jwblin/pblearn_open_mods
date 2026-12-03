---
id: intro_pfs_practice.numpy_1d_vectorized_ops23
type: code
title: Converting kiln temperatures from Fahrenheit to Celsius
teaches: numpy_1d_vectorized_ops
requires: numpy_1d_arrays, arithmetic
---
A ceramics studio logs `4` kiln temperatures in Fahrenheit: `[212.0, 1832.0,
2048.0, 950.0]`. Import `numpy` under its conventional alias `np`. Assign
`fahrenheit` the array built from that list. Convert every reading to Celsius,

$$\text{celsius} = (\text{fahrenheit} - 32) \times \frac{5}{9}$$

applied to the whole array at once, with no explicit loop. Assign `celsius` the
result and print it.

```starter
# your code here
```

```expected
[ 100. 1000. 1120.  510.]
```

```solution
import numpy as np

fahrenheit = np.array([212.0, 1832.0, 2048.0, 950.0])
celsius = (fahrenheit - 32) * 5 / 9
print(celsius)
```

```learn_more
For more information on basic NumPy arrays, see Sections 5.2.6,
6.2.1-6.2.3, and 9.2.2 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
