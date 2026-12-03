---
id: intro_pfs_practice.type_conversion42
type: code
title: Converting a logged egg count to an integer
teaches: type_conversion
requires: numeric_types, strings
---

A hatchery logged an egg count as the string `'420'`. Assign
`count_str` the value `'420'`. Convert it to an `int` named
`count`, then print `count`.

```starter
# your code here
```

```expected
420
```

```tests
assert count_str == "420"
assert count == 420 and isinstance(count, int)
```

```solution
count_str = "420"
count = int(count_str)
print(count)
```
