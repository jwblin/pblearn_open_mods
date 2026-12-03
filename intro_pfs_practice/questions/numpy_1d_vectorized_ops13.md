---
id: intro_pfs_practice.numpy_1d_vectorized_ops13
type: code
title: Computing heat added from mass and temperature rise
teaches: numpy_1d_vectorized_ops
requires: numpy_1d_arrays, arithmetic
---
A thermodynamics lab records `3` samples' mass (in kg): `[2.0, 0.5, 4.0]`, and
the temperature rise each underwent (in degrees C): `[10.0, 20.0, 5.0]`. Import
`numpy` under its conventional alias `np`. Assign `mass` and `temp_rise` the
arrays built from those lists. Compute a quantity proportional to the heat
added to each sample,

$$\text{heat\_factor} = \text{mass} \times \text{temp\_rise}$$

applied to both arrays at once, with no explicit loop. Assign `heat_factor` the
result and print it.

```starter
# your code here
```

```expected
[20. 10. 20.]
```

```solution
import numpy as np

mass = np.array([2.0, 0.5, 4.0])
temp_rise = np.array([10.0, 20.0, 5.0])
heat_factor = mass * temp_rise
print(heat_factor)
```

```learn_more
For more information on basic NumPy arrays, see Sections 5.2.6,
6.2.1-6.2.3, and 9.2.2 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
