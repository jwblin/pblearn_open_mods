---
id: intro_pfs_practice.string_methods40
type: code
title: Splitting a CSV line of hatchery survival readings
teaches: string_methods
requires: strings
---

A CSV data line reads `"92,88,95"`, with survival-rate percentages
separated by commas. Assign `line` that value, use `.split(",")`
to split it into a list named `readings`, and print `readings`.

```starter
# your code here
```

```expected
['92', '88', '95']
```

```solution
line = "92,88,95"
readings = line.split(",")
print(readings)
```

```learn_more
For more information on string methods, see Section 9.2.4 in Lin
et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
