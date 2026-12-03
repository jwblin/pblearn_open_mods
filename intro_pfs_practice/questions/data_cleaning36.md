---
id: intro_pfs_practice.data_cleaning36
type: code
title: Replacing a sentinel value in place with a for loop in a salinity log
teaches: data_cleaning
requires: numpy_1d_indexing
---
A salinity probe records `5` readings, logging `-999` whenever it fails
to take a real measurement: `[34.0, -999, 33.5, -999, 35.0]`. Import
`numpy` under its conventional alias `np`. Assign `salinity2` the array
built from that list. Using a `for` loop (not boolean-mask assignment
this time), replace every `-999` entry with `0`, in place, then print
`salinity2`.

```starter
# your code here
```

```expected
[34.   0.  33.5  0.  35. ]
```

```solution
import numpy as np

salinity2 = np.array([34.0, -999, 33.5, -999, 35.0])

for i in range(len(salinity2)):
    if salinity2[i] == -999:
        salinity2[i] = 0

print(salinity2)
```
