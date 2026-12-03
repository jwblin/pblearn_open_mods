---
id: intro_pfs_practice.string_methods9
type: code
title: Removing leading and trailing whitespace from a field reading
teaches: string_methods
requires: strings
---

A field notebook entry is logged with extra spaces. Assign `raw`
the string `"  pH 6.8  "`, then use `.strip()` to remove the
leading and trailing whitespace, and print the result.

```starter
# your code here
```

```expected
pH 6.8
```

```solution
raw = "  pH 6.8  "
print(raw.strip())
```

```learn_more
For more information on string methods, see Section 9.2.4 in Lin
et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
