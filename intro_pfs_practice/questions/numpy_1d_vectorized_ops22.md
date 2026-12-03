---
id: intro_pfs_practice.numpy_1d_vectorized_ops22
type: code
title: Averaging two temperature sensor arrays
teaches: numpy_1d_vectorized_ops
requires: numpy_1d_arrays, arithmetic
---
A meteorologist records `4` hourly temperatures (in Celsius) from two redundant
sensors: `sensor_a = [20.0, 22.0, 24.0, 26.0]`, `sensor_b = [22.0, 24.0, 20.0,
24.0]`. Import `numpy` under its conventional alias `np`. Assign `sensor_a` and
`sensor_b` the arrays built from those lists. Compute the average of the two
sensors at each hour,

$$\text{avg} = \frac{\text{sensor\_a} + \text{sensor\_b}}{2}$$

applied to both arrays at once, with no explicit loop. Assign `avg` the result
and print it.

```starter
# your code here
```

```expected
[21. 23. 22. 25.]
```

```solution
import numpy as np

sensor_a = np.array([20.0, 22.0, 24.0, 26.0])
sensor_b = np.array([22.0, 24.0, 20.0, 24.0])
avg = (sensor_a + sensor_b) / 2
print(avg)
```

```learn_more
For more information on basic NumPy arrays, see Sections 5.2.6,
6.2.1-6.2.3, and 9.2.2 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
