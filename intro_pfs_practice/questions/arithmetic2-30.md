---
id: intro_pfs_practice.arithmetic2-30
type: code
title: Counting readings across loggers plus a spare unit
teaches: arithmetic
requires: numeric_types
---

A field survey uses `7` loggers recording `24` readings each, plus
`5` readings from a spare logger. Assign `loggers` the value `7`,
`per_logger` the value `24`, and `spare` the value `5`. Assign
`total_readings` using one expression, then print `total_readings`.

```starter
# your code here
```

```expected
173
```

```tests
assert loggers == 7
assert per_logger == 24
assert spare == 5
assert total_readings == 173
```

```solution
loggers = 7
per_logger = 24
spare = 5
total_readings = loggers * per_logger + spare
print(total_readings)
```

```learn_more
For more information on arithmetic, see Section 2.2.1 in Lin et
al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
