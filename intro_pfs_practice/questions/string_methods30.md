---
id: intro_pfs_practice.string_methods30
type: code
title: Replacing periods with colons in a timestamp string
teaches: string_methods
requires: strings
---

A logged timestamp reads `"14.02.11"`. Assign `timestamp` that
value, use `.replace(".", ":")` to replace periods with colons,
and print the result.

```starter
# your code here
```

```expected
14:02:11
```

```solution
timestamp = "14.02.11"
print(timestamp.replace(".", ":"))
```

```learn_more
For more information on string methods, see Section 9.2.4 in Lin
et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
