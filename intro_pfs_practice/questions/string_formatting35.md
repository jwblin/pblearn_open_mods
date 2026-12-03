---
id: intro_pfs_practice.string_formatting35
type: code
title: Combining a converted trap number with a formatted catch mass
teaches: string_formatting
requires: strings, arithmetic, type_conversion
---

A trap has number `14` and a catch mass of `3.2947` kg. Assign
`catch_mass` that value. Convert the number to a string first,
assigning the result to `number_str`. Then, using the `.format()`
method, inserting `number_str` and showing `catch_mass` rounded to
`2` decimal places, print the message `Trap 14: mass 3.29 kg`.

```starter
# your code here
```

```expected
Trap 14: mass 3.29 kg
```

```tests
assert number_str == "14"
assert catch_mass == 3.2947
```

```solution
catch_mass = 3.2947
number_str = str(14)
print("Trap {}: mass {:.2f} kg".format(number_str, catch_mass))
```
