---
id: intro_pfs_practice.string_methods6
type: code
title: Replacing underscores with spaces in a column header
teaches: string_methods
requires: strings
---

A spreadsheet column header reads `"wind_speed_mps"`. Assign
`header` that value, use `.replace("_", " ")` to replace
underscores with spaces, and print the result.

```starter
# your code here
```

```expected
wind speed mps
```

```solution
header = "wind_speed_mps"
print(header.replace("_", " "))
```

```learn_more
For more information on string methods, see Section 9.2.4 in Lin
et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
