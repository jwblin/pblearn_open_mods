---
id: intro_pfs_practice.booleans16
type: code
title: Checking a battery's charge against a safe minimum
teaches: booleans
requires: variables
---
A drone battery reads `21.0` percent charge, checked against a safe
minimum of `20.0` percent. Assign `charge` the value `21.0` and
`safe_minimum` the value `20.0`. Using a comparison operator, assign
`is_safe` the boolean result of whether `charge` is at least
`safe_minimum`, then print `is_safe`.

```starter
# your code here
```

```expected
True
```

```tests
assert charge == 21.0
assert safe_minimum == 20.0
assert is_safe is True
```

```solution
charge = 21.0
safe_minimum = 20.0
is_safe = charge >= safe_minimum
print(is_safe)
```

```learn_more
For more information on booleans, see Section 8.2.2 in Lin et al.
(2022), *An Introduction to Python Programming for Scientists and
Engineers.*
```
