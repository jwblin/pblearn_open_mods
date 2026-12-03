---
id: intro_pfs_practice.file_io_csv16
type: code
title: Reading a multi-row, multi-column CSV of titration readings
teaches: file_io_csv
requires: file_io_text, numpy_2d_arrays, type_conversion
---
A titration log records two rows of three pH readings each. Using
`with`, write `"3.2,3.8,4.5\n6.8,7.1,7.4\n"` to a file named
`"titration_grid.csv"`. Import `numpy` under its conventional alias
`np`. Read `"titration_grid.csv"` back with `f.readlines()`. Build a
list of lists, `rows`: for each line, `.strip()` and `.split(",")` it
into `parts`, build a list `row` by converting each entry of `parts` to
a `float`, then append `row` to `rows`. Assign `ph_grid` the array
`np.array(rows)` and print it.

```starter
# your code here
```

```expected
[[3.2 3.8 4.5]
 [6.8 7.1 7.4]]
```

```solution
import numpy as np

with open("titration_grid.csv", "w") as f:
    f.write("3.2,3.8,4.5\n6.8,7.1,7.4\n")

with open("titration_grid.csv") as f:
    lines = f.readlines()

rows = []
for line in lines:
    parts = line.strip().split(",")
    row = []
    for p in parts:
        row.append(float(p))
    rows.append(row)

ph_grid = np.array(rows)
print(ph_grid)
```

```learn_more
For more information on reading and writing text files, see
Chapter 9 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
