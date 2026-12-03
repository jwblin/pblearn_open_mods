---
id: intro_pfs_practice.file_io_text36
type: code
title: Converting whitespace-separated strain rows to CSV rows
teaches: file_io_text
requires: strings, for_loops_basic, lists, string_methods
---
Using `with`, write two lines to a file named "strain.txt": "12 15 18\n"
and "20 22 25\n" (each line is a whitespace-separated readings). Read
"strain.txt" back, and build a new list, `rows`, holding each line
rewritten with commas in place of the whitespace between its readings.
Write each entry of `rows` to a new file, "strain.csv", one per line.
Read "strain.csv" back and print its contents.

```starter
# your code here
```

```expected
12,15,18
20,22,25
```

```solution
with open("strain.txt", "w") as f:
    f.write("12 15 18\n")
    f.write("20 22 25\n")

with open("strain.txt") as f:
    lines = f.readlines()

rows = []
for line in lines:
    tokens = line.strip().split()
    rows.append(",".join(tokens))

with open("strain.csv", "w") as f:
    for row in rows:
        f.write(row + "\n")

with open("strain.csv") as f:
    print(f.read())
```

```learn_more
For more information on reading and writing text files, see
Chapter 9 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
