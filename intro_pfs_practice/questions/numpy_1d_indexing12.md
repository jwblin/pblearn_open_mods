---
id: intro_pfs_practice.numpy_1d_indexing12
type: code
title: Selecting the first few muscle EMG readings
teaches: numpy_1d_indexing
requires: numpy_1d_arrays
---
A biomechanics lab records `6` EMG readings (in mV): `[1.2, 1.8, 2.4, 1.5, 0.9,
2.0]`. Import `numpy` under its conventional alias `np`. Assign `emg` the array
built from that list, then print just the first `3` readings.

```starter
# your code here
```

```expected
[1.2 1.8 2.4]
```

```solution
import numpy as np

emg = np.array([1.2, 1.8, 2.4, 1.5, 0.9, 2.0])
print(emg[:3])
```

```learn_more
For more information on accessing elements in NumPy arrays, see
Sections 5.2.6, 6.2.1, and 6.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
