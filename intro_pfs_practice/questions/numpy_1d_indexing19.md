---
id: intro_pfs_practice.numpy_1d_indexing19
type: code
title: Looping over every crop-moisture-sensor reading
teaches: numpy_1d_indexing
requires: numpy_1d_arrays, for_loops_basic
---
An agricultural sensor network records `5` soil-moisture readings (as a
percentage): `[22.0, 24.5, 20.0, 23.0, 21.5]`. Import `numpy` under its
conventional alias `np`. Assign `moisture` the array built from that list.
Using a for loop, print each reading on its own line, in order.

```starter
# your code here
```

```expected
22.0
24.5
20.0
23.0
21.5
```

```solution
import numpy as np

moisture = np.array([22.0, 24.5, 20.0, 23.0, 21.5])
for i in range(len(moisture)):
    print(moisture[i])
```

```learn_more
For more information on accessing elements in NumPy arrays, see
Sections 5.2.6, 6.2.1, and 6.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
