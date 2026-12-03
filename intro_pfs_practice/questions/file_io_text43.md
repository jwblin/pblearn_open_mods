---
id: intro_pfs_practice.file_io_text43
type: code
title: Filtering online wells and joining their labels
teaches: file_io_text
requires: strings, for_loops_basic, lists, string_methods
---
Using `with`, write three lines to a file named "well_status.txt":
"online,Well 1\n", "offline,Well 2\n", and "online,Well 3\n" (each line
pairs a status with a device label). Read "well_status.txt" back, and
build a new list, `active_labels`, of just the labels whose status is
exactly "online". Combine `active_labels` into a single string with ", "
between entries, and write the result (with no trailing newline) to a
new file, "online_wells.txt". Read that file back and print its
contents.

```starter
# your code here
```

```expected
Well 1, Well 3
```

```solution
with open("well_status.txt", "w") as f:
    f.write("online,Well 1\n")
    f.write("offline,Well 2\n")
    f.write("online,Well 3\n")

with open("well_status.txt") as f:
    lines = f.readlines()

active_labels = []
for line in lines:
    parts = line.strip().split(",")
    status = parts[0]
    label = parts[1]
    if status == "online":
        active_labels.append(label)

with open("online_wells.txt", "w") as f:
    f.write(", ".join(active_labels))

with open("online_wells.txt") as f:
    print(f.read())
```

```learn_more
For more information on reading and writing text files, see
Chapter 9 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
