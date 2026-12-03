---
id: intro_pfs_practice.file_io_text22
type: code
title: Writing a list of tremor readings in one call with writelines()
teaches: file_io_text
requires: strings, lists
---
Assign `readings` the list `["0.2\n", "0.5\n", "1.1\n"]` (each string
already ends with its own newline). Without using `with`, assign `f` the
result of `open("tremor2.txt", "w")`, write every string in `readings`
to it in one call using `f.writelines(readings)`, and call `f.close()`.
Then assign `f` the result of `open("tremor2.txt")`, print its full
contents, and call `f.close()`.

```starter
# your code here
```

```expected
0.2
0.5
1.1
```

```solution
readings = ['0.2\n', '0.5\n', '1.1\n']
f = open("tremor2.txt", "w")
f.writelines(readings)
f.close()

f = open("tremor2.txt")
print(f.read())
f.close()
```

```learn_more
For more information on reading and writing text files, see
Chapter 9 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
