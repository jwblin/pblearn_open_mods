---
id: intro_pfs_practice.string_methods45
type: code
title: Splitting a line of rover wheel torque readings on whitespace
teaches: string_methods
requires: strings
---

A rover telemetry log line reads `"4.1 4.3 4.0"`, with wheel
torque readings separated by spaces. Assign `line` that value, use
`.split()` to split it on whitespace into a list named `readings`,
and print `readings`.

```starter
# your code here
```

```expected
['4.1', '4.3', '4.0']
```

```solution
line = "4.1 4.3 4.0"
readings = line.split()
print(readings)
```

```learn_more
For more information on string methods, see Section 9.2.4 in Lin
et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
