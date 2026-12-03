---
id: intro_pfs_practice.string_methods2
type: code
title: Splitting a line of sensor readings on whitespace
teaches: string_methods
requires: strings
---

A sensor log line reads `"12.4 18.9 22.1"`, with readings
separated by spaces. Assign `line` that value, use `.split()` to
split it on whitespace into a list named `readings`, and print
`readings`.

```starter
# your code here
```

```expected
['12.4', '18.9', '22.1']
```

```solution
line = "12.4 18.9 22.1"
readings = line.split()
print(readings)
```

```learn_more
For more information on string methods, see Section 9.2.4 in Lin
et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
