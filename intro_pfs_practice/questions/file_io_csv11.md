---
id: intro_pfs_practice.file_io_csv11
type: code
title: Skipping a header row to extract a dosage column
teaches: file_io_csv
requires: file_io_text, numpy_1d_arrays, type_conversion
---
A pharmacology trial logs three columns per line: subject, dose, and
response. Using `with`, write these four lines to a file named
`"trial.csv"`: `"subject,dose,response\n"`, `"1,10,0.2\n"`,
`"2,20,0.5\n"`, and `"3,30,0.8\n"`. Import `numpy` under its
conventional alias `np`. Read `"trial.csv"` back with `f.readlines()`,
then slice off the header with `lines[1:]`, assigning the result
`data_lines`. Build a list, `values`, by `.strip()`-ing and
`.split(",")`-ing each line of `data_lines` into `parts`, then
converting `parts[1]` (the dose column) to a `float`. Assign `dose` the
array `np.array(values)` and print it.

```starter
# your code here
```

```expected
[10. 20. 30.]
```

```solution
import numpy as np

with open("trial.csv", "w") as f:
    f.write("subject,dose,response\n")
    f.write("1,10,0.2\n")
    f.write("2,20,0.5\n")
    f.write("3,30,0.8\n")

with open("trial.csv") as f:
    lines = f.readlines()

data_lines = lines[1:]

values = []
for line in data_lines:
    parts = line.strip().split(",")
    values.append(float(parts[1]))

dose = np.array(values)
print(dose)
```

```learn_more
For more information on reading and writing text files, see
Chapter 9 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
