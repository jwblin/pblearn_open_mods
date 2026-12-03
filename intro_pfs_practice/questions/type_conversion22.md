---
id: intro_pfs_practice.type_conversion22
type: code
title: Converting a logged bird count to an integer
teaches: type_conversion
requires: numeric_types, strings
---

A wildlife survey logged a bird count as the string `'67'`. Assign
`count_str` the value `'67'`. Convert it to an `int` named `count`,
then print `count`.

```starter
# your code here
```

```expected
67
```

```tests
assert count_str == "67"
assert count == 67 and isinstance(count, int)
```

```solution
count_str = "67"
count = int(count_str)
print(count)
```
