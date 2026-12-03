---
id: intro_pfs_practice.file_io_csv15
type: code
title: Reading a multi-row, multi-column CSV of antenna-gain readings
teaches: file_io_csv
requires: file_io_text, numpy_2d_arrays, type_conversion
---
A phased array records two rows of three gain readings each. Using
`with`, write `"5,6,7\n8,9,10\n"` to a file named `"gain_grid.csv"`.
Import `numpy` under its conventional alias `np`. Read `"gain_grid.csv"`
back with `f.readlines()`. Build a list of lists, `rows`: for each line,
`.strip()` and `.split(",")` it into `parts`, build a list `row` by
converting each entry of `parts` to a `float`, then append `row` to
`rows`. Assign `gain` the array `np.array(rows)` and print it.

```starter
# your code here
```

```expected
[[ 5.  6.  7.]
 [ 8.  9. 10.]]
```

```solution
import numpy as np

with open("gain_grid.csv", "w") as f:
    f.write("5,6,7\n8,9,10\n")

with open("gain_grid.csv") as f:
    lines = f.readlines()

rows = []
for line in lines:
    parts = line.strip().split(",")
    row = []
    for p in parts:
        row.append(float(p))
    rows.append(row)

gain = np.array(rows)
print(gain)
```

```learn_more
For more information on reading and writing text files, see
Chapter 9 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
