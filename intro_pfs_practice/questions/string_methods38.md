---
id: intro_pfs_practice.string_methods38
type: code
title: Removing leading and trailing whitespace from a crane log entry
teaches: string_methods
requires: strings
---

A crane's load cell log entry is written with extra spaces. Assign
`raw` the string `"  load 1840.0  "`, then use `.strip()` to
remove the leading and trailing whitespace, and print the result.

```starter
# your code here
```

```expected
load 1840.0
```

```solution
raw = "  load 1840.0  "
print(raw.strip())
```

```learn_more
For more information on string methods, see Section 9.2.4 in Lin
et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
