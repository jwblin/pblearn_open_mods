---
id: intro_pfs_practice.numpy_1d_vectorized_ops11
type: code
title: Computing resistor power dissipation from current and voltage
teaches: numpy_1d_vectorized_ops
requires: numpy_1d_arrays, arithmetic
---
An electrical engineer measures `4` resistors' voltage (in V): `[10.0, 20.0,
5.0, 40.0]`, and current (in A): `[2.0, 1.0, 4.0, 0.5]`. Import `numpy` under
its conventional alias `np`. Assign `voltage` and `current` the arrays built
from those lists. Compute the power dissipated by each resistor,

$$\text{power} = \text{voltage} \times \text{current}$$

applied to both arrays at once, with no explicit loop. Assign `power` the
result and print it.

```starter
# your code here
```

```expected
[20. 20. 20. 20.]
```

```solution
import numpy as np

voltage = np.array([10.0, 20.0, 5.0, 40.0])
current = np.array([2.0, 1.0, 4.0, 0.5])
power = voltage * current
print(power)
```

```learn_more
For more information on basic NumPy arrays, see Sections 5.2.6,
6.2.1-6.2.3, and 9.2.2 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
