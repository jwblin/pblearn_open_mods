---
id: intro_pfs_practice.input1
type: code
title: Converting a typed air temperature from Fahrenheit to Celsius
teaches: input
requires: variables, type_conversion
---

A meteorologist types an air temperature reading, in Fahrenheit, at
the keyboard. Using `input()`, read that line and assign it to
`fahrenheit_text`. Convert `fahrenheit_text` to the appropriate
numeric type, assigning the result to `fahrenheit`. Compute the
Celsius equivalent, $$\text{celsius} = (\text{fahrenheit} - 32)
\times \frac{5}{9}$$, assigning it to `celsius`, then print
`celsius`.

```starter
fahrenheit_text = input()
```

```stdin
68
```

```expected
20.0
```

```tests
assert fahrenheit == 68.0
assert celsius == 20.0
```

```solution
fahrenheit_text = input()
fahrenheit = float(fahrenheit_text)
celsius = (fahrenheit - 32) * 5 / 9
print(celsius)
```
