---
id: intro_pfs_practice.numpy_2d_vectorized_ops33
type: code
title: Applying a per-antenna noise-floor subtraction to readings
teaches: numpy_2d_vectorized_ops
requires: numpy_2d_arrays, numpy_1d_vectorized_ops
---
A radio-astronomy team records signal strength (in mJy) for `2` observing runs
across `3` antennas, arranged one row per run and one column per antenna:
`[[50.0, 48.0, 52.0], [55.0, 53.0, 58.0]]`. Each antenna has its own fixed
noise floor, subtracted from every run the same way: `[5.0, 3.0, 6.0]`. Import
`numpy` under its conventional alias `np`. Assign `signal` the array built from
the grid, and `noise_floor` the array built from the noise-floor list. Subtract
each antenna's own noise floor from its own column, in every run, with no
explicit loop. Assign `clean` the result and print it.

```starter
# your code here
```

```expected
[[45. 45. 46.]
 [50. 50. 52.]]
```

```solution
import numpy as np

signal = np.array([[50.0, 48.0, 52.0], [55.0, 53.0, 58.0]])
noise_floor = np.array([5.0, 3.0, 6.0])
clean = signal - noise_floor
print(clean)
```

```learn_more
For more information on boolean arrays and indexing and
operations using array syntax in two-dimensional NumPy arrays,
see Sections 7.2.4 and 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
