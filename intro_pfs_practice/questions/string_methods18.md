---
id: intro_pfs_practice.string_methods18
type: code
title: Splitting a line of river gauge readings on whitespace
teaches: string_methods
requires: strings
---

A river gauge log line reads `"2.4 3.1 2.9"`, with readings
separated by spaces. Assign `line` that value, use `.split()` to
split it on whitespace into a list named `readings`, and print
`readings`.

```starter
# your code here
```

```expected
['2.4', '3.1', '2.9']
```

```solution
line = "2.4 3.1 2.9"
readings = line.split()
print(readings)
```

```learn_more
For more information on string methods, see Section 9.2.4 in Lin
et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
