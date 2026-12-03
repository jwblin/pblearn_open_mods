---
id: intro_pfs_practice.file_io_csv24
type: code
title: Indexing a single cell of a CSV-loaded humidity grid
teaches: file_io_csv
requires: file_io_text, numpy_2d_arrays, type_conversion
---
A greenhouse records humidity across a 3-row, 3-column grid of zones.
Using `with`, write `"55,38,62\n45,58,41\n65,50,35\n"` to a file named
`"humidity_grid.csv"`. Import `numpy` under its conventional alias `np`.
Read `"humidity_grid.csv"` back with `f.readlines()`. Build a list of
lists, `rows`: for each line, `.strip()` and `.split(",")` it into
`parts`, build a list `row` by converting each entry of `parts` to a
`float`, then append `row` to `rows`. Assign `grid` the array
`np.array(rows)`. Using numpy's comma notation, print the single reading
at row index `1`, column index `0`.

```starter
# your code here
```

```expected
45.0
```

```solution
import numpy as np

with open("humidity_grid.csv", "w") as f:
    f.write("55,38,62\n45,58,41\n65,50,35\n")

with open("humidity_grid.csv") as f:
    lines = f.readlines()

rows = []
for line in lines:
    parts = line.strip().split(",")
    row = []
    for p in parts:
        row.append(float(p))
    rows.append(row)

grid = np.array(rows)
print(grid[1, 0])
```

```learn_more
For more information on reading and writing text files, see
Chapter 9 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
