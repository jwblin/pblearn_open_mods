---
id: intro_pfs_practice.numpy_1d_vectorized_ops4
type: code
title: Halving telescope filter transmission values
teaches: numpy_1d_vectorized_ops
requires: numpy_1d_arrays, arithmetic
---
An astronomer records `4` filter transmission fractions: `[0.8, 0.6, 0.4,
1.0]`. Import `numpy` under its conventional alias `np`. Assign `transmission`
the array built from that list. Compute what each value would be if a second,
identical filter were stacked in front of it,

$$\text{combined} = \text{transmission}^2$$

applied to the whole array at once, with no explicit loop. Assign `combined`
the result and print it.

```starter
# your code here
```

```expected
[0.64 0.36 0.16 1.  ]
```

```solution
import numpy as np

transmission = np.array([0.8, 0.6, 0.4, 1.0])
combined = transmission ** 2
print(combined)
```

```learn_more
For more information on basic NumPy arrays, see Sections 5.2.6,
6.2.1-6.2.3, and 9.2.2 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
