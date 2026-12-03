---
id: intro_pfs_practice.booleans_operators13
type: code
title: Flagging a pipeline pressure that fell outside its safe band
teaches: booleans_operators
requires: booleans
---
A reading of `95.0` is checked against a safe band from `60.0` to `90.0`. Assign `pressure` the value `95.0`. Using `or`, assign `out_of_range` the boolean result of whether `pressure` is below `60.0` *or* above `90.0`, then print `out_of_range`.

```starter
# your code here
```

```expected
True
```

```tests
assert pressure == 95.0
assert out_of_range is True
```

```solution
pressure = 95.0
out_of_range = pressure < 60.0 or pressure > 90.0
print(out_of_range)
```

```learn_more
For more information on boolean operators, see Section 8.2.2 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
