---
id: intro_pfs_practice.input33
type: code
title: Converting a typed furnace temperature from Celsius to Kelvin
teaches: input
requires: variables, type_conversion
---

A technician types a furnace temperature reading, in Celsius, at
the keyboard. Using `input()`, read that line and assign it to
`celsius_text`. Convert `celsius_text` to the appropriate numeric
type, assigning the result to `celsius`. Compute the Kelvin
equivalent, $$\text{kelvin} = \text{celsius} + 273.15$$, assigning
it to `kelvin`, then print `kelvin`.

```starter
celsius_text = input()
```

```stdin
800
```

```expected
1073.15
```

```tests
assert celsius == 800.0
assert kelvin == 1073.15
```

```solution
celsius_text = input()
celsius = float(celsius_text)
kelvin = celsius + 273.15
print(kelvin)
```
