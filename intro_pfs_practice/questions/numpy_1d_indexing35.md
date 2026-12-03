---
id: intro_pfs_practice.numpy_1d_indexing35
type: code
title: Classifying vineyard-frost-risk temperature swings
teaches: numpy_1d_indexing
requires: numpy_1d_arrays, for_loops_basic, conditionals
---
A viticulturist records overnight low temperatures (in Celsius) over `5`
nights: `[4.0, 2.0, 2.0, -1.0, 3.0]`. Import `numpy` under its conventional
alias `np`. Assign `lows` the array built from that list. Using a for loop,
compare each night's low to the next night's. For each such pair, print
`warming` if it rose, `cooling` if it fell, or `unchanged` if it stayed the
same.

```starter
# your code here
```

```expected
cooling
unchanged
cooling
warming
```

```solution
import numpy as np

lows = np.array([4.0, 2.0, 2.0, -1.0, 3.0])
for i in range(len(lows) - 1):
    diff = lows[i + 1] - lows[i]
    if diff > 0:
        print("warming")
    elif diff < 0:
        print("cooling")
    else:
        print("unchanged")
```

```learn_more
For more information on accessing elements in NumPy arrays, see
Sections 5.2.6, 6.2.1, and 6.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
