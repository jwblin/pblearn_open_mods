---
id: intro_pfs_practice.scope_mc9
type: mc
title: Tracing a variable's value after a same-named local reset (depth)
teaches: scope
requires: functions_intermed
choices:
  - 45
  - 0
  - Error: level is not defined
  - Nothing is printed
answer: a
---
Without running any code, what does the following program print?

```
level = 45

def reset():
    level = 0
    return level

reset()
print(level)
```
