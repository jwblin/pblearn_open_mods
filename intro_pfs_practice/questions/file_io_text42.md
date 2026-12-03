---
id: intro_pfs_practice.file_io_text42
type: code
title: Filtering calibrated instruments and joining their labels
teaches: file_io_text
requires: strings, for_loops_basic, lists, string_methods
---
Using `with`, write four lines to a file named "instruments.txt":
"calibrated,Spectrometer A\n", "pending,Spectrometer B\n",
"calibrated,Balance C\n", and "pending,Balance D\n" (each line pairs a
status with a device label). Read "instruments.txt" back, and build a
new list, `active_labels`, of just the labels whose status is exactly
"calibrated". Combine `active_labels` into a single string with " | "
between entries, and write the result (with no trailing newline) to a
new file, "calibrated_instruments.txt". Read that file back and print
its contents.

```starter
# your code here
```

```expected
Spectrometer A | Balance C
```

```solution
with open("instruments.txt", "w") as f:
    f.write("calibrated,Spectrometer A\n")
    f.write("pending,Spectrometer B\n")
    f.write("calibrated,Balance C\n")
    f.write("pending,Balance D\n")

with open("instruments.txt") as f:
    lines = f.readlines()

active_labels = []
for line in lines:
    parts = line.strip().split(",")
    status = parts[0]
    label = parts[1]
    if status == "calibrated":
        active_labels.append(label)

with open("calibrated_instruments.txt", "w") as f:
    f.write(" | ".join(active_labels))

with open("calibrated_instruments.txt") as f:
    print(f.read())
```

```learn_more
For more information on reading and writing text files, see
Chapter 9 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
