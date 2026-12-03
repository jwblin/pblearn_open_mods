---
id: intro_pfs_practice.string_methods44
type: code
title: Removing leading and trailing whitespace from a pipeline log entry
teaches: string_methods
requires: strings
---

A pipeline sensor log entry is written with extra spaces. Assign
`raw` the string `"  pressure 4.2 bar  "`, then use `.strip()` to
remove the leading and trailing whitespace, and print the result.

```starter
# your code here
```

```expected
pressure 4.2 bar
```

```solution
raw = "  pressure 4.2 bar  "
print(raw.strip())
```

```learn_more
For more information on string methods, see Section 9.2.4 in Lin
et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
