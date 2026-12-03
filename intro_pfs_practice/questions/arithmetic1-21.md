---
id: intro_pfs_practice.arithmetic1-21
type: code
title: Counting leftover and replacement fuses
teaches: arithmetic
requires: numeric_types
---

A technician has `53` fuses and boxes them `6` to a case, replacing
any leftover fuses with a fresh half-case. Assign `fuses` the value
`53` and `per_case` the value `6`. Using floor division, assign
`full_cases` the number of full cases; using modulo, assign
`leftover` the leftover count. Print `full_cases`, then print
`leftover`.

```starter
# your code here
```

```expected
8
5
```

```tests
assert fuses == 53
assert per_case == 6
assert full_cases == 8
assert leftover == 5
```

```solution
fuses = 53
per_case = 6
full_cases = fuses // per_case
leftover = fuses % per_case
print(full_cases)
print(leftover)
```

```learn_more
For more information on arithmetic, see Section 2.2.1 in Lin et
al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
