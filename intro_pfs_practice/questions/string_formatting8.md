---
id: intro_pfs_practice.string_formatting8
type: code
title: Reporting a furnace temperature with an f-string
teaches: string_formatting
requires: strings, arithmetic
---

A furnace reads a temperature of `842` degrees Celsius. Assign
`temperature` that value. Using an f-string, print the message
`Furnace temp: 842 C`, inserting `temperature` into the message
rather than typing the number directly.

```starter
# your code here
```

```expected
Furnace temp: 842 C
```

```tests
assert temperature == 842
```

```solution
temperature = 842
print(f"Furnace temp: {temperature} C")
```
