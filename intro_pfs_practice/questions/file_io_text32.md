---
id: intro_pfs_practice.file_io_text32
type: code
title: Reformatting comma-separated gauge records
teaches: file_io_text
requires: strings, for_loops_basic, lists, string_methods
---
Using `with`, write three lines to a file named "gauges.txt":
"G1,strain\n", "G2,pressure\n", and "G3,flow\n" (each line pairs a
sensor id with its role). Read "gauges.txt" back, and from each id/role
pair build a new list, `formatted`, of strings shaped `"<role> ->
<id>"`. Combine `formatted` into one newline-separated block of text
(plus a trailing newline) and write it to a new file,
"gauges_formatted.txt". Read that file back and print its contents.

```starter
# your code here
```

```expected
strain -> G1
pressure -> G2
flow -> G3
```

```solution
with open("gauges.txt", "w") as f:
    f.write("G1,strain\n")
    f.write("G2,pressure\n")
    f.write("G3,flow\n")

with open("gauges.txt") as f:
    lines = f.readlines()

formatted = []
for line in lines:
    parts = line.strip().split(",")
    sensor_id = parts[0]
    role = parts[1]
    formatted.append(role + " -> " + sensor_id)

with open("gauges_formatted.txt", "w") as f:
    f.write("\n".join(formatted) + "\n")

with open("gauges_formatted.txt") as f:
    print(f.read())
```

```learn_more
For more information on reading and writing text files, see
Chapter 9 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
