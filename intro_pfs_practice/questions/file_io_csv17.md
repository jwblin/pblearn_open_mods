---
id: intro_pfs_practice.file_io_csv17
type: code
title: Reading a multi-row, multi-column CSV of tremor readings
teaches: file_io_csv
requires: file_io_text, numpy_2d_arrays, type_conversion
---
A seismograph array records two rows of three amplitude readings each.
Using `with`, write `"0.2,0.5,0.3\n0.8,0.6,0.4\n"` to a file named
`"tremor_grid.csv"`. Import `numpy` under its conventional alias `np`.
Read `"tremor_grid.csv"` back with `f.readlines()`. Build a list of
lists, `rows`: for each line, `.strip()` and `.split(",")` it into
`parts`, build a list `row` by converting each entry of `parts` to a
`float`, then append `row` to `rows`. Assign `tremor` the array
`np.array(rows)` and print it.

```starter
# your code here
```

```expected
[[0.2 0.5 0.3]
 [0.8 0.6 0.4]]
```

```solution
import numpy as np

with open("tremor_grid.csv", "w") as f:
    f.write("0.2,0.5,0.3\n0.8,0.6,0.4\n")

with open("tremor_grid.csv") as f:
    lines = f.readlines()

rows = []
for line in lines:
    parts = line.strip().split(",")
    row = []
    for p in parts:
        row.append(float(p))
    rows.append(row)

tremor = np.array(rows)
print(tremor)
```

```learn_more
For more information on reading and writing text files, see
Chapter 9 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
