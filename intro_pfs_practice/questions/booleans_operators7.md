---
id: intro_pfs_practice.booleans_operators7
type: code
title: Checking a greenhouse temperature is within its growing band
teaches: booleans_operators
requires: booleans
---
A reading of `24.0` is checked against a safe band from `18.0` to `30.0`. Assign `temperature` the value `24.0`. Using `and`, assign `in_range` the boolean result of whether `temperature` is at least `18.0` *and* at most `30.0`, then print `in_range`.

```starter
# your code here
```

```expected
True
```

```tests
assert temperature == 24.0
assert in_range is True
```

```solution
temperature = 24.0
in_range = temperature >= 18.0 and temperature <= 30.0
print(in_range)
```

```learn_more
For more information on boolean operators, see Section 8.2.2 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
