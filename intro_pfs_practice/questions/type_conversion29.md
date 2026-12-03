---
id: intro_pfs_practice.type_conversion29
type: code
title: Converting a logged crane load to a float
teaches: type_conversion
requires: numeric_types, strings
---

A crane's load cell logged a reading as the string `'1840.0'`.
Assign `reading_str` the value `'1840.0'`. Convert it to a `float`
named `reading`, then print `reading`.

```starter
# your code here
```

```expected
1840.0
```

```tests
assert reading_str == "1840.0"
assert reading == 1840.0 and isinstance(reading, float)
```

```solution
reading_str = "1840.0"
reading = float(reading_str)
print(reading)
```
