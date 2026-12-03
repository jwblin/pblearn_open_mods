---
id: intro_pfs_practice.numpy_1d_vectorized_ops5
type: code
title: Scaling medication doses for a lighter patient
teaches: numpy_1d_vectorized_ops
requires: numpy_1d_arrays, arithmetic
---
A pharmacist records `3` standard doses (in mg): `[120.0, 80.0, 200.0]`. Import
`numpy` under its conventional alias `np`. Assign `standard_doses` the array
built from that list. A lighter patient requires three-quarters of each
standard dose,

$$\text{adjusted} = \text{standard\_dose} \times 0.75$$

applied to the whole array at once, with no explicit loop. Assign `adjusted`
the result and print it.

```starter
# your code here
```

```expected
[ 90.  60. 150.]
```

```solution
import numpy as np

standard_doses = np.array([120.0, 80.0, 200.0])
adjusted = standard_doses * 0.75
print(adjusted)
```

```learn_more
For more information on basic NumPy arrays, see Sections 5.2.6,
6.2.1-6.2.3, and 9.2.2 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
