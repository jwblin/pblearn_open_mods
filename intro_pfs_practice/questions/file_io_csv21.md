---
id: intro_pfs_practice.file_io_csv21
type: code
title: Loading every numeric column of a wind CSV into a 2-D array
teaches: file_io_csv
requires: file_io_text, numpy_2d_arrays, type_conversion
---
A weather station logs three columns per line: time, speed, and
direction. Using `with`, write these four lines to a file named
`"wind_full.csv"`: `"time,speed,direction\n"`, `"0,5.0,180\n"`,
`"1,8.5,190\n"`, and `"2,12.0,200\n"`. Import `numpy` under its
conventional alias `np`. Read `"wind_full.csv"` back with
`f.readlines()`, then slice off the header with `lines[1:]`, assigning
the result `data_lines`. Build a list of lists, `rows`: for each line of
`data_lines`, `.strip()` and `.split(",")` it into `parts`, build a list
`row` by converting *every* entry of `parts` to a `float` (not just one
column this time), then append `row` to `rows`. Assign `data` the array
`np.array(rows)` and print it.

```starter
# your code here
```

```expected
[[  0.    5.  180. ]
 [  1.    8.5 190. ]
 [  2.   12.  200. ]]
```

```solution
import numpy as np

with open("wind_full.csv", "w") as f:
    f.write("time,speed,direction\n")
    f.write("0,5.0,180\n")
    f.write("1,8.5,190\n")
    f.write("2,12.0,200\n")

with open("wind_full.csv") as f:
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
