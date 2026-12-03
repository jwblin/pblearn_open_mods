---
id: intro_pfs_practice.string_methods26
type: code
title: Splitting a line of antenna gain readings on whitespace
teaches: string_methods
requires: strings
---

An antenna array log line reads `"34.5 35.1 33.9"`, with gain
readings separated by spaces. Assign `line` that value, use
`.split()` to split it on whitespace into a list named `readings`,
and print `readings`.

```starter
# your code here
```

```expected
['34.5', '35.1', '33.9']
```

```solution
line = "34.5 35.1 33.9"
readings = line.split()
print(readings)
```

```learn_more
For more information on string methods, see Section 9.2.4 in Lin
et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
