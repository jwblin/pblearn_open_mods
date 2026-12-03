---
id: intro_pfs_practice.type_conversion50
type: code
title: Converting a logged coral cover percentage to an integer
teaches: type_conversion
requires: numeric_types, strings
---

A reef survey logged a coral cover percentage as the string
`'52'`. Assign `cover_str` the value `'52'`. Convert it to an
`int` named `cover`, then print `cover`.

```starter
# your code here
```

```expected
52
```

```tests
assert cover_str == "52"
assert cover == 52 and isinstance(cover, int)
```

```solution
cover_str = "52"
cover = int(cover_str)
print(cover)
```
