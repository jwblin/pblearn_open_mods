---
id: intro_pfs_practice.data_cleaning44
type: code
title: Selecting only the valid readings with a for loop in a pulse-rate log
teaches: data_cleaning
requires: numpy_1d_indexing
---
A pulse-oximeter logs a reading of `-999` whenever it fails to take a
real measurement, over `5` readings: `[72.0, -999, 68.0, -999, 75.0]`.
Import `numpy` under its conventional alias `np`. Assign `pulse` the
array built from that list. Using a `for` loop (not boolean-mask
indexing this time), build and print an array holding only the entries
that aren't the sentinel value `-999`.

```starter
# your code here
```

```expected
[72. 68. 75.]
```

```solution
import numpy as np

pulse = np.array([72.0, -999, 68.0, -999, 75.0])

valid_list = []
for i in range(len(pulse)):
    if pulse[i] != -999:
        valid_list.append(pulse[i])

valid = np.array(valid_list)
print(valid)
```
