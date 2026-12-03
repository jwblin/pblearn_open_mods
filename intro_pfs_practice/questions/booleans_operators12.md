---
id: intro_pfs_practice.booleans_operators12
type: code
title: Checking an incubator's temperature is within spec
teaches: booleans_operators
requires: booleans
---
A reading of `37.0` is checked against a safe band from `36.0` to `38.0`. Assign `temperature` the value `37.0`. Using `and`, assign `in_range` the boolean result of whether `temperature` is at least `36.0` *and* at most `38.0`, then print `in_range`.

```starter
# your code here
```

```expected
True
```

```tests
assert temperature == 37.0
assert in_range is True
```

```solution
temperature = 37.0
in_range = temperature >= 36.0 and temperature <= 38.0
print(in_range)
```

```learn_more
For more information on boolean operators, see Section 8.2.2 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
