---
id: intro_pfs_practice.file_io_text23
type: code
title: Writing a list of humidity readings in one call with writelines()
teaches: file_io_text
requires: strings, lists
---
Assign `readings` the list `["55\n", "62\n", "48\n"]` (each string
already ends with its own newline). Without using `with`, assign `f` the
result of `open("humidity2.txt", "w")`, write every string in `readings`
to it in one call using `f.writelines(readings)`, and call `f.close()`.
Then assign `f` the result of `open("humidity2.txt")`, print its full
contents, and call `f.close()`.

```starter
# your code here
```

```expected
55
62
48
```

```solution
readings = ['55\n', '62\n', '48\n']
f = open("humidity2.txt", "w")
f.writelines(readings)
f.close()

f = open("humidity2.txt")
print(f.read())
f.close()
```

```learn_more
For more information on reading and writing text files, see
Chapter 9 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
