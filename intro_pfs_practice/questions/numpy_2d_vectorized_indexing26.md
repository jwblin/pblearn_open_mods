---
id: intro_pfs_practice.numpy_2d_vectorized_indexing26
type: code
title: Capping an actuator's current draw across a cycle grid
teaches: numpy_2d_vectorized_indexing
requires: numpy_2d_indexing, numpy_2d_vectorized_ops
---
A mechanical engineer logs the current (in amps) drawn by `9` actuator
cycles arranged in a `3`-row, `3`-column grid: `[[2.1, 5.8, 3.0], [6.2,
4.5, 2.8], [5.5, 3.3, 6.0]]`. Import `numpy` under its conventional
alias `np`. Assign `current_draw` the array built from that nested list.
Cap every entry above `5.0` up to `5.0`, in place, with no explicit
loop, then print `current_draw`.

```starter
# your code here
```

```expected
[[2.1 5.  3. ]
 [5.  4.5 2.8]
 [5.  3.3 5. ]]
```

```solution
import numpy as np

current_draw = np.array([[2.1, 5.8, 3.0], [6.2, 4.5, 2.8], [5.5, 3.3, 6.0]])
current_draw[current_draw > 5.0] = 5.0
print(current_draw)
```

```learn_more
For more information on boolean arrays and indexing and
operations using array syntax in two-dimensional NumPy arrays,
see Sections 7.2.4 and 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
