---
id: intro_pfs_practice.numpy_1d_vectorized_ops2
type: code
title: Converting dam reservoir volumes from megaliters to liters
teaches: numpy_1d_vectorized_ops
requires: numpy_1d_arrays, arithmetic
---
A hydrologist records `3` reservoir volumes in megaliters: `[2.0, 4.5, 1.2]`.
Import `numpy` under its conventional alias `np`. Assign `volumes_ml` the array
built from that list. Convert each volume to liters,

$$\text{liters} = \text{volume\_ml} \times 1000000$$

applied to the whole array at once, with no explicit loop. Assign `liters` the
result and print it.

```starter
# your code here
```

```expected
[2000000. 4500000. 1200000.]
```

```solution
import numpy as np

volumes_ml = np.array([2.0, 4.5, 1.2])
liters = volumes_ml * 1000000
print(liters)
```

```learn_more
For more information on basic NumPy arrays, see Sections 5.2.6,
6.2.1-6.2.3, and 9.2.2 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
