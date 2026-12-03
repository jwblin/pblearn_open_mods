---
id: intro_pfs_practice.numpy_1d_arrays14
type: code
title: Sampling wind speed on a fixed interval
teaches: numpy_1d_arrays
requires: lists, modules_imports, functions_basic, keyword_arguments
---
A weather station samples wind speed every `3` seconds, starting at `0` seconds
and stopping before `15` seconds. Import `numpy` under its conventional alias
`np`. Assign `sample_times` the array of those sample times, passing the
spacing between samples as a keyword argument. Print `sample_times`.

```starter
# your code here
```

```expected
[ 0  3  6  9 12]
```

```solution
import numpy as np

sample_times = np.arange(0, 15, step=3)
print(sample_times)
```

```learn_more
For more information on basic NumPy arrays, see Sections 5.2.6,
6.2.1-6.2.3, and 9.2.2 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
