---
id: intro_pfs_practice.booleans26
type: code
title: Checking a quarry site's dust level against an exposure limit
teaches: booleans
requires: variables
---
A quarry site's reading is `2.1`, checked against a value of `1.5`. Assign `dust_level` the value `2.1` and `exposure_limit` the value `1.5`. Using a comparison operator, assign `over_exposed` the boolean result of whether `dust_level` exceeds `exposure_limit`, then print `over_exposed`.

```starter
# your code here
```

```expected
True
```

```tests
assert dust_level == 2.1
assert exposure_limit == 1.5
assert over_exposed is True
```

```solution
dust_level = 2.1
exposure_limit = 1.5
over_exposed = dust_level > exposure_limit
print(over_exposed)
```

```learn_more
For more information on booleans, see Section 8.2.2 in Lin et al.
(2022), *An Introduction to Python Programming for Scientists and
Engineers.*
```
