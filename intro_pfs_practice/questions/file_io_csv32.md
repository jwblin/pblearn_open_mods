---
id: intro_pfs_practice.file_io_csv32
type: code
title: Writing one row of a titration grid back out with writelines()
teaches: file_io_csv
requires: file_io_text, numpy_2d_arrays, type_conversion
---
A titration log records two rows of three pH readings each. Using
`with`, write `"3.2,3.8,4.5\n6.8,7.1,7.4\n"` to a file named
`"titration_grid2.csv"`. Import `numpy` under its conventional alias
`np`. Read `"titration_grid2.csv"` back with `f.readlines()`. Build a
list of lists, `rows`: for each line, `.strip()` and `.split(",")` it
into `parts`, build a list `row` by converting each entry of `parts` to
a `float`, then append `row` to `rows`. Assign `grid` the array
`np.array(rows)`, and `first_row` the array `grid[0]`. Build a list,
`out_lines`: for each entry `v` of `first_row`, append the string
`str(v) + "\n"`. Without using `with`, assign `f` the result of
`open("titration_row.csv", "w")`, write every entry of `out_lines` in
one call using `f.writelines(out_lines)`, and call `f.close()`. Finally,
open `"titration_row.csv"` for reading and print its contents.

```starter
# your code here
```

```expected
3.2
3.8
4.5
```

```solution
import numpy as np

with open("titration_grid2.csv", "w") as f:
    f.write("3.2,3.8,4.5\n6.8,7.1,7.4\n")

with open("titration_grid2.csv") as f:
    lines = f.readlines()

rows = []
for line in lines:
    parts = line.strip().split(",")
    row = []
    for p in parts:
        row.append(float(p))
    rows.append(row)

grid = np.array(rows)
first_row = grid[0]

out_lines = []
for v in first_row:
    out_lines.append(str(v) + "\n")

f = open("titration_row.csv", "w")
f.writelines(out_lines)
f.close()

with open("titration_row.csv") as f:
    print(f.read())
```

```learn_more
For more information on reading and writing text files, see
Chapter 9 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
