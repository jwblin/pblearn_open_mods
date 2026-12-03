---
id: intro_pfs_practice.type_conversion21
type: code
title: Converting a logged pH reading to a float again
teaches: type_conversion
requires: numeric_types, strings
---

A water quality sensor logged a reading as the string `'6.8'`.
Assign `reading_str` the value `'6.8'`. Convert it to a `float`
named `reading`, then print `reading`.

```starter
# your code here
```

```expected
6.8
```

```tests
assert reading_str == "6.8"
assert reading == 6.8 and isinstance(reading, float)
```

```solution
reading_str = "6.8"
reading = float(reading_str)
print(reading)
```
