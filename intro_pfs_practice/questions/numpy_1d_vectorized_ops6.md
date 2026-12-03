---
id: intro_pfs_practice.numpy_1d_vectorized_ops6
type: code
title: Converting crop yields from tons to kilograms
teaches: numpy_1d_vectorized_ops
requires: numpy_1d_arrays, arithmetic
---
An agronomist records `4` plot yields in tons: `[2.0, 3.5, 1.5, 4.0]`. Import
`numpy` under its conventional alias `np`. Assign `tons` the array built from
that list. Convert each yield to kilograms,

$$\text{kg} = \text{tons} \times 1000$$

applied to the whole array at once, with no explicit loop. Assign `kg` the
result and print it.

```starter
# your code here
```

```expected
[2000. 3500. 1500. 4000.]
```

```solution
import numpy as np

tons = np.array([2.0, 3.5, 1.5, 4.0])
kg = tons * 1000
print(kg)
```

```learn_more
For more information on basic NumPy arrays, see Sections 5.2.6,
6.2.1-6.2.3, and 9.2.2 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
