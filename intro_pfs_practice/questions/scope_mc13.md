---
id: intro_pfs_practice.scope_mc13
type: mc
title: Predicting whether a function's assignment leaks out (voltage)
teaches: scope
requires: functions_intermed
choices:
  - 12
  - 14
  - Error: voltage is not defined
  - Nothing is printed
answer: a
---
Without running any code, what does the following program print?

```
voltage = 12

def update():
    voltage = 14
    return voltage

update()
print(voltage)
```
