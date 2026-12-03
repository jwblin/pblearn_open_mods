---
id: intro_pfs_practice.file_io_csv35
type: code
title: Writing a header plus a yield column in one writelines() call
teaches: file_io_csv
requires: file_io_text, numpy_1d_arrays, type_conversion
---
A reactor log records a batch id alongside its yield. Using `with`,
write `"id,yield\n1,70\n2,72\n3,68\n"` to a file named
`"yield_full.csv"`. Import `numpy` under its conventional alias `np`.
Read `"yield_full.csv"` back with `f.readlines()`, then slice off the
header with `lines[1:]`, assigning the result `data_lines`. Build a
list, `values`, by `.strip()`-ing and `.split(",")`-ing each line of
`data_lines` into `parts`, then converting `parts[1]` to a `float`.
Assign `yield_array` the array `np.array(values)`. Build a list,
`new_lines`, that starts as `["yield\n"]`; for each entry `v` of
`yield_array`, append the string `str(v) + "\n"`. Without using `with`,
assign `f` the result of `open("yield_only.csv", "w")`, write every
entry of `new_lines` in one call using `f.writelines(new_lines)`, and
call `f.close()`. Finally, open `"yield_only.csv"` for reading and print
its contents.

```starter
# your code here
```

```expected
yield
70.0
72.0
68.0
```

```solution
import numpy as np

with open("yield_full.csv", "w") as f:
    f.write("id,yield\n")
    f.write("1,70\n")
    f.write("2,72\n")
    f.write("3,68\n")

with open("yield_full.csv") as f:
    lines = f.readlines()

data_lines = lines[1:]

values = []
for line in data_lines:
    parts = line.strip().split(",")
    values.append(float(parts[1]))

yield_array = np.array(values)

new_lines = ["yield\n"]
for v in yield_array:
    new_lines.append(str(v) + "\n")

f = open("yield_only.csv", "w")
f.writelines(new_lines)
f.close()

with open("yield_only.csv") as f:
    print(f.read())
```

```learn_more
For more information on reading and writing text files, see
Chapter 9 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
