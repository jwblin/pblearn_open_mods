---
id: intro_pfs_practice.error_handling37
type: code
title: Telling apart a bad mass string and a zero volume
teaches: error_handling
requires: functions_intermed, type_conversion
---
A metallurgy tool divides an alloy sample's mass by its volume
to find density, but the mass text might not be a valid number,
or the volume might be zero -- and the two problems deserve two
different messages. Assign `mass_text` the string `"318"` and
`volume` the value `0`. Using a `try`/`except` block with two
separate `except` clauses, attempt to convert `mass_text` to a
`float` and divide it by `volume`: if a `ValueError` occurs,
print `"invalid mass reading"`; if a `ZeroDivisionError` occurs,
print `"volume cannot be zero"`.

```starter
mass_text = "318"
volume = 0
# your code here
```

```expected
volume cannot be zero
```

```solution
mass_text = "318"
volume = 0

try:
    result = float(mass_text) / volume
except ValueError:
    print("invalid mass reading")
except ZeroDivisionError:
    print("volume cannot be zero")
```
