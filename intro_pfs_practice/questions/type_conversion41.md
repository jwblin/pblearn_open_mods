---
id: intro_pfs_practice.type_conversion41
type: code
title: Converting a logged wind speed to a float
teaches: type_conversion
requires: numeric_types, strings
---

An anemometer logged a reading as the string `'18.3'`. Assign
`reading_str` the value `'18.3'`. Convert it to a `float` named
`reading`, then print `reading`.

```starter
# your code here
```

```expected
18.3
```

```tests
assert reading_str == "18.3"
assert reading == 18.3 and isinstance(reading, float)
```

```solution
reading_str = "18.3"
reading = float(reading_str)
print(reading)
```
