---
id: intro_pfs_practice.string_formatting29
type: code
title: Reporting a pipeline pressure to two decimal places with the format method
teaches: string_formatting
requires: strings, arithmetic
---

A pipeline reads a pressure of `4.19283` bar. Assign `pressure`
that value. Using the `.format()` method instead of an f-string,
print the message `Pressure: 4.19 bar`, inserting `pressure`
rounded to `2` decimal places.

```starter
# your code here
```

```expected
Pressure: 4.19 bar
```

```tests
assert pressure == 4.19283
```

```solution
pressure = 4.19283
print("Pressure: {:.2f} bar".format(pressure))
```
