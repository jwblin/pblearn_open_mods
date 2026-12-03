---
id: intro_pfs_practice.while_loops_intermed38
type: mc
title: Predicting the output of a while loop with two increments per pass
teaches: while_loops_intermed
requires: while_loops_basic
choices:
  - 14 4
  - 10 4
  - 14 5
  - Error
answer: a
---
Without running any code, what does the following program print?

```
n = 0
total = 0
while n < 4:
    n += 1
    total += n
    total += 1
print(total, n)
```

```learn_more
For more information on while loops, see Section 8.2.4 in Lin et
al. (2022), *An Introduction to Python Programming for Scientists
and Engineers.*
```
