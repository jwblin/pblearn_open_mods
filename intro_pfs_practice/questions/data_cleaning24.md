---
id: intro_pfs_practice.data_cleaning24
type: code
title: Counting missing readings with a for loop in a tremor log
teaches: data_cleaning
requires: numpy_1d_indexing
---
A tremor sensor records `5` readings, logging `-999` whenever it fails
to take a real measurement: `[0.2, -999, 0.5, -999, 0.3]`. Import
`numpy` under its conventional alias `np`. Assign `tremor` the array
built from that list. Using a `for` loop (not a boolean mask this time),
count how many entries equal `-999`, and print the count.

```starter
# your code here
```

```expected
2
```

```solution
import numpy as np

tremor = np.array([0.2, -999, 0.5, -999, 0.3])

missing_count = 0
for i in range(len(tremor)):
    if tremor[i] == -999:
        missing_count += 1

print(missing_count)
```
