---
id: intro_pfs_practice.booleans_operators10
type: code
title: Checking a battery cell's voltage is within its safe band
teaches: booleans_operators
requires: booleans
---
A reading of `3.7` is checked against a safe band from `3.0` to `4.2`. Assign `voltage` the value `3.7`. Using `and`, assign `in_range` the boolean result of whether `voltage` is at least `3.0` *and* at most `4.2`, then print `in_range`.

```starter
# your code here
```

```expected
True
```

```tests
assert voltage == 3.7
assert in_range is True
```

```solution
voltage = 3.7
in_range = voltage >= 3.0 and voltage <= 4.2
print(in_range)
```

```learn_more
For more information on boolean operators, see Section 8.2.2 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
