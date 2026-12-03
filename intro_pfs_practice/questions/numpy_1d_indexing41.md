---
id: intro_pfs_practice.numpy_1d_indexing41
type: code
title: Classifying runway-pavement-temperature swings
teaches: numpy_1d_indexing
requires: numpy_1d_arrays, for_loops_basic, conditionals
---
An airport maintenance crew records runway pavement temperature (in Celsius)
over `5` hours: `[28.0, 35.0, 40.0, 40.0, 30.0]`. Import `numpy` under its
conventional alias `np`. Assign `pavement_temp` the array built from that list.
Using a for loop, compare each reading to the next. For each such pair, print
`heating fast` if the temperature rose by more than `5` degrees, `cooling` if
it fell, or `holding` otherwise.

```starter
# your code here
```

```expected
heating fast
holding
holding
cooling
```

```solution
import numpy as np

pavement_temp = np.array([28.0, 35.0, 40.0, 40.0, 30.0])
for i in range(len(pavement_temp) - 1):
    diff = pavement_temp[i + 1] - pavement_temp[i]
    if diff > 5:
        print("heating fast")
    elif diff < 0:
        print("cooling")
    else:
        print("holding")
```

```learn_more
For more information on accessing elements in NumPy arrays, see
Sections 5.2.6, 6.2.1, and 6.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
