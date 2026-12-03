---
id: intro_pfs_practice.numpy_1d_vectorized_ops12
type: code
title: Computing fertilizer efficiency from yield and amount applied
teaches: numpy_1d_vectorized_ops
requires: numpy_1d_arrays, arithmetic
---
An agronomist records `3` plots' crop yield (in kg): `[400.0, 600.0, 250.0]`,
and the fertilizer applied (in kg): `[20.0, 30.0, 25.0]`. Import `numpy` under
its conventional alias `np`. Assign `yield_kg` and `fertilizer_kg` the arrays
built from those lists. Compute the yield produced per kg of fertilizer on each
plot,

$$\text{efficiency} = \frac{\text{yield\_kg}}{\text{fertilizer\_kg}}$$

applied to both arrays at once, with no explicit loop. Assign `efficiency` the
result and print it.

```starter
# your code here
```

```expected
[20. 20. 10.]
```

```solution
import numpy as np

yield_kg = np.array([400.0, 600.0, 250.0])
fertilizer_kg = np.array([20.0, 30.0, 25.0])
efficiency = yield_kg / fertilizer_kg
print(efficiency)
```

```learn_more
For more information on basic NumPy arrays, see Sections 5.2.6,
6.2.1-6.2.3, and 9.2.2 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
