---
id: intro_pfs_practice.while_loops_intermed35
type: mc
title: Predicting a while loop that counts a special case separately
teaches: while_loops_intermed
requires: while_loops_basic
choices:
  - 21 2
  - 15 2
  - 21 3
  - Error
answer: a
---
Without running any code, what does the following program print?

```
n = 0
total = 0
special = 0
while n < 6:
    n += 1
    if n % 3 == 0:
        special += 1
    total += n
print(total, special)
```

```learn_more
For more information on while loops, see Section 8.2.4 in Lin et
al. (2022), *An Introduction to Python Programming for Scientists
and Engineers.*
```
