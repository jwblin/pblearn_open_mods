---
id: intro_pfs_practice.type_conversion1
type: code
title: Converting a logged flow rate to an integer
teaches: type_conversion
requires: numeric_types, strings
---

A flow meter logged a reading as the string `'58'`. Assign
`reading_str` the value `'58'`. Convert it to an `int` named
`reading`, then print `reading`.

```starter
# your code here
```

```expected
58
```

```tests
assert reading_str == "58"
assert reading == 58 and isinstance(reading, int)
```

```solution
reading_str = "58"
reading = int(reading_str)
print(reading)
```
