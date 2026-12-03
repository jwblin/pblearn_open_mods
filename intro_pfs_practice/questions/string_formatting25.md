---
id: intro_pfs_practice.string_formatting25
type: code
title: Combining a converted plate number with a formatted assay reading
teaches: string_formatting
requires: strings, arithmetic, type_conversion
---

A plate has number `6` and an assay reading of `0.75392`. Assign
`assay_value` that value. Convert the number to a string first,
assigning the result to `number_str`. Then, using the `.format()`
method, inserting `number_str` and showing `assay_value` rounded
to `2` decimal places, print the message `Plate 6: reading 0.75`.

```starter
# your code here
```

```expected
Plate 6: reading 0.75
```

```tests
assert number_str == "6"
assert assay_value == 0.75392
```

```solution
assay_value = 0.75392
number_str = str(6)
print("Plate {}: reading {:.2f}".format(number_str, assay_value))
```
