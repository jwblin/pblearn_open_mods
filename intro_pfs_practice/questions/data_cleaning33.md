---
id: intro_pfs_practice.data_cleaning33
type: code
title: Counting missing readings per column in a CSV-loaded tremor grid
teaches: data_cleaning
requires: file_io_csv, numpy_2d_indexing, type_conversion
---
A multi-channel recorder logs its readings to a CSV file, using `-999`
to mark a channel that failed. Using `with`, write
`"2,-999,3\n-999,5,-999\n6,4,-999\n"` to a file named
`"tremor_grid2.csv"`. Import `numpy` under its conventional alias `np`.
Read `"tremor_grid2.csv"` back and assign `grid2` the 2-D array of
floats it contains. Using nested `for` loops, count how many `-999`
entries each column has; build an array holding one count per column, in
column order, and print it.

```starter
# your code here
```

```expected
[1 1 2]
```

```solution
import numpy as np

with open("tremor_grid2.csv", "w") as f:
    f.write("2,-999,3\n-999,5,-999\n6,4,-999\n")

with open("tremor_grid2.csv") as f:
    lines = f.readlines()

rows = []
for line in lines:
    parts = line.strip().split(",")
    row = []
    for p in parts:
        row.append(float(p))
    rows.append(row)

grid2 = np.array(rows)

missing_per_col = []
for j in range(grid2.shape[1]):
    count = 0
    for i in range(grid2.shape[0]):
        if grid2[i, j] == -999:
            count += 1
    missing_per_col.append(count)

print(np.array(missing_per_col))
```
