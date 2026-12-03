---
id: intro_pfs_practice.string_methods17
type: code
title: Removing leading and trailing whitespace from a tag code
teaches: string_methods
requires: strings
---

A barcode scanner logs a tag code padded with extra spaces. Assign
`raw` the string `"  B7-204  "`, then use `.strip()` to remove the
leading and trailing whitespace, and print the result.

```starter
# your code here
```

```expected
B7-204
```

```solution
raw = "  B7-204  "
print(raw.strip())
```

```learn_more
For more information on string methods, see Section 9.2.4 in Lin
et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
