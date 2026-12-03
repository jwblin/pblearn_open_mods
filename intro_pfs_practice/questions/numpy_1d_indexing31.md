---
id: intro_pfs_practice.numpy_1d_indexing31
type: code
title: Looping over satellite orbit-altitude readings in reverse
teaches: numpy_1d_indexing
requires: numpy_1d_arrays, for_loops_basic
---
A flight-dynamics team records satellite altitude (in km) at `5` successive
orbits: `[500.0, 495.0, 490.0, 485.0, 480.0]`. Import `numpy` under its
conventional alias `np`. Assign `altitude` the array built from that list.
Using a for loop, print the readings in reverse order, most recent orbit to
earliest.

```starter
# your code here
```

```expected
480.0
485.0
490.0
495.0
500.0
```

```solution
import numpy as np

altitude = np.array([500.0, 495.0, 490.0, 485.0, 480.0])
for i in range(len(altitude) - 1, -1, -1):
    print(altitude[i])
```

```learn_more
For more information on accessing elements in NumPy arrays, see
Sections 5.2.6, 6.2.1, and 6.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
