---
id: intro_pfs_practice.numpy_1d_arrays1
type: code
title: Recording titration volumes
teaches: numpy_1d_arrays
requires: lists, modules_imports, functions_basic
---
A titration is repeated `5` times, recording the volume of titrant used (in mL)
each trial: `[12.4, 15.0, 13.8, 14.2, 16.5]`. Import `numpy` under its
conventional alias `np`. Assign `volumes` the array built from that list, then
print `volumes`.

```starter
# your code here
```

```expected
[12.4 15.  13.8 14.2 16.5]
```

```solution
import numpy as np

volumes = np.array([12.4, 15.0, 13.8, 14.2, 16.5])
print(volumes)
```

```learn_more
For more information on basic NumPy arrays, see Sections 5.2.6,
6.2.1-6.2.3, and 9.2.2 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
