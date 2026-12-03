---
id: intro_pfs_practice.for_loops_intermed33
type: mc
title: Predicting a for loop that counts a special case separately
teaches: for_loops_intermed
requires: for_loops_basic
choices:
  - 21 2
  - 22 3
  - 20 1
  - Error
answer: a
---
Without running any code, what does the following program print?

```
total = 0
special = 0
for n in range(1, 7):
    if n % 3 == 0:
        special += 1
    total += n
print(total, special)
```

```learn_more
For more information on `for` loops, see Sections 6.2.3 and
6.2.5 in Lin et al. (2022), *An Introduction to Python Programming
for Scientists and Engineers.*
```
