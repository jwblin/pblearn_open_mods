---
id: intro_pfs_practice.string_methods19
type: code
title: Splitting a CSV line of greenhouse readings
teaches: string_methods
requires: strings
---

A CSV data line reads `"22.1,24.8,23.5"`, with temperature
readings separated by commas. Assign `line` that value, use
`.split(",")` to split it into a list named `readings`, and print
`readings`.

```starter
# your code here
```

```expected
['22.1', '24.8', '23.5']
```

```solution
line = "22.1,24.8,23.5"
readings = line.split(",")
print(readings)
```

```learn_more
For more information on string methods, see Section 9.2.4 in Lin
et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
