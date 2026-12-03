---
id: intro_pfs_practice.booleans21
type: code
title: Checking a vineyard block's soil moisture against a dry limit
teaches: booleans
requires: variables
---
A vineyard block's soil moisture reads `11.0` percent, checked
against a dry limit of `15.0` percent. Assign `moisture` the value
`11.0` and `dry_limit` the value `15.0`. Using a comparison
operator, assign `too_dry` the boolean result of whether `moisture`
is less than or equal to `dry_limit`, then print `too_dry`.

```starter
# your code here
```

```expected
True
```

```tests
assert moisture == 11.0
assert dry_limit == 15.0
assert too_dry is True
```

```solution
moisture = 11.0
dry_limit = 15.0
too_dry = moisture <= dry_limit
print(too_dry)
```

```learn_more
For more information on booleans, see Section 8.2.2 in Lin et al.
(2022), *An Introduction to Python Programming for Scientists and
Engineers.*
```
