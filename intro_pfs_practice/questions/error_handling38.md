---
id: intro_pfs_practice.error_handling38
type: code
title: Telling apart a bad sample-count string and a zero area
teaches: error_handling
requires: functions_intermed, type_conversion
---
A geology tool divides a sample count by a survey area, but the
sample-count text might not be a valid number, or the area
might be zero -- and the two problems deserve two different
messages. Assign `count_text` the string `"56"` and `area` the
value `0`. Using a `try`/`except` block with two separate
`except` clauses, attempt to convert `count_text` to a `float`
and divide it by `area`: if a `ValueError` occurs, print
`"invalid sample count"`; if a `ZeroDivisionError` occurs, print
`"area cannot be zero"`.

```starter
count_text = "56"
area = 0
# your code here
```

```expected
area cannot be zero
```

```solution
count_text = "56"
area = 0

try:
    result = float(count_text) / area
except ValueError:
    print("invalid sample count")
except ZeroDivisionError:
    print("area cannot be zero")
```
