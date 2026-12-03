---
id: intro_pfs_practice.scope_mc10
type: mc
title: Predicting whether a function's assignment leaks out (mass)
teaches: scope
requires: functions_intermed
choices:
  - 30
  - 33
  - Error: mass is not defined
  - Nothing is printed
answer: a
---
Without running any code, what does the following program print?

```
mass = 30

def update():
    mass = 33
    return mass

update()
print(mass)
```
