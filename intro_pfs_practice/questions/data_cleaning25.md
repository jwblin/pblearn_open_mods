---
id: intro_pfs_practice.data_cleaning25
type: code
title: Counting missing readings with a for loop in a dosage log
teaches: data_cleaning
requires: numpy_1d_indexing
---
A dosimeter records `5` readings, logging `-999` whenever it fails to
take a real measurement: `[2.1, -999, 3.4, -999, 2.8]`. Import `numpy`
under its conventional alias `np`. Assign `dosage` the array built from
that list. Using a `for` loop (not a boolean mask this time), count how
many entries equal `-999`, and print the count.

```starter
# your code here
```

```expected
2
```

```solution
import numpy as np

dosage = np.array([2.1, -999, 3.4, -999, 2.8])

missing_count = 0
for i in range(len(dosage)):
    if dosage[i] == -999:
        missing_count += 1

print(missing_count)
```
