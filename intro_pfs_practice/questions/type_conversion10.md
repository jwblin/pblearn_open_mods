---
id: intro_pfs_practice.type_conversion10
type: code
title: Converting a logged sample count to an integer again
teaches: type_conversion
requires: numeric_types, strings
---

A census survey logged a count as the string `'312'`. Assign
`count_str` the value `'312'`. Convert it to an `int` named
`count`, then print `count`.

```starter
# your code here
```

```expected
312
```

```tests
assert count_str == "312"
assert count == 312 and isinstance(count, int)
```

```solution
count_str = "312"
count = int(count_str)
print(count)
```
