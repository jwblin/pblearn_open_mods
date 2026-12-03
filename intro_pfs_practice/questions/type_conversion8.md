---
id: intro_pfs_practice.type_conversion8
type: code
title: Converting a whole-number log entry to a float again
teaches: type_conversion
requires: numeric_types, strings
---

A dosage log recorded a count as the string `'25'`. Assign
`count_str` the value `'25'`. Convert it to a `float` named
`count`, then print `count`.

```starter
# your code here
```

```expected
25.0
```

```tests
assert count_str == "25"
assert count == 25.0 and isinstance(count, float)
```

```solution
count_str = "25"
count = float(count_str)
print(count)
```
