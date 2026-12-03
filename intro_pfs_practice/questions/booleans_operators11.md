---
id: intro_pfs_practice.booleans_operators11
type: code
title: Checking a cleanroom's humidity is within spec
teaches: booleans_operators
requires: booleans
---
A reading of `42.0` is checked against a safe band from `30.0` to `50.0`. Assign `humidity` the value `42.0`. Using `and`, assign `in_range` the boolean result of whether `humidity` is at least `30.0` *and* at most `50.0`, then print `in_range`.

```starter
# your code here
```

```expected
True
```

```tests
assert humidity == 42.0
assert in_range is True
```

```solution
humidity = 42.0
in_range = humidity >= 30.0 and humidity <= 50.0
print(in_range)
```

```learn_more
For more information on boolean operators, see Section 8.2.2 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
