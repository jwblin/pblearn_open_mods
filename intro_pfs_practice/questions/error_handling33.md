---
id: intro_pfs_practice.error_handling33
type: code
title: Telling apart a bad dose string and a zero concentration
teaches: error_handling
requires: functions_intermed, type_conversion
---
A dosing calculator divides a dose by a drug's concentration,
but the dose text might not be a valid number, or the
concentration might be zero -- and the two problems deserve two
different messages. Assign `dose_text` the string `"250"` and
`concentration` the value `0`. Using a `try`/`except` block with
two separate `except` clauses, attempt to convert `dose_text` to
a `float` and divide it by `concentration`: if a `ValueError`
occurs, print `"invalid dose"`; if a `ZeroDivisionError` occurs,
print `"concentration cannot be zero"`.

```starter
dose_text = "250"
concentration = 0
# your code here
```

```expected
concentration cannot be zero
```

```solution
dose_text = "250"
concentration = 0

try:
    result = float(dose_text) / concentration
except ValueError:
    print("invalid dose")
except ZeroDivisionError:
    print("concentration cannot be zero")
```
