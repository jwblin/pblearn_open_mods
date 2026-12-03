---
id: intro_pfs_practice.file_io_csv27
type: code
title: Reporting the shape of a CSV-loaded tremor matrix
teaches: file_io_csv
requires: file_io_text, numpy_2d_arrays, type_conversion
---
A seismograph network records 2 rows of 4 amplitude readings each. Using
`with`, write `"0.2,0.5,0.3,0.6\n0.8,0.6,0.4,0.7\n"` to a file named
`"tremor_matrix.csv"`. Import `numpy` under its conventional alias `np`.
Read `"tremor_matrix.csv"` back with `f.readlines()`. Build a list of
lists, `rows`: for each line, `.strip()` and `.split(",")` it into
`parts`, build a list `row` by converting each entry of `parts` to a
`float`, then append `row` to `rows`. Assign `matrix` the array
`np.array(rows)` and print its shape.

```starter
# your code here
```

```expected
(2, 4)
```

```solution
import numpy as np

with open("tremor_matrix.csv", "w") as f:
    f.write("0.2,0.5,0.3,0.6\n0.8,0.6,0.4,0.7\n")

with open("tremor_matrix.csv") as f:
    lines = f.readlines()

rows = []
for line in lines:
    parts = line.strip().split(",")
    row = []
    for p in parts:
        row.append(float(p))
    rows.append(row)

matrix = np.array(rows)
print(matrix.shape)
```

```learn_more
For more information on reading and writing text files, see
Chapter 9 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
