---
id: intro_pfs_practice.numpy_1d_indexing18
type: code
title: Looping over every pipeline pressure reading
teaches: numpy_1d_indexing
requires: numpy_1d_arrays, for_loops_basic
---
A pipeline inspector records `5` pressure readings (in psi): `[320, 315, 330,
310, 325]`. Import `numpy` under its conventional alias `np`. Assign `pressure`
the array built from that list. Using a for loop, print each reading on its own
line, in order.

```starter
# your code here
```

```expected
320
315
330
310
325
```

```solution
import numpy as np

pressure = np.array([320, 315, 330, 310, 325])
for i in range(len(pressure)):
    print(pressure[i])
```

```learn_more
For more information on accessing elements in NumPy arrays, see
Sections 5.2.6, 6.2.1, and 6.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
