---
id: intro_pfs_practice.numpy_1d_indexing43
type: code
title: Classifying tunnel-ventilation airflow changes
teaches: numpy_1d_indexing
requires: numpy_1d_arrays, for_loops_basic, conditionals
---
A tunnel-ventilation engineer records airflow speed (in m/s) at `5` successive
checkpoints: `[2.0, 2.0, 3.5, 1.0, 1.0]`. Import `numpy` under its conventional
alias `np`. Assign `airflow` the array built from that list. Using a for loop,
compare each checkpoint's speed to the next. For each such pair, print
`increasing` if it rose, `decreasing` if it fell, or `constant` if it stayed
the same.

```starter
# your code here
```

```expected
constant
increasing
decreasing
constant
```

```solution
import numpy as np

airflow = np.array([2.0, 2.0, 3.5, 1.0, 1.0])
for i in range(len(airflow) - 1):
    diff = airflow[i + 1] - airflow[i]
    if diff > 0:
        print("increasing")
    elif diff < 0:
        print("decreasing")
    else:
        print("constant")
```

```learn_more
For more information on accessing elements in NumPy arrays, see
Sections 5.2.6, 6.2.1, and 6.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
