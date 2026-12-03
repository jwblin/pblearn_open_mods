---
id: intro_pfs_practice.type_conversion35
type: code
title: Converting a logged antenna signal to a float
teaches: type_conversion
requires: numeric_types, strings
---

A radio receiver logged a signal strength as the string `'-62.5'`.
Assign `reading_str` the value `'-62.5'`. Convert it to a `float`
named `reading`, then print `reading`.

```starter
# your code here
```

```expected
-62.5
```

```tests
assert reading_str == "-62.5"
assert reading == -62.5 and isinstance(reading, float)
```

```solution
reading_str = "-62.5"
reading = float(reading_str)
print(reading)
```
