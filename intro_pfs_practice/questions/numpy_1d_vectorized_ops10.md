---
id: intro_pfs_practice.numpy_1d_vectorized_ops10
type: code
title: Computing total travel time from distance and speed
teaches: numpy_1d_vectorized_ops
requires: numpy_1d_arrays, arithmetic
---
A traffic engineer records `3` road segments' length (in km): `[60.0, 90.0,
45.0]`, and the average speed driven on each (in km/h): `[60.0, 45.0, 90.0]`.
Import `numpy` under its conventional alias `np`. Assign `distance` and `speed`
the arrays built from those lists. Compute the travel time for each segment,

$$\text{time} = \frac{\text{distance}}{\text{speed}}$$

applied to both arrays at once, with no explicit loop. Assign `time` the result
and print it.

```starter
# your code here
```

```expected
[1.  2.  0.5]
```

```solution
import numpy as np

distance = np.array([60.0, 90.0, 45.0])
speed = np.array([60.0, 45.0, 90.0])
time = distance / speed
print(time)
```

```learn_more
For more information on basic NumPy arrays, see Sections 5.2.6,
6.2.1-6.2.3, and 9.2.2 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
