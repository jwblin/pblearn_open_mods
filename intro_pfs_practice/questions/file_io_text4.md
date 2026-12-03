---
id: intro_pfs_practice.file_io_text4
type: code
title: Writing one ore-grade reading per line, then reading them back
teaches: file_io_text
requires: strings, for_loops_basic, string_methods
---
Assign `grades` the list `["2.1", "3.5", "1.8"]`. Using `with open(...)
as f:`, open a file named `"ore_grades.txt"` for writing, and write each
reading on its own line (add `"\n"` after each one). Then, using a
second `with open(...) as f:`, open `"ore_grades.txt"` for reading, loop
over the file's lines, and print each one without its trailing newline.

```starter
# your code here
```

```expected
2.1
3.5
1.8
```

```solution
grades = ['2.1', '3.5', '1.8']
with open("ore_grades.txt", "w") as f:
    for r in grades:
        f.write(r + "\n")

with open("ore_grades.txt") as f:
    for line in f:
        print(line.strip())
```

```learn_more
For more information on reading and writing text files, see
Chapter 9 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
