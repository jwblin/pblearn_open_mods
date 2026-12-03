---
id: intro_pfs_practice.modules_imports18
type: code
title: Importing matplotlib.pyplot under its conventional alias
teaches: modules_imports
requires: variables
---
Import matplotlib's plotting module, `matplotlib.pyplot` under its conventional alias `plt`. Print `plt.__name__` to confirm the import worked.

```starter
# your code here
```

```expected
matplotlib.pyplot
```

```solution
import matplotlib.pyplot as plt

print(plt.__name__)
```

```learn_more
For more information on importing modules, see Section 3.2.2 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
