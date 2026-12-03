---
id: intro_pfs_practice.while_loops_intermed33
type: mc
title: Predicting a while loop that updates two running totals
teaches: while_loops_intermed
requires: while_loops_basic
choices:
  - 12 9
  - 9 12
  - 21 0
  - Error
answer: a
---
Without running any code, what does the following program print?

```
n = 0
even_total = 0
odd_total = 0
while n < 6:
    n += 1
    if n % 2 == 0:
        even_total += n
    else:
        odd_total += n
print(even_total, odd_total)
```

```learn_more
For more information on while loops, see Section 8.2.4 in Lin et
al. (2022), *An Introduction to Python Programming for Scientists
and Engineers.*
```
