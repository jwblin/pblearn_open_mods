---
id: intro_pfs_practice.string_methods10
type: code
title: Splitting a line of turbine readings on whitespace
teaches: string_methods
requires: strings
---

A turbine log line reads `"1480 1502 1495"`, with RPM readings
separated by spaces. Assign `line` that value, use `.split()` to
split it on whitespace into a list named `readings`, and print
`readings`.

```starter
# your code here
```

```expected
['1480', '1502', '1495']
```

```solution
line = "1480 1502 1495"
readings = line.split()
print(readings)
```

```learn_more
For more information on string methods, see Section 9.2.4 in Lin
et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
