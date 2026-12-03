---
id: intro_pfs_practice.file_io_csv20
type: code
title: Loading every numeric column of a field-trial CSV into a 2-D array
teaches: file_io_csv
requires: file_io_text, numpy_2d_arrays, type_conversion
---
A field trial logs three columns per line: plot, fertilizer, and yield.
Using `with`, write these four lines to a file named `"field_full.csv"`:
`"plot,fertilizer,yield\n"`, `"1,20,45\n"`, `"2,40,58\n"`, and
`"3,60,65\n"`. Import `numpy` under its conventional alias `np`. Read
`"field_full.csv"` back with `f.readlines()`, then slice off the header
with `lines[1:]`, assigning the result `data_lines`. Build a list of
lists, `rows`: for each line of `data_lines`, `.strip()` and
`.split(",")` it into `parts`, build a list `row` by converting *every*
entry of `parts` to a `float` (not just one column this time), then
append `row` to `rows`. Assign `data` the array `np.array(rows)` and
print it.

```starter
# your code here
```

```expected
[[ 1. 20. 45.]
 [ 2. 40. 58.]
 [ 3. 60. 65.]]
```

```solution
import numpy as np

with open("field_full.csv", "w") as f:
    f.write("plot,fertilizer,yield\n")
    f.write("1,20,45\n")
    f.write("2,40,58\n")
    f.write("3,60,65\n")

with open("field_full.csv") as f:
    lines = f.readlines()

data_lines = lines[1:]

rows = []
for line in data_lines:
    parts = line.strip().split(",")
    row = []
    for p in parts:
        row.append(float(p))
    rows.append(row)

data = np.array(rows)
print(data)
```

```learn_more
For more information on reading and writing text files, see
Chapter 9 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
