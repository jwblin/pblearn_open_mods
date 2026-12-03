---
id: intro_pfs_practice.numpy_1d_vectorized_indexing1
type: code
title: Selecting overcharged battery cells
teaches: numpy_1d_vectorized_indexing
requires: numpy_1d_indexing, numpy_1d_vectorized_ops
---
An electrochemist records the voltage (in volts) of `6` lithium cells on
a test bench: `[3.6, 4.25, 3.9, 4.3, 3.7, 4.15]`. Import `numpy` under
its conventional alias `np`. Assign `cell_voltage` the array built from
that list, then print only the cells whose voltage is above `4.2` volts,
considered overcharged.

```starter
# your code here
```

```expected
[4.25 4.3 ]
```

```solution
import numpy as np

cell_voltage = np.array([3.6, 4.25, 3.9, 4.3, 3.7, 4.15])
print(cell_voltage[cell_voltage > 4.2])
```

```learn_more
For more information on boolean arrays and indexing using array
syntax, see Sections 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
