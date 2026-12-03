---
id: intro_pfs_practice.file_io_csv25
type: code
title: Reporting the shape of a CSV-loaded dosage matrix
teaches: file_io_csv
requires: file_io_text, numpy_2d_arrays, type_conversion
---
A pharmacology board records 2 rows of 4 dose readings each. Using
`with`, write `"10,20,30,40\n15,25,35,45\n"` to a file named
`"dose_matrix.csv"`. Import `numpy` under its conventional alias `np`.
Read `"dose_matrix.csv"` back with `f.readlines()`. Build a list of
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

with open("dose_matrix.csv", "w") as f:
    f.write("10,20,30,40\n15,25,35,45\n")

with open("dose_matrix.csv") as f:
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
