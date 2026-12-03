---
id: intro_pfs_practice.numpy_1d_indexing7
type: code
title: Accessing the most recently measured earthquake depth
teaches: numpy_1d_indexing
requires: numpy_1d_arrays
---
A seismologist records the depth (in km) of `5` earthquakes, in the order they
were detected: `[10.5, 22.0, 8.3, 15.7, 30.2]`. Import `numpy` under its
conventional alias `np`. Assign `depths` the array built from that list, then
print the depth of the most recently detected earthquake, without counting how
many there are.

```starter
# your code here
```

```expected
30.2
```

```solution
import numpy as np

depths = np.array([10.5, 22.0, 8.3, 15.7, 30.2])
print(depths[-1])
```

```learn_more
For more information on accessing elements in NumPy arrays, see
Sections 5.2.6, 6.2.1, and 6.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
