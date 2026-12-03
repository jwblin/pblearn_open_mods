---
id: intro_pfs_practice.file_io_text24
type: code
title: Counting lines read with readlines() in a transect log
teaches: file_io_text
requires: strings, lists
---
Without using `with`, assign `f` the result of `open("transect2.txt",
"w")`, write "North\nEast\nSouth\nWest\n" to it, and call `f.close()`.
Then assign `f` the result of `open("transect2.txt")`, assign `lines`
the result of `f.readlines()` (a list with one string per line), call
`f.close()`, and print `len(lines)`.

```starter
# your code here
```

```expected
4
```

```solution
f = open("transect2.txt", "w")
f.write("North\nEast\nSouth\nWest\n")
f.close()

f = open("transect2.txt")
lines = f.readlines()
f.close()
print(len(lines))
```

```learn_more
For more information on reading and writing text files, see
Chapter 9 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
