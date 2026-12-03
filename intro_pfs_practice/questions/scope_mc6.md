---
id: intro_pfs_practice.scope_mc6
type: mc
title: Tracing a variable's value after a same-named local reset (temperature)
teaches: scope
requires: functions_intermed
choices:
  - 68
  - 0
  - Error: level is not defined
  - Nothing is printed
answer: a
---
Without running any code, what does the following program print?

```
level = 68

def reset():
    level = 0
    return level

reset()
print(level)
```
