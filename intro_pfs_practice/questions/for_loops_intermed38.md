---
id: intro_pfs_practice.for_loops_intermed38
type: mc
title: Predicting a for loop with three accumulator branches
teaches: for_loops_intermed
requires: for_loops_basic
choices:
  - 2 2 2
  - 3 3 3
  - 1 1 1
  - Error
answer: a
---
Without running any code, what does the following program print?

```
a = 0
b = 0
c = 0
for n in range(1, 7):
    if n % 3 == 0:
        a += 1
    elif n % 2 == 0:
        b += 1
    else:
        c += 1
print(a, b, c)
```
