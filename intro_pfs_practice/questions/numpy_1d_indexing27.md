---
id: intro_pfs_practice.numpy_1d_indexing27
type: code
title: Summing the last few solar-panel output readings
teaches: numpy_1d_indexing
requires: numpy_1d_arrays, for_loops_basic
---
A solar-farm operator records `6` hourly power outputs (in kWh): `[10, 25, 40,
38, 20, 5]`. Import `numpy` under its conventional alias `np`. Assign `output`
the array built from that list. Using a for loop, add up just the last `3`
readings and print the total.

```starter
# your code here
```

```expected
63
```

```solution
import numpy as np

output = np.array([10, 25, 40, 38, 20, 5])
total = 0
for i in range(3, 6):
    total += output[i]
print(total)
```

```learn_more
For more information on accessing elements in NumPy arrays, see
Sections 5.2.6, 6.2.1, and 6.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
