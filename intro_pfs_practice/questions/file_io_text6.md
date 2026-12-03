---
id: intro_pfs_practice.file_io_text6
type: code
title: Writing one patient-dose reading per line, then reading them back
teaches: file_io_text
requires: strings, for_loops_basic, string_methods
---
Assign `doses` the list `["2.1", "5.8", "3.4"]`. Using `with open(...)
as f:`, open a file named `"doses.txt"` for writing, and write each
reading on its own line (add `"\n"` after each one). Then, using a
second `with open(...) as f:`, open `"doses.txt"` for reading, loop over
the file's lines, and print each one without its trailing newline.

```starter
# your code here
```

```expected
2.1
5.8
3.4
```

```solution
doses = ['2.1', '5.8', '3.4']
with open("doses.txt", "w") as f:
    for r in doses:
        f.write(r + "\n")

with open("doses.txt") as f:
    for line in f:
        print(line.strip())
```

```learn_more
For more information on reading and writing text files, see
Chapter 9 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
