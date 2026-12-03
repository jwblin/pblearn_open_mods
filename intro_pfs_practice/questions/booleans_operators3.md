---
id: intro_pfs_practice.booleans_operators3
type: code
title: Determining if a filter still needs replacing
teaches: booleans_operators
requires: booleans
---
A piece of equipment's status flag `is_clean` is `False`. Assign `is_clean` the value `False`, then assign `needs_replacing` the boolean result of inverting `is_clean`, then print `needs_replacing`.

```starter
# your code here
```

```expected
True
```

```tests
assert is_clean is False
assert needs_replacing is True
```

```solution
is_clean = False
needs_replacing = not is_clean
print(needs_replacing)
```

```learn_more
For more information on boolean operators, see Section 8.2.2 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
