---
id: intro_pfs_practice.file_io_csv26
type: code
title: Reporting the shape of a CSV-loaded antenna-array matrix
teaches: file_io_csv
requires: file_io_text, numpy_2d_arrays, type_conversion
---
A phased array records 2 rows of 4 gain readings each. Using `with`,
write `"5,6,7,8\n9,10,11,12\n"` to a file named `"gain_matrix.csv"`.
Import `numpy` under its conventional alias `np`. Read
`"gain_matrix.csv"` back with `f.readlines()`. Build a list of lists,
`rows`: for each line, `.strip()` and `.split(",")` it into `parts`,
build a list `row` by converting each entry of `parts` to a `float`,
then append `row` to `rows`. Assign `matrix` the array `np.array(rows)`
and print its shape.

```starter
# your code here
```

```expected
(2, 4)
```

```solution
import numpy as np

with open("gain_matrix.csv", "w") as f:
    f.write("5,6,7,8\n9,10,11,12\n")

with open("gain_matrix.csv") as f:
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
