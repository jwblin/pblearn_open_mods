---
id: intro_pfs_practice.numpy_1d_vectorized_ops18
type: code
title: Computing fuel efficiency from distance and fuel-used arrays
teaches: numpy_1d_vectorized_ops
requires: numpy_1d_arrays, arithmetic
---
An aerospace engineer records `3` test flights' distance (in km): `[400.0,
600.0, 250.0]`, and fuel used (in kg): `[80.0, 150.0, 50.0]`. Import `numpy`
under its conventional alias `np`. Assign `distance` and `fuel` the arrays
built from those lists. Compute the distance covered per kg of fuel on each
flight,

$$\text{efficiency} = \frac{\text{distance}}{\text{fuel}}$$

applied to both arrays at once, with no explicit loop. Assign `efficiency` the
result and print it.

```starter
# your code here
```

```expected
[5. 4. 5.]
```

```solution
import numpy as np

distance = np.array([400.0, 600.0, 250.0])
fuel = np.array([80.0, 150.0, 50.0])
efficiency = distance / fuel
print(efficiency)
```

```learn_more
For more information on basic NumPy arrays, see Sections 5.2.6,
6.2.1-6.2.3, and 9.2.2 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
