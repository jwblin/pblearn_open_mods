---
id: intro_pfs_practice.numpy_1d_vectorized_ops14
type: code
title: Computing pay owed from hours and an hourly rate array
teaches: numpy_1d_vectorized_ops
requires: numpy_1d_arrays, arithmetic
---
A field-research team records `4` assistants' hours worked: `[10.0, 15.0, 8.0,
20.0]`, and each one's hourly rate (in $): `[12.0, 15.0, 12.0, 18.0]`. Import
`numpy` under its conventional alias `np`. Assign `hours` and `rate` the arrays
built from those lists. Compute what each assistant is owed,

$$\text{pay} = \text{hours} \times \text{rate}$$

applied to both arrays at once, with no explicit loop. Assign `pay` the result
and print it.

```starter
# your code here
```

```expected
[120. 225.  96. 360.]
```

```solution
import numpy as np

hours = np.array([10.0, 15.0, 8.0, 20.0])
rate = np.array([12.0, 15.0, 12.0, 18.0])
pay = hours * rate
print(pay)
```

```learn_more
For more information on basic NumPy arrays, see Sections 5.2.6,
6.2.1-6.2.3, and 9.2.2 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
