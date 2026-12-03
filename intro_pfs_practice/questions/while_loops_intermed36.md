---
id: intro_pfs_practice.while_loops_intermed36
type: mc
title: Predicting a while loop combining a running max with a count
teaches: while_loops_intermed
requires: while_loops_basic
choices:
  - 5 5
  - 5 1
  - 4 4
  - Error
answer: a
---
Without running any code, what does the following program print?

```
n = 0
best = 0
count = 0
while n < 5:
    n += 1
    if n > best:
        best = n
        count += 1
print(best, count)
```

```learn_more
For more information on while loops, see Section 8.2.4 in Lin et
al. (2022), *An Introduction to Python Programming for Scientists
and Engineers.*
```
