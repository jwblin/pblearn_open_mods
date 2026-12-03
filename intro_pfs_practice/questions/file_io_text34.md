---
id: intro_pfs_practice.file_io_text34
type: code
title: Reformatting comma-separated turbine records
teaches: file_io_text
requires: strings, for_loops_basic, lists, string_methods
---
Using `with`, write three lines to a file named "turbines.txt":
"T1,onshore\n", "T2,offshore\n", and "T3,offshore\n" (each line pairs a
sensor id with its role). Read "turbines.txt" back, and from each
id/role pair build a new list, `formatted`, of strings shaped `"<role>
-> <id>"`. Combine `formatted` into one newline-separated block of text
(plus a trailing newline) and write it to a new file,
"turbines_formatted.txt". Read that file back and print its contents.

```starter
# your code here
```

```expected
onshore -> T1
offshore -> T2
offshore -> T3
```

```solution
with open("turbines.txt", "w") as f:
    f.write("T1,onshore\n")
    f.write("T2,offshore\n")
    f.write("T3,offshore\n")

with open("turbines.txt") as f:
    lines = f.readlines()

formatted = []
for line in lines:
    parts = line.strip().split(",")
    sensor_id = parts[0]
    role = parts[1]
    formatted.append(role + " -> " + sensor_id)

with open("turbines_formatted.txt", "w") as f:
    f.write("\n".join(formatted) + "\n")

with open("turbines_formatted.txt") as f:
    print(f.read())
```

```learn_more
For more information on reading and writing text files, see
Chapter 9 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
