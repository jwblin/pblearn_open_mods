---
id: intro_pfs_practice.string_formatting33
type: code
title: Reporting a reactor coolant temperature with the format method
teaches: string_formatting
requires: strings, arithmetic
---

A reactor's coolant reads `298.1736` K. Assign `temperature` that
value. Using the `.format()` method instead of an f-string, print
the message `Coolant: 298.17 K`, inserting `temperature` rounded
to `2` decimal places.

```starter
# your code here
```

```expected
Coolant: 298.17 K
```

```tests
assert temperature == 298.1736
```

```solution
temperature = 298.1736
print("Coolant: {:.2f} K".format(temperature))
```
