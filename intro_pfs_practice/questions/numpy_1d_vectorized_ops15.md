---
id: intro_pfs_practice.numpy_1d_vectorized_ops15
type: code
title: Computing error between predicted and observed rainfall
teaches: numpy_1d_vectorized_ops
requires: numpy_1d_arrays, arithmetic
---
A climatologist records `4` days' predicted rainfall (in mm): `[5.0, 10.0, 0.0,
15.0]`, and the actual observed rainfall: `[6.0, 8.0, 2.0, 12.0]`. Import
`numpy` under its conventional alias `np`. Assign `predicted` and `observed`
the arrays built from those lists. Compute the forecast error for each day,

$$\text{error} = \text{observed} - \text{predicted}$$

applied to both arrays at once, with no explicit loop. Assign `error` the
result and print it.

```starter
# your code here
```

```expected
[ 1. -2.  2. -3.]
```

```solution
import numpy as np

predicted = np.array([5.0, 10.0, 0.0, 15.0])
observed = np.array([6.0, 8.0, 2.0, 12.0])
error = observed - predicted
print(error)
```

```learn_more
For more information on basic NumPy arrays, see Sections 5.2.6,
6.2.1-6.2.3, and 9.2.2 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
