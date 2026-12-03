---
id: intro_pfs_practice.numpy_1d_vectorized_ops8
type: code
title: Discounting instrument calibration drift readings
teaches: numpy_1d_vectorized_ops
requires: numpy_1d_arrays, arithmetic
---
A calibration technician records `4` drift readings (in mV): `[8.0, 12.0, 6.0,
20.0]`. Import `numpy` under its conventional alias `np`. Assign `drift` the
array built from that list. Only a quarter of each reading is attributed to
temperature effects,

$$\text{temp\_part} = \frac{\text{drift}}{4}$$

applied to the whole array at once, with no explicit loop. Assign `temp_part`
the result and print it.

```starter
# your code here
```

```expected
[2.  3.  1.5 5. ]
```

```solution
import numpy as np

drift = np.array([8.0, 12.0, 6.0, 20.0])
temp_part = drift / 4
print(temp_part)
```

```learn_more
For more information on basic NumPy arrays, see Sections 5.2.6,
6.2.1-6.2.3, and 9.2.2 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
