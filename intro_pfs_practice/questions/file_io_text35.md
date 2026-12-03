---
id: intro_pfs_practice.file_io_text35
type: code
title: Converting whitespace-separated spectral rows to CSV rows
teaches: file_io_text
requires: strings, for_loops_basic, lists, string_methods
---
Using `with`, write two lines to a file named "spectra.txt": "450 620
390\n" and "700 510 480\n" (each line is a whitespace-separated
readings). Read "spectra.txt" back, and build a new list, `rows`,
holding each line rewritten with commas in place of the whitespace
between its readings. Write each entry of `rows` to a new file,
"spectra.csv", one per line. Read "spectra.csv" back and print its
contents.

```starter
# your code here
```

```expected
450,620,390
700,510,480
```

```solution
with open("spectra.txt", "w") as f:
    f.write("450 620 390\n")
    f.write("700 510 480\n")

with open("spectra.txt") as f:
    lines = f.readlines()

rows = []
for line in lines:
    tokens = line.strip().split()
    rows.append(",".join(tokens))

with open("spectra.csv", "w") as f:
    for row in rows:
        f.write(row + "\n")

with open("spectra.csv") as f:
    print(f.read())
```

```learn_more
For more information on reading and writing text files, see
Chapter 9 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
