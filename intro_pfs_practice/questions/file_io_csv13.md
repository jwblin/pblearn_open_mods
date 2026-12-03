---
id: intro_pfs_practice.file_io_csv13
type: code
title: Skipping a header row to extract a crop-yield column
teaches: file_io_csv
requires: file_io_text, numpy_1d_arrays, type_conversion
---
A field trial logs three columns per line: plot, fertilizer, and yield.
Using `with`, write these four lines to a file named
`"field_trial.csv"`: `"plot,fertilizer,yield\n"`, `"1,20,45\n"`,
`"2,40,58\n"`, and `"3,60,65\n"`. Import `numpy` under its conventional
alias `np`. Read `"field_trial.csv"` back with `f.readlines()`, then
slice off the header with `lines[1:]`, assigning the result
`data_lines`. Build a list, `values`, by `.strip()`-ing and
`.split(",")`-ing each line of `data_lines` into `parts`, then
converting `parts[2]` (the yield column) to a `float`. Assign `yield_bu`
the array `np.array(values)` and print it.

```starter
# your code here
```

```expected
[45. 58. 65.]
```

```solution
import numpy as np

with open("field_trial.csv", "w") as f:
    f.write("plot,fertilizer,yield\n")
    f.write("1,20,45\n")
    f.write("2,40,58\n")
    f.write("3,60,65\n")

with open("field_trial.csv") as f:
    lines = f.readlines()

data_lines = lines[1:]

values = []
for line in data_lines:
    parts = line.strip().split(",")
    values.append(float(parts[2]))

yield_bu = np.array(values)
print(yield_bu)
```

```learn_more
For more information on reading and writing text files, see
Chapter 9 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
