---
id: intro_pfs_practice.file_io_csv19
type: code
title: Loading every numeric column of a seismic CSV into a 2-D array
teaches: file_io_csv
requires: file_io_text, numpy_2d_arrays, type_conversion
---
A seismic catalog logs three columns per line: event, depth, and
magnitude. Using `with`, write these four lines to a file named
`"quakes_full.csv"`: `"event,depth,magnitude\n"`, `"1,12,3.1\n"`,
`"2,45,4.2\n"`, and `"3,8,2.8\n"`. Import `numpy` under its conventional
alias `np`. Read `"quakes_full.csv"` back with `f.readlines()`, then
slice off the header with `lines[1:]`, assigning the result
`data_lines`. Build a list of lists, `rows`: for each line of
`data_lines`, `.strip()` and `.split(",")` it into `parts`, build a list
`row` by converting *every* entry of `parts` to a `float` (not just one
column this time), then append `row` to `rows`. Assign `data` the array
`np.array(rows)` and print it.

```starter
# your code here
```

```expected
[[ 1.  12.   3.1]
 [ 2.  45.   4.2]
 [ 3.   8.   2.8]]
```

```solution
import numpy as np

with open("quakes_full.csv", "w") as f:
    f.write("event,depth,magnitude\n")
    f.write("1,12,3.1\n")
    f.write("2,45,4.2\n")
    f.write("3,8,2.8\n")

with open("quakes_full.csv") as f:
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
