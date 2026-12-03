---
id: intro_pfs_practice.while_loop_control41
type: mc
title: Predicting a while loop combining break with a found flag
teaches: while_loop_control
requires: while_loops_basic
choices:
  - True 6
  - False 7
  - Error
  - None
answer: a
---
Without running any code, what does the following program print?

```
n = 0
found = False
while n < 10:
    n += 1
    if n == 6:
        found = True
        break
print(found, n)
```
