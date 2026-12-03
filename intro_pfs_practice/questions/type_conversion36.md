---
id: intro_pfs_practice.type_conversion36
type: code
title: Converting a logged visitor count to an integer
teaches: type_conversion
requires: numeric_types, strings
---

A park ranger logged a visitor count as the string `'96'`. Assign
`count_str` the value `'96'`. Convert it to an `int` named `count`,
then print `count`.

```starter
# your code here
```

```expected
96
```

```tests
assert count_str == "96"
assert count == 96 and isinstance(count, int)
```

```solution
count_str = "96"
count = int(count_str)
print(count)
```
