---
id: intro_pfs_practice.arithmetic2-24
type: code
title: Finding a crane's maximum safe lifting load
teaches: arithmetic
requires: numeric_types
---

A crane's maximum safe load is `2` times a rated capacity of `5`
squared, minus a safety deduction of `3`. Assign `factor` the
value `2`, `capacity` the value `5`, and `deduction` the value `3`.
Assign `max_load` using one expression, then print `max_load`.

```starter
# your code here
```

```expected
47
```

```tests
assert factor == 2
assert capacity == 5
assert deduction == 3
assert max_load == 47
```

```solution
factor = 2
capacity = 5
deduction = 3
max_load = factor * capacity ** 2 - deduction
print(max_load)
```

```learn_more
For more information on arithmetic, see Section 2.2.1 in Lin et
al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
