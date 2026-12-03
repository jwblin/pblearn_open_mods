---
id: intro_pfs_practice.for_loops_intermed31
type: mc
title: Predicting a for loop that updates two running totals
teaches: for_loops_intermed
requires: for_loops_basic
choices:
  - 12 9
  - 13 10
  - 11 8
  - Error
answer: a
---
Without running any code, what does the following program print?

```
even_total = 0
odd_total = 0
for n in range(1, 7):
    if n % 2 == 0:
        even_total += n
    else:
        odd_total += n
print(even_total, odd_total)
```

```learn_more
For more information on `for` loops, see Sections 6.2.3 and
6.2.5 in Lin et al. (2022), *An Introduction to Python Programming
for Scientists and Engineers.*
```
