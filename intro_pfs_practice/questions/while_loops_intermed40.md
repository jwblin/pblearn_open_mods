---
id: intro_pfs_practice.while_loops_intermed40
type: mc
title: Predicting a while loop that tracks both a sum and a running product
teaches: while_loops_intermed
requires: while_loops_basic
choices:
  - 10 24
  - 10 10
  - 24 10
  - Error
answer: a
---
Without running any code, what does the following program print?

```
n = 0
total = 0
product = 1
while n < 4:
    n += 1
    total += n
    product *= n
print(total, product)
```

```learn_more
For more information on while loops, see Section 8.2.4 in Lin et
al. (2022), *An Introduction to Python Programming for Scientists
and Engineers.*
```
