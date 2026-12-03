---
id: intro_pfs_practice.numpy_1d_arrays16
type: code
title: Sampling a rock core at fixed depth intervals
teaches: numpy_1d_arrays
requires: lists, modules_imports, functions_basic, keyword_arguments
---
A geologist samples a rock core every `5` cm, starting at `0` cm and stopping
before `30` cm. Import `numpy` under its conventional alias `np`. Assign
`depths` the array of those sample depths, passing the spacing between samples
as a keyword argument. Print `depths`.

```starter
# your code here
```

```expected
[ 0  5 10 15 20 25]
```

```solution
import numpy as np

depths = np.arange(0, 30, step=5)
print(depths)
```

```learn_more
For more information on basic NumPy arrays, see Sections 5.2.6,
6.2.1-6.2.3, and 9.2.2 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
