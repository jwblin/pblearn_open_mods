---
id: intro_pfs_practice.file_io_text41
type: code
title: Swapping "last,first" fields for a crew manifest
teaches: file_io_text
requires: strings, for_loops_basic, lists, string_methods
---
Using `with`, write three lines to a file named "manifest.txt":
"Armstrong,Neil\n", "Ride,Sally\n", and "Jemison,Mae\n" (each line pairs
a last name and a first name). Read "manifest.txt" back, and from each
last/first pair build a new list, `reordered`, of strings shaped
`"<first> <last>"`. Combine `reordered` into one newline-separated block
of text (plus a trailing newline) and write it to a new file,
"manifest_reordered.txt". Read that file back and print its contents.

```starter
# your code here
```

```expected
Neil Armstrong
Sally Ride
Mae Jemison
```

```solution
with open("manifest.txt", "w") as f:
    f.write("Armstrong,Neil\n")
    f.write("Ride,Sally\n")
    f.write("Jemison,Mae\n")

with open("manifest.txt") as f:
    lines = f.readlines()

reordered = []
for line in lines:
    parts = line.strip().split(",")
    last = parts[0]
    first = parts[1]
    reordered.append(first + " " + last)

with open("manifest_reordered.txt", "w") as f:
    f.write("\n".join(reordered) + "\n")

with open("manifest_reordered.txt") as f:
    print(f.read())
```

```learn_more
For more information on reading and writing text files, see
Chapter 9 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
