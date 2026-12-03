---
id: intro_pfs_practice.file_io_csv22
type: code
title: Indexing a single cell of a CSV-loaded ore-grade grid
teaches: file_io_csv
requires: file_io_text, numpy_2d_arrays, type_conversion
---
A mining survey records ore grade across a 3-row, 3-column grid of drill
samples. Using `with`, write `"2.1,3.5,1.8\n4.2,2.9,3.1\n1.5,4.8,2.3\n"`
to a file named `"ore_grid.csv"`. Import `numpy` under its conventional
alias `np`. Read `"ore_grid.csv"` back with `f.readlines()`. Build a
list of lists, `rows`: for each line, `.strip()` and `.split(",")` it
into `parts`, build a list `row` by converting each entry of `parts` to
a `float`, then append `row` to `rows`. Assign `grid` the array
`np.array(rows)`. Using numpy's comma notation, print the single reading
at row index `2`, column index `1`.

```starter
# your code here
```

```expected
4.8
```

```solution
import numpy as np

with open("ore_grid.csv", "w") as f:
    f.write("2.1,3.5,1.8\n4.2,2.9,3.1\n1.5,4.8,2.3\n")

with open("ore_grid.csv") as f:
    lines = f.readlines()

rows = []
for line in lines:
    parts = line.strip().split(",")
    row = []
    for p in parts:
        row.append(float(p))
    rows.append(row)

grid = np.array(rows)
print(grid[2, 1])
```

```learn_more
For more information on reading and writing text files, see
Chapter 9 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
