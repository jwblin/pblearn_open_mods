---
id: intro_pfs_practice.type_conversion30
type: code
title: Converting a logged ring count to an integer
teaches: type_conversion
requires: numeric_types, strings
---

A dendrochronologist logged a tree-ring count as the string
`'214'`. Assign `count_str` the value `'214'`. Convert it to an
`int` named `count`, then print `count`.

```starter
# your code here
```

```expected
214
```

```tests
assert count_str == "214"
assert count == 214 and isinstance(count, int)
```

```solution
count_str = "214"
count = int(count_str)
print(count)
```
