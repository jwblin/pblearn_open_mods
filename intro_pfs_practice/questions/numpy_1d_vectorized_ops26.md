---
id: intro_pfs_practice.numpy_1d_vectorized_ops26
type: code
title: Derating robot joint torque limits for safety
teaches: numpy_1d_vectorized_ops
requires: numpy_1d_arrays, arithmetic
---
A robotics engineer records `4` joints' rated maximum torque (in Nm): `[40.0,
60.0, 25.0, 80.0]`. Import `numpy` under its conventional alias `np`. Assign
`rated_torque` the array built from that list. A safety margin limits every
joint to `80` percent of its rated torque,

$$\text{safe\_limit} = \text{rated\_torque} \times 0.8$$

applied to the whole array at once, with no explicit loop. Assign `safe_limit`
the result and print it.

```starter
# your code here
```

```expected
[32. 48. 20. 64.]
```

```solution
import numpy as np

rated_torque = np.array([40.0, 60.0, 25.0, 80.0])
safe_limit = rated_torque * 0.8
print(safe_limit)
```

```learn_more
For more information on basic NumPy arrays, see Sections 5.2.6,
6.2.1-6.2.3, and 9.2.2 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
