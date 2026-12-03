---
id: intro_pfs_practice.string_formatting5
type: code
title: Combining a converted sensor ID with a formatted reading
teaches: string_formatting
requires: strings, arithmetic, type_conversion
---

A sensor has ID `22` and a reading of `3.7182` meters. Assign
`reading` that value. Convert the ID to a string first, assigning
the result to `id_str`. Then, using the `.format()` method,
inserting `id_str` and showing `reading` rounded to `2` decimal
places, print the message `Sensor 22: reading 3.72 m`.

```starter
# your code here
```

```expected
Sensor 22: reading 3.72 m
```

```tests
assert id_str == "22"
assert reading == 3.7182
```

```solution
reading = 3.7182
id_str = str(22)
print("Sensor {}: reading {:.2f} m".format(id_str, reading))
```
