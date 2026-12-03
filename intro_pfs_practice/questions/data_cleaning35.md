---
id: intro_pfs_practice.data_cleaning35
type: code
title: Replacing a sentinel value in place with a for loop in a bearing log
teaches: data_cleaning
requires: numpy_1d_indexing
---
A bearing-temperature sensor records `5` readings, logging `-999`
whenever it fails to take a real measurement: `[60.0, -999, 58.5, -999,
62.0]`. Import `numpy` under its conventional alias `np`. Assign
`bearing_temp` the array built from that list. Using a `for` loop (not
boolean-mask assignment this time), replace every `-999` entry with `0`,
in place, then print `bearing_temp`.

```starter
# your code here
```

```expected
[60.   0.  58.5  0.  62. ]
```

```solution
import numpy as np

bearing_temp = np.array([60.0, -999, 58.5, -999, 62.0])

for i in range(len(bearing_temp)):
    if bearing_temp[i] == -999:
        bearing_temp[i] = 0

print(bearing_temp)
```
