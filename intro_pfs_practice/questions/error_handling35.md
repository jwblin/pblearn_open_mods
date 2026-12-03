---
id: intro_pfs_practice.error_handling35
type: code
title: Telling apart a bad energy string and a zero distance
teaches: error_handling
requires: functions_intermed, type_conversion
---
A seismology tool divides a release-energy reading by a
distance, but the energy text might not be a valid number, or
the distance might be zero -- and the two problems deserve two
different messages. Assign `energy_text` the string `"640"`
and `distance` the value `0`. Using a `try`/`except` block with
two separate `except` clauses, attempt to convert `energy_text`
to a `float` and divide it by `distance`: if a `ValueError`
occurs, print `"invalid energy reading"`; if a
`ZeroDivisionError` occurs, print `"distance cannot be zero"`.

```starter
energy_text = "640"
distance = 0
# your code here
```

```expected
distance cannot be zero
```

```solution
energy_text = "640"
distance = 0

try:
    result = float(energy_text) / distance
except ValueError:
    print("invalid energy reading")
except ZeroDivisionError:
    print("distance cannot be zero")
```
