---
id: intro_pfs_practice.type_conversion2
type: code
title: Converting a logged voltage to a float
teaches: type_conversion
requires: numeric_types, strings
---

A multimeter logged a reading as the string `'4.92'`. Assign
`reading_str` the value `'4.92'`. Convert it to a `float` named
`reading`, then print `reading`.

```starter
# your code here
```

```expected
4.92
```

```tests
assert reading_str == "4.92"
assert reading == 4.92 and isinstance(reading, float)
```

```solution
reading_str = "4.92"
reading = float(reading_str)
print(reading)
```
