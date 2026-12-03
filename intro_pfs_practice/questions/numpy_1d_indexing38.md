---
id: intro_pfs_practice.numpy_1d_indexing38
type: code
title: Classifying dam-reservoir inflow surges
teaches: numpy_1d_indexing
requires: numpy_1d_arrays, for_loops_basic, conditionals
---
A dam operator records reservoir inflow (in $\text{m}^3\text{/s}$) over `5`
days: `[40.0, 55.0, 50.0, 90.0, 92.0]`. Import `numpy` under its conventional
alias `np`. Assign `inflow` the array built from that list. Using a for loop,
compare each day's inflow to the next. For each such pair, print `surge` if
inflow rose by more than `20` $\text{m}^3\text{/s}$, `rise` if it rose by any
smaller amount, `drop` if it fell, or `flat` if it stayed exactly the same.

```starter
# your code here
```

```expected
rise
drop
surge
rise
```

```solution
import numpy as np

inflow = np.array([40.0, 55.0, 50.0, 90.0, 92.0])
for i in range(len(inflow) - 1):
    diff = inflow[i + 1] - inflow[i]
    if diff > 20:
        print("surge")
    elif diff > 0:
        print("rise")
    elif diff < 0:
        print("drop")
    else:
        print("flat")
```

```learn_more
For more information on accessing elements in NumPy arrays, see
Sections 5.2.6, 6.2.1, and 6.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
