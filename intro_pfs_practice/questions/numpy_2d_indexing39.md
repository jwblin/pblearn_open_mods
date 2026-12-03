---
id: intro_pfs_practice.numpy_2d_indexing39
type: code
title: Totaling each rotor blade's load across cycles with a loop
teaches: numpy_2d_indexing
requires: numpy_2d_arrays, for_nested_loops
---
A mechanical engineer records rotor blade load (in kN) for `3` blades
across `3` test cycles each, arranging readings one row per blade and
one column per cycle: `[[5, 7, 6], [4, 6, 5], [8, 7, 9]]`. Import
`numpy` under its conventional alias `np`. Assign `rotor_load` the array
built from that nested list. Using a nested for loop, print the total
for each row, one total per line, in row order.

```starter
# your code here
```

```expected
18
15
24
```

```solution
import numpy as np

rotor_load = np.array([[5, 7, 6], [4, 6, 5], [8, 7, 9]])
for i in range(len(rotor_load)):
    row_total = 0
    for j in range(len(rotor_load[i])):
        row_total += rotor_load[i, j]
    print(row_total)
```

```learn_more
For more information on two-dimensional NumPy array indexing,
see Sections 7.2.1-7.2.3 and 7.2.5 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
