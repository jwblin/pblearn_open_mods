---
id: intro_pfs_practice.file_io_text31
type: code
title: Combining writelines() and readlines() to tally patch results
teaches: file_io_text
requires: strings, for_loops_basic, lists, string_methods
---
Assign `results` the list `["improved", "same", "improved", "worse"]`.
Build a new list, `lines_to_write`, holding each entry in `results` with
`"\n"` added to the end. Without using `with`, assign `f` the result of
`open("patch2.txt", "w")`, write `lines_to_write` to it in one call
using `f.writelines(...)`, and call `f.close()`. Then assign `f` the
result of `open("patch2.txt")`, assign `lines` the result of
`f.readlines()`, call `f.close()`, and count how many entries in `lines`
(ignoring the trailing newline each one carries) equal exactly
"improved". Print the count.

```starter
# your code here
```

```expected
2
```

```solution
results = ['improved', 'same', 'improved', 'worse']
lines_to_write = [r + "\n" for r in results]

f = open("patch2.txt", "w")
f.writelines(lines_to_write)
f.close()

f = open("patch2.txt")
lines = f.readlines()
f.close()

count = 0
for line in lines:
    if line.strip() == "improved":
        count += 1

print(count)
```

```learn_more
For more information on reading and writing text files, see
Chapter 9 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
