---
id: intro_pfs_practice.scope_mc4
type: mc
title: Predicting whether a function's assignment leaks out (depth)
teaches: scope
requires: functions_intermed
choices:
  - 45
  - 53
  - Error: depth is not defined
  - Nothing is printed
answer: a
---
Without running any code, what does the following program print?

```
depth = 45

def update():
    depth = 53
    return depth

update()
print(depth)
```
