---
id: intro_pfs_practice.string_methods14
type: code
title: Replacing hyphens with spaces in a sensor name
teaches: string_methods
requires: strings
---

A sensor's internal name reads `"soil-moisture-probe"`. Assign
`name` that value, use `.replace("-", " ")` to replace hyphens
with spaces, and print the result.

```starter
# your code here
```

```expected
soil moisture probe
```

```solution
name = "soil-moisture-probe"
print(name.replace("-", " "))
```

```learn_more
For more information on string methods, see Section 9.2.4 in Lin
et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
