---
id: intro_pfs_practice.scope_mc7
type: mc
title: Predicting whether a function's assignment leaks out (pressure)
teaches: scope
requires: functions_intermed
choices:
  - 101
  - 106
  - Error: pressure is not defined
  - Nothing is printed
answer: a
---
Without running any code, what does the following program print?

```
pressure = 101

def update():
    pressure = 106
    return pressure

update()
print(pressure)
```
