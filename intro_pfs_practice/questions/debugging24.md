---
id: intro_pfs_practice.debugging24
type: mc
title: Finding which line a traceback actually blames in a missing list position
teaches: debugging
requires: functions_intermed
choices:
  - line 4, print(third_reading([5.0, 6.0]))
  - line 2, return values[2]
  - line 1, def third_reading(values):
  - There is no failing line; this code runs fine
answer: b
---
A function looks up the third reading in a batch:

```
1   def third_reading(values):
2       return values[2]
3
4   print(third_reading([5.0, 6.0]))
```

```
Traceback (most recent call last):
  File "program.py", line 4, in <module>
    print(third_reading([5.0, 6.0]))
  File "program.py", line 2, in third_reading
    return values[2]
IndexError: list index out of range
```

Which line of the program is the traceback saying actually performed the failing operation?
