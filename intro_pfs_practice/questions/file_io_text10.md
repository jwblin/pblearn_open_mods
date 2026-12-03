---
id: intro_pfs_practice.file_io_text10
type: code
title: Writing and reading a soil-sample label with explicit open/close
teaches: file_io_text
requires: strings
---
Without using `with`, assign `f` the result of `open("sample_label.txt",
"w")`, write the string "Core B-14 logged" to it, then call `f.close()`.
Then assign `f` the result of `open("sample_label.txt")`, print its
contents, and call `f.close()` again.

```starter
# your code here
```

```expected
Core B-14 logged
```

```solution
f = open("sample_label.txt", "w")
f.write("Core B-14 logged")
f.close()

f = open("sample_label.txt")
print(f.read())
f.close()
```

```learn_more
For more information on reading and writing text files, see
Chapter 9 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
