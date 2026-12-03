---
id: intro_pfs_practice.type_conversion16
type: code
title: Converting a logged particle count to an integer
teaches: type_conversion
requires: numeric_types, strings
---

A detector logged a particle count as the string `'184'`. Assign
`count_str` the value `'184'`. Convert it to an `int` named
`count`, then print `count`.

```starter
# your code here
```

```expected
184
```

```tests
assert count_str == "184"
assert count == 184 and isinstance(count, int)
```

```solution
count_str = "184"
count = int(count_str)
print(count)
```
