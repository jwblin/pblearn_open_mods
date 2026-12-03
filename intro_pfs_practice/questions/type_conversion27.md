---
id: intro_pfs_practice.type_conversion27
type: code
title: Building a status message from a furnace temperature
teaches: type_conversion
requires: numeric_types, strings
---

A furnace reads `842.5` degrees Celsius. Assign `temperature` the
value `842.5`. Convert it to a string and concatenate it before
the text `' C'` to build `status`, then print `status`.

```starter
# your code here
```

```expected
842.5 C
```

```tests
assert temperature == 842.5
assert status == "842.5 C"
```

```solution
temperature = 842.5
status = str(temperature) + " C"
print(status)
```
