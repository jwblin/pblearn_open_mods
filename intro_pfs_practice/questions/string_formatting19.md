---
id: intro_pfs_practice.string_formatting19
type: code
title: Reporting a core sample density to two decimal places with the format method
teaches: string_formatting
requires: strings, arithmetic
---

A core sample has a density of `2.64839` g/cm3. Assign `density`
that value. Using the `.format()` method instead of an f-string,
print the message `Density: 2.65 g/cm3`, inserting `density`
rounded to `2` decimal places.

```starter
# your code here
```

```expected
Density: 2.65 g/cm3
```

```tests
assert density == 2.64839
```

```solution
density = 2.64839
print("Density: {:.2f} g/cm3".format(density))
```
