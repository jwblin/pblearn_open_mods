---
id: intro_pfs_practice.debugging21
type: mc
title: Finding which line a traceback actually blames in a two-level calculation
teaches: debugging
requires: functions_intermed
choices:
  - line 7, print(average([]))
  - line 4, total += v
  - line 5, return total / len(values)
  - line 1, def average(values):
answer: c
---
An average() function divides a total by the number of values:

```
1   def average(values):
2       total = 0
3       for v in values:
4           total += v
5       return total / len(values)
6
7   print(average([]))
```

```
Traceback (most recent call last):
  File "program.py", line 7, in <module>
    print(average([]))
  File "program.py", line 5, in average
    return total / len(values)
ZeroDivisionError: division by zero
```

Which line of the program is the traceback saying actually performed the failing operation?
