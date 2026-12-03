---
id: intro_pfs_practice.type_conversion15
type: code
title: Converting a logged soil moisture reading to a float
teaches: type_conversion
requires: numeric_types, strings
---

A soil probe logged a reading as the string `'27.4'`. Assign
`reading_str` the value `'27.4'`. Convert it to a `float` named
`reading`, then print `reading`.

```starter
# your code here
```

```expected
27.4
```

```tests
assert reading_str == "27.4"
assert reading == 27.4 and isinstance(reading, float)
```

```solution
reading_str = "27.4"
reading = float(reading_str)
print(reading)
```
