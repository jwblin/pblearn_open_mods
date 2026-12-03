---
id: intro_pfs_practice.scope_mc15
type: mc
title: Tracing a variable's value after a same-named local reset (mass)
teaches: scope
requires: functions_intermed
choices:
  - 30
  - 0
  - Error: level is not defined
  - Nothing is printed
answer: a
---
Without running any code, what does the following program print?

```
level = 30

def reset():
    level = 0
    return level

reset()
print(level)
```
