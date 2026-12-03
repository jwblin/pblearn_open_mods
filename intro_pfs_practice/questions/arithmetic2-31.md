---
id: intro_pfs_practice.arithmetic2-31
type: code
title: Finding a bridge cable's rated tension
teaches: arithmetic
requires: numeric_types
---

A cable's rated tension is `3` times a strand count of `4` squared,
minus a wear deduction of `6`. Assign `factor` the value `3`,
`strands` the value `4`, and `deduction` the value `6`. Assign
`rated_tension` using one expression, then print `rated_tension`.

```starter
# your code here
```

```expected
42
```

```tests
assert factor == 3
assert strands == 4
assert deduction == 6
assert rated_tension == 42
```

```solution
factor = 3
strands = 4
deduction = 6
rated_tension = factor * strands ** 2 - deduction
print(rated_tension)
```

```learn_more
For more information on arithmetic, see Section 2.2.1 in Lin et
al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
