---
id: intro_pfs_practice.while_loops_intermed37
type: mc
title: Predicting a while loop that resets a counter on a condition
teaches: while_loops_intermed
requires: while_loops_basic
choices:
  - 1
  - 2
  - 3
  - Error
answer: a
---
Without running any code, what does the following program print?

```
n = 0
streak = 0
best_streak = 0
while n < 6:
    n += 1
    if n % 2 == 0:
        streak += 1
    else:
        streak = 0
    if streak > best_streak:
        best_streak = streak
print(best_streak)
```

```learn_more
For more information on while loops, see Section 8.2.4 in Lin et
al. (2022), *An Introduction to Python Programming for Scientists
and Engineers.*
```
