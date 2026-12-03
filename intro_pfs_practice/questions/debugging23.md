---
id: intro_pfs_practice.debugging23
type: mc
title: Finding which line a traceback actually blames in a missing attribute lookup
teaches: debugging
requires: functions_intermed
choices:
  - line 7, print(report(5.0))
  - line 5, return unit_of(reading)
  - line 2, return reading.unit
  - line 1, def unit_of(reading):
answer: c
---
A function looks up a reading's unit label:

```
1   def unit_of(reading):
2       return reading.unit
3
4   def report(reading):
5       return unit_of(reading)
6
7   print(report(5.0))
```

```
Traceback (most recent call last):
  File "program.py", line 7, in <module>
    print(report(5.0))
  File "program.py", line 5, in report
    return unit_of(reading)
  File "program.py", line 2, in unit_of
    return reading.unit
AttributeError: 'float' object has no attribute 'unit'
```

Which line of the program is the traceback saying actually performed the failing operation?
