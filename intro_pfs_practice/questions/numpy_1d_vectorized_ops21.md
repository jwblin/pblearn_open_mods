---
id: intro_pfs_practice.numpy_1d_vectorized_ops21
type: code
title: Packing harvested apples into full crates
teaches: numpy_1d_vectorized_ops
requires: numpy_1d_arrays, arithmetic
---
An orchard records `4` bins' apple counts: `[143, 87, 212, 58]`. Each shipping
crate holds exactly `20` apples, and any leftover apples that don't fill a
whole crate are set aside. Floor division (dividing, then rounding down to the
nearest whole number, discarding any remainder -- for example, `47`
floor-divided by `20` gives `2`, not `2.35`) applied to the whole array at
once, with no explicit loop, gives the number of full crates each bin fills.
Import `numpy` under its conventional alias `np`. Assign `apples` the array
built from that list. Assign `crates` the result and print it.

```starter
# your code here
```

```expected
[ 7  4 10  2]
```

```solution
import numpy as np

apples = np.array([143, 87, 212, 58])
crates = apples // 20
print(crates)
```

```learn_more
For more information on basic NumPy arrays, see Sections 5.2.6,
6.2.1-6.2.3, and 9.2.2 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
