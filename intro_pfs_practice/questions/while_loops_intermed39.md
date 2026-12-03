---
id: intro_pfs_practice.while_loops_intermed39
type: mc
title: Predicting a while loop whose body skips the update under a condition
teaches: while_loops_intermed
requires: while_loops_basic
choices:
  - 15
  - 12
  - 9
  - Error
answer: b
---
Without running any code, what does the following program print?

```
n = 0
total = 0
while n < 5:
    n += 1
    if n == 3:
        continue
    total += n
print(total)
```

```learn_more
For more information on while loops, see Section 8.2.4 in Lin et
al. (2022), *An Introduction to Python Programming for Scientists
and Engineers.*
```
