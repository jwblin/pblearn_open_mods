---
id: intro_pfs_practice.file_io_text40
type: code
title: Swapping "last,first" fields for a conference roster
teaches: file_io_text
requires: strings, for_loops_basic, lists, string_methods
---
Using `with`, write two lines to a file named "roster2.txt":
"Franklin,Rosalind\n" and "Hopper,Grace\n" (each line pairs a last name
and a first name). Read "roster2.txt" back, and from each last/first
pair build a new list, `reordered`, of strings shaped `"<first>
<last>"`. Combine `reordered` into one newline-separated block of text
(plus a trailing newline) and write it to a new file,
"roster2_reordered.txt". Read that file back and print its contents.

```starter
# your code here
```

```expected
Rosalind Franklin
Grace Hopper
```

```solution
with open("roster2.txt", "w") as f:
    f.write("Franklin,Rosalind\n")
    f.write("Hopper,Grace\n")

with open("roster2.txt") as f:
    lines = f.readlines()

reordered = []
for line in lines:
    parts = line.strip().split(",")
    last = parts[0]
    first = parts[1]
    reordered.append(first + " " + last)

with open("roster2_reordered.txt", "w") as f:
    f.write("\n".join(reordered) + "\n")

with open("roster2_reordered.txt") as f:
    print(f.read())
```

```learn_more
For more information on reading and writing text files, see
Chapter 9 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
