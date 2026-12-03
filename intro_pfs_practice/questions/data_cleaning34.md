---
id: intro_pfs_practice.data_cleaning34
type: code
title: Replacing a sentinel value in place with a for loop in a gas log
teaches: data_cleaning
requires: numpy_1d_indexing
---
A gas sensor records `5` readings, logging `-999` whenever it fails to
take a real measurement: `[5.1, -999, 4.8, -999, 5.5]`. Import `numpy`
under its conventional alias `np`. Assign `gas` the array built from
that list. Using a `for` loop (not boolean-mask assignment this time),
replace every `-999` entry with `0`, in place, then print `gas`.

```starter
# your code here
```

```expected
[5.1 0.  4.8 0.  5.5]
```

```solution
import numpy as np

gas = np.array([5.1, -999, 4.8, -999, 5.5])

for i in range(len(gas)):
    if gas[i] == -999:
        gas[i] = 0

print(gas)
```
