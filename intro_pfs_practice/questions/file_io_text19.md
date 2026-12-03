---
id: intro_pfs_practice.file_io_text19
type: code
title: Counting logged quakes above felt threshold, without with
teaches: file_io_text
requires: strings, for_loops_basic, string_methods
---
Assign `flags` the list `["felt", "unfelt", "felt", "felt", "unfelt"]`.
Without using `with`, assign `f` the result of `open("quake_flags.txt",
"w")`, write each entry to it, one per line, and call `f.close()`. Then
assign `f` the result of `open("quake_flags.txt")`, loop over its lines
counting how many (ignoring the trailing newline each one carries) equal
exactly "felt", call `f.close()`, and print the count.

```starter
# your code here
```

```expected
3
```

```solution
flags = ['felt', 'unfelt', 'felt', 'felt', 'unfelt']
f = open("quake_flags.txt", "w")
for r in flags:
    f.write(r + "\n")
f.close()

count = 0
f = open("quake_flags.txt")
for line in f:
    if line.strip() == "felt":
        count += 1
f.close()

print(count)
```

```learn_more
For more information on reading and writing text files, see
Chapter 9 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
