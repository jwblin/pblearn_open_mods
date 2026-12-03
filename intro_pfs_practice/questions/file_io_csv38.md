---
id: intro_pfs_practice.file_io_csv38
type: code
title: Re-delimiting a humidity grid's rows with join(), then writelines()
teaches: file_io_csv
requires: file_io_text, numpy_2d_arrays, type_conversion
---
A greenhouse records two rows of three humidity readings each, comma-
delimited. Using `with`, write `"55,60,65\n45,50,55\n"` to a file named
`"humid_grid2.csv"`. Import `numpy` under its conventional alias `np`.
Read `"humid_grid2.csv"` back with `f.readlines()`. Build a list of
lists, `rows`: for each line, `.strip()` and `.split(",")` it into
`parts`, build a list `row` by converting each entry of `parts` to a
`float`, then append `row` to `rows`. Assign `grid` the array
`np.array(rows)`. Build a list, `out_lines`: for each `row` of `grid`,
build a list `row_strs` by converting every entry of `row` to a `str`,
then append `" ".join(row_strs) + "\n"` (the row re-delimited with
spaces instead of commas) to `out_lines`. Without using `with`, assign
`f` the result of `open("humid_spaced.csv", "w")`, write every entry of
`out_lines` in one call using `f.writelines(out_lines)`, and call
`f.close()`. Finally, open `"humid_spaced.csv"` for reading and print
its contents.

```starter
# your code here
```

```expected
55.0 60.0 65.0
45.0 50.0 55.0
```

```solution
import numpy as np

with open("humid_grid2.csv", "w") as f:
    f.write("55,60,65\n45,50,55\n")

with open("humid_grid2.csv") as f:
    lines = f.readlines()

rows = []
for line in lines:
    parts = line.strip().split(",")
    row = []
    for p in parts:
        row.append(float(p))
    rows.append(row)

grid = np.array(rows)

out_lines = []
for row in grid:
    row_strs = []
    for v in row:
        row_strs.append(str(v))
    out_lines.append(" ".join(row_strs) + "\n")

f = open("humid_spaced.csv", "w")
f.writelines(out_lines)
f.close()

with open("humid_spaced.csv") as f:
    print(f.read())
```

```learn_more
For more information on reading and writing text files, see
Chapter 9 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
