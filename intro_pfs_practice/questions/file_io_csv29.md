---
id: intro_pfs_practice.file_io_csv29
type: code
title: Labeling torque values and writing them back with writelines()
teaches: file_io_csv
requires: file_io_text, numpy_1d_arrays, type_conversion
---
A torque wrench records three calibration readings. Using `with`, write
`"12.0\n28.5\n35.2\n"` to a file named `"torque_vals.csv"`. Import
`numpy` under its conventional alias `np`. Read `"torque_vals.csv"` back
with `f.readlines()`, building `values` by converting each `.strip()`'d
line to a `float`, and assign `torque` the array `np.array(values)`.
Build a list, `out_lines`: for each entry `v` of `torque`, append the
string `str(v) + " Nm\\n"` (the value followed by a space, `"Nm"`, and a
newline). Without using `with`, assign `f` the result of
`open("torque_labeled.csv", "w")`, write every entry of `out_lines` in
one call using `f.writelines(out_lines)`, and call `f.close()`. Finally,
open `"torque_labeled.csv"` for reading and print its contents.

```starter
# your code here
```

```expected
12.0 Nm
28.5 Nm
35.2 Nm
```

```solution
import numpy as np

with open("torque_vals.csv", "w") as f:
    f.write("12.0\n28.5\n35.2\n")

with open("torque_vals.csv") as f:
    lines = f.readlines()

values = []
for line in lines:
    values.append(float(line.strip()))

torque = np.array(values)

out_lines = []
for v in torque:
    out_lines.append(str(v) + " Nm\n")

f = open("torque_labeled.csv", "w")
f.writelines(out_lines)
f.close()

with open("torque_labeled.csv") as f:
    print(f.read())
```

```learn_more
For more information on reading and writing text files, see
Chapter 9 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
