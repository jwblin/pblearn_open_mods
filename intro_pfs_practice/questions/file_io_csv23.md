---
id: intro_pfs_practice.file_io_csv23
type: code
title: Indexing a single cell of a CSV-loaded voltage grid
teaches: file_io_csv
requires: file_io_text, numpy_2d_arrays, type_conversion
---
An electronics bench records voltage across a 3-row, 3-column grid of
test points. Using `with`, write
`"3.3,5.0,3.3\n5.1,3.2,4.9\n3.6,4.4,5.2\n"` to a file named
`"voltage_grid.csv"`. Import `numpy` under its conventional alias `np`.
Read `"voltage_grid.csv"` back with `f.readlines()`. Build a list of
lists, `rows`: for each line, `.strip()` and `.split(",")` it into
`parts`, build a list `row` by converting each entry of `parts` to a
`float`, then append `row` to `rows`. Assign `grid` the array
`np.array(rows)`. Using numpy's comma notation, print the single reading
at row index `0`, column index `2`.

```starter
# your code here
```

```expected
3.3
```

```solution
import numpy as np

with open("voltage_grid.csv", "w") as f:
    f.write("3.3,5.0,3.3\n5.1,3.2,4.9\n3.6,4.4,5.2\n")

with open("voltage_grid.csv") as f:
    lines = f.readlines()

rows = []
for line in lines:
    parts = line.strip().split(",")
    row = []
    for p in parts:
        row.append(float(p))
    rows.append(row)

grid = np.array(rows)
print(grid[0, 2])
```

```learn_more
For more information on reading and writing text files, see
Chapter 9 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
