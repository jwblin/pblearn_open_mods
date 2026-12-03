---
id: intro_pfs_practice.booleans_operators15
type: code
title: Flagging a cold storage temperature that fell outside its band
teaches: booleans_operators
requires: booleans
---
A reading of `-2.0` is checked against a safe band from `0.0` to `4.0`. Assign `temperature` the value `-2.0`. Using `or`, assign `out_of_range` the boolean result of whether `temperature` is below `0.0` *or* above `4.0`, then print `out_of_range`.

```starter
# your code here
```

```expected
True
```

```tests
assert temperature == -2.0
assert out_of_range is True
```

```solution
temperature = -2.0
out_of_range = temperature < 0.0 or temperature > 4.0
print(out_of_range)
```

```learn_more
For more information on boolean operators, see Section 8.2.2 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
