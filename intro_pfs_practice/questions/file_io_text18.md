---
id: intro_pfs_practice.file_io_text18
type: code
title: Counting how many logged cultures say "growth"
teaches: file_io_text
requires: strings, for_loops_basic, string_methods
---
Assign `verdicts` the list `["growth", "none", "growth", "none",
"growth"]`. Using `with open(...) as f:`, write each entry to a file
named "cultures.txt", one per line. Then, using a second `with open(...)
as f:`, loop over the file's lines, and count how many (ignoring the
trailing newline each one carries) equal exactly "growth". Print the
count.

```starter
# your code here
```

```expected
3
```

```solution
verdicts = ['growth', 'none', 'growth', 'none', 'growth']
with open("cultures.txt", "w") as f:
    for r in verdicts:
        f.write(r + "\n")

count = 0
with open("cultures.txt") as f:
    for line in f:
        if line.strip() == "growth":
            count += 1

print(count)
```

```learn_more
For more information on reading and writing text files, see
Chapter 9 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
