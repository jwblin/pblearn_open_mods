---
id: intro_pfs_practice.file_io_text20
type: code
title: Counting logged circuits that passed inspection, without with
teaches: file_io_text
requires: strings, for_loops_basic, string_methods
---
Assign `flags` the list `["pass", "pass", "fail", "pass"]`. Without
using `with`, assign `f` the result of `open("circuit_flags.txt", "w")`,
write each entry to it, one per line, and call `f.close()`. Then assign
`f` the result of `open("circuit_flags.txt")`, loop over its lines
counting how many (ignoring the trailing newline each one carries) equal
exactly "pass", call `f.close()`, and print the count.

```starter
# your code here
```

```expected
3
```

```solution
flags = ['pass', 'pass', 'fail', 'pass']
f = open("circuit_flags.txt", "w")
for r in flags:
    f.write(r + "\n")
f.close()

count = 0
f = open("circuit_flags.txt")
for line in f:
    if line.strip() == "pass":
        count += 1
f.close()

print(count)
```

```learn_more
For more information on reading and writing text files, see
Chapter 9 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
