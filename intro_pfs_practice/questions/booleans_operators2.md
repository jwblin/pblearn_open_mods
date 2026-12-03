---
id: intro_pfs_practice.booleans_operators2
type: code
title: Determining if a backup generator is idle
teaches: booleans_operators
requires: booleans
---
A piece of equipment's status flag `is_running` is `True`. Assign `is_running` the value `True`, then assign `is_idle` the boolean result of inverting `is_running`, then print `is_idle`.

```starter
# your code here
```

```expected
False
```

```tests
assert is_running is True
assert is_idle is False
```

```solution
is_running = True
is_idle = not is_running
print(is_idle)
```

```learn_more
For more information on boolean operators, see Section 8.2.2 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
