---
id: intro_pfs_practice.numpy_2d_indexing42
type: code
title: Classifying kiln temperature changes across zones with a loop
teaches: numpy_2d_indexing
requires: numpy_2d_arrays, for_nested_loops, conditionals
---
A ceramics engineer records kiln temperature (in Celsius) across `3`
zones on `2` firing runs, arranging readings one row per run and one
column per zone, in order from the kiln entrance to its exit: `[[900,
950, 945], [880, 920, 970]]`. Import `numpy` under its conventional
alias `np`. Assign `kiln_temp` the array built from that nested list.
Using a nested for loop, compare each column's reading to the one right
after it, within the same row. For each such pair, print `rising` if the
value rose by more than `3`, `falling` if it dropped by more than `3`,
or `steady` otherwise.

```starter
# your code here
```

```expected
rising
falling
rising
rising
```

```solution
import numpy as np

kiln_temp = np.array([[900, 950, 945], [880, 920, 970]])
for i in range(len(kiln_temp)):
    for j in range(len(kiln_temp[i]) - 1):
        diff = kiln_temp[i, j + 1] - kiln_temp[i, j]
        if diff > 3:
            print("rising")
        elif diff < -3:
            print("falling")
        else:
            print("steady")
```

```learn_more
For more information on two-dimensional NumPy array indexing,
see Sections 7.2.1-7.2.3 and 7.2.5 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
