---
id: intro_pfs_practice.file_io_csv14
type: code
title: Reading a multi-row, multi-column CSV of strain readings
teaches: file_io_csv
requires: file_io_text, numpy_2d_arrays, type_conversion
---
A sensor grid records two rows of three strain readings each. Using
`with`, write `"12,15,18\n9,11,13\n"` to a file named `"strain.csv"`.
Import `numpy` under its conventional alias `np`. Read `"strain.csv"`
back with `f.readlines()`. Build a list of lists, `rows`: for each line,
`.strip()` and `.split(",")` it into `parts`, build a list `row` by
converting each entry of `parts` to a `float`, then append `row` to
`rows`. Assign `strain` the array `np.array(rows)` and print it.

```starter
# your code here
```

```expected
[[12. 15. 18.]
 [ 9. 11. 13.]]
```

```solution
import numpy as np

with open("strain.csv", "w") as f:
    f.write("12,15,18\n9,11,13\n")

with open("strain.csv") as f:
    lines = f.readlines()

rows = []
for line in lines:
    parts = line.strip().split(",")
    row = []
    for p in parts:
        row.append(float(p))
    rows.append(row)

strain = np.array(rows)
print(strain)
```

```learn_more
For more information on reading and writing text files, see
Chapter 9 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
