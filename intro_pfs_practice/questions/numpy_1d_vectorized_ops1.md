---
id: intro_pfs_practice.numpy_1d_vectorized_ops1
type: code
title: Converting hiking distances from miles to kilometers
teaches: numpy_1d_vectorized_ops
requires: numpy_1d_arrays, arithmetic
---
A trail app records `4` hike distances in miles: `[2.0, 5.0, 3.5, 8.0]`. Import
`numpy` under its conventional alias `np`. Assign `miles` the array built from
that list. Convert each distance to kilometers,

$$\text{km} = \text{miles} \times 1.6$$

applied to the whole array at once, with no explicit loop. Assign `km` the
result and print it.

```starter
# your code here
```

```expected
[ 3.2  8.   5.6 12.8]
```

```solution
import numpy as np

miles = np.array([2.0, 5.0, 3.5, 8.0])
km = miles * 1.6
print(km)
```

```learn_more
For more information on basic NumPy arrays, see Sections 5.2.6,
6.2.1-6.2.3, and 9.2.2 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
