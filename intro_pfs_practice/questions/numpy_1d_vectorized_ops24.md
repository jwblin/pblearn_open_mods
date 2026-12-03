---
id: intro_pfs_practice.numpy_1d_vectorized_ops24
type: code
title: Computing disease incidence per 100,000 residents
teaches: numpy_1d_vectorized_ops
requires: numpy_1d_arrays, arithmetic
---
An epidemiologist records `3` districts' new case counts: `[40, 18, 75]`, and
their populations: `[200000, 300000, 500000]`. Import `numpy` under its
conventional alias `np`. Assign `cases` and `population` the arrays built from
those lists. Compute the incidence rate per `100000` residents in each
district,

$$\text{rate} = \frac{\text{cases}}{\text{population}} \times 100000$$

applied to both arrays at once, with no explicit loop. Assign `rate` the result
and print it.

```starter
# your code here
```

```expected
[20.  6. 15.]
```

```solution
import numpy as np

cases = np.array([40, 18, 75])
population = np.array([200000, 300000, 500000])
rate = cases / population * 100000
print(rate)
```

```learn_more
For more information on basic NumPy arrays, see Sections 5.2.6,
6.2.1-6.2.3, and 9.2.2 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
