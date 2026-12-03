---
id: intro_pfs_practice.numpy_1d_vectorized_ops7
type: code
title: Converting wind speeds from knots to meters per second
teaches: numpy_1d_vectorized_ops
requires: numpy_1d_arrays, arithmetic
---
A meteorologist records `4` wind speeds in knots: `[10.0, 20.0, 15.0, 30.0]`.
Import `numpy` under its conventional alias `np`. Assign `knots` the array
built from that list. Convert each speed to meters per second,

$$\text{mps} = \text{knots} \times 0.5$$

applied to the whole array at once, with no explicit loop. Assign `mps` the
result and print it.

```starter
# your code here
```

```expected
[ 5.  10.   7.5 15. ]
```

```solution
import numpy as np

knots = np.array([10.0, 20.0, 15.0, 30.0])
mps = knots * 0.5
print(mps)
```

```learn_more
For more information on basic NumPy arrays, see Sections 5.2.6,
6.2.1-6.2.3, and 9.2.2 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
