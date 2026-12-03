---
id: intro_pfs_practice.scope_mc16
type: mc
title: Predicting whether a function's assignment leaks out (temperature)
teaches: scope
requires: functions_intermed
choices:
  - 68
  - 78
  - Error: temperature is not defined
  - Nothing is printed
answer: a
---
Without running any code, what does the following program print?

```
temperature = 68

def update():
    temperature = 78
    return temperature

update()
print(temperature)
```
