---
id: intro_pfs_practice.while_loops_intermed41
type: mc
title: Predicting a while loop with three accumulator branches
teaches: while_loops_intermed
requires: while_loops_basic
choices:
  - 2 2 2
  - 1 2 3
  - 2 1 3
  - Error
answer: a
---
Without running any code, what does the following program print?

```
n = 0
a = 0
b = 0
c = 0
while n < 6:
    n += 1
    if n % 3 == 0:
        a += 1
    elif n % 2 == 0:
        b += 1
    else:
        c += 1
print(a, b, c)
```

```learn_more
For more information on while loops, see Section 8.2.4 in Lin et
al. (2022), *An Introduction to Python Programming for Scientists
and Engineers.*
```
