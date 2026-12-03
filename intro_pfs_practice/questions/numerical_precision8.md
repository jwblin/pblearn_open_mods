---
id: intro_pfs_practice.numerical_precision8
type: code
title: Tightening a distance closeness check's tolerance with keyword arguments
teaches: numerical_precision
requires: numeric_types, arithmetic, modules_imports, keyword_arguments
---
Two distance readings are `a = 2.0000001` and `b = 2.0`. Numpy's dedicated function for checking closeness is, by default, lenient enough to call these close, but a stricter check is needed here: treat them as different unless they differ by less than `1e-9` in absolute terms, with no relative allowance at all. Import `numpy` under its conventional alias `np`. Print whether `a` and `b` meet that stricter standard, passing both tolerances to that same function as keyword arguments.

```starter
# your code here
```

```expected
False
```

```solution
import numpy as np

a = 2.0000001
b = 2.0
print(np.isclose(a, b, rtol=0, atol=1e-9))
```
