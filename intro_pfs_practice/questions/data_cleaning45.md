---
id: intro_pfs_practice.data_cleaning45
type: code
title: Selecting only the valid readings with a for loop in a sap-sugar log
teaches: data_cleaning
requires: numpy_1d_indexing
---
A refractometer logs a reading of `-999` whenever it fails to take a
real measurement, over `5` readings: `[18.0, -999, 20.5, -999, 19.0]`.
Import `numpy` under its conventional alias `np`. Assign `brix` the
array built from that list. Using a `for` loop (not boolean-mask
indexing this time), build and print an array holding only the entries
that aren't the sentinel value `-999`.

```starter
# your code here
```

```expected
[18.  20.5 19. ]
```

```solution
import numpy as np

brix = np.array([18.0, -999, 20.5, -999, 19.0])

valid_list = []
for i in range(len(brix)):
    if brix[i] != -999:
        valid_list.append(brix[i])

valid = np.array(valid_list)
print(valid)
```
