---
id: intro_pfs_practice.string_methods27
type: code
title: Splitting a CSV line of dam reservoir readings
teaches: string_methods
requires: strings
---

A CSV data line reads `"88.2,85.9,90.1"`, with reservoir readings
separated by commas. Assign `line` that value, use `.split(",")`
to split it into a list named `readings`, and print `readings`.

```starter
# your code here
```

```expected
['88.2', '85.9', '90.1']
```

```solution
line = "88.2,85.9,90.1"
readings = line.split(",")
print(readings)
```

```learn_more
For more information on string methods, see Section 9.2.4 in Lin
et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
