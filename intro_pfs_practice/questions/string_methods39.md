---
id: intro_pfs_practice.string_methods39
type: code
title: Splitting a line of vineyard brix readings on whitespace
teaches: string_methods
requires: strings
---

A vineyard log line reads `"18.2 20.4 22.1"`, with brix readings
separated by spaces. Assign `line` that value, use `.split()` to
split it on whitespace into a list named `readings`, and print
`readings`.

```starter
# your code here
```

```expected
['18.2', '20.4', '22.1']
```

```solution
line = "18.2 20.4 22.1"
readings = line.split()
print(readings)
```

```learn_more
For more information on string methods, see Section 9.2.4 in Lin
et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
