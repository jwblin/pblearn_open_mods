---
id: intro_pfs_practice.error_handling36
type: code
title: Telling apart a bad case-count string and a zero population
teaches: error_handling
requires: functions_intermed, type_conversion
---
An epidemiology tool divides a case count by a population size,
but the case-count text might not be a valid number, or the
population might be zero -- and the two problems deserve two
different messages. Assign `cases_text` the string `"42"` and
`population` the value `0`. Using a `try`/`except` block with
two separate `except` clauses, attempt to convert `cases_text`
to a `float` and divide it by `population`: if a `ValueError`
occurs, print `"invalid case count"`; if a `ZeroDivisionError`
occurs, print `"population cannot be zero"`.

```starter
cases_text = "42"
population = 0
# your code here
```

```expected
population cannot be zero
```

```solution
cases_text = "42"
population = 0

try:
    result = float(cases_text) / population
except ValueError:
    print("invalid case count")
except ZeroDivisionError:
    print("population cannot be zero")
```
