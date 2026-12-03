---
id: intro_pfs_practice.while_loops_intermed34
type: mc
title: Predicting a while loop with a nested if/elif/else
teaches: while_loops_intermed
requires: while_loops_basic
choices:
  - 9 5
  - 4 5
  - 9 2
  - Error
answer: a
---
Without running any code, what does the following program print?

```
n = 0
big = 0
small = 0
while n < 5:
    n += 1
    if n > 3:
        big += n
    elif n > 1:
        small += n
print(big, small)
```

```learn_more
For more information on while loops, see Section 8.2.4 in Lin et
al. (2022), *An Introduction to Python Programming for Scientists
and Engineers.*
```
