---
id: intro_pfs_practice.file_io_csv18
type: code
title: Loading every numeric column of a dosage CSV into a 2-D array
teaches: file_io_csv
requires: file_io_text, numpy_2d_arrays, type_conversion
---
A pharmacology trial logs three columns per line: subject, dose, and
response. Using `with`, write these four lines to a file named
`"trial_full.csv"`: `"subject,dose,response\n"`, `"1,10,0.2\n"`,
`"2,20,0.5\n"`, and `"3,30,0.8\n"`. Import `numpy` under its
conventional alias `np`. Read `"trial_full.csv"` back with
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
[[ 1.  10.   0.2]
 [ 2.  20.   0.5]
 [ 3.  30.   0.8]]
```

```solution
import numpy as np

with open("trial_full.csv", "w") as f:
    f.write("subject,dose,response\n")
    f.write("1,10,0.2\n")
    f.write("2,20,0.5\n")
    f.write("3,30,0.8\n")

with open("trial_full.csv") as f:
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
