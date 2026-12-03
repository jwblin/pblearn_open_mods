---
id: intro_pfs_practice.numpy_2d_arrays29
type: code
title: Counting every value in a marine-biology tagging grid
teaches: numpy_2d_arrays
requires: numpy_1d_arrays
---
A marine biologist records tag-signal strength from `2` tagged fish across `5`
tracking days, arranged one row per fish and one column per day: `[[70, 68, 65,
60, 55], [80, 78, 75, 72, 70]]`. Import `numpy` under its conventional alias
`np`. Assign `signals` the array built from that nested list, then print how
many individual signal readings the whole grid contains.

```starter
# your code here
```

```expected
10
```

```solution
import numpy as np

signals = np.array([[70, 68, 65, 60, 55], [80, 78, 75, 72, 70]])
print(signals.size)
```

```learn_more
For more information on creating basic two-dimensional NumPy
arrays, see Sections 7.2.1-7.2.2 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
