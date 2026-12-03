---
id: intro_pfs_practice.booleans_operators18
type: code
title: Flagging a voltage that fell outside its safe band
teaches: booleans_operators
requires: booleans
---
A reading of `260.0` is checked against a safe band from `210.0` to `250.0`. Assign `voltage` the value `260.0`. Using `or`, assign `out_of_range` the boolean result of whether `voltage` is below `210.0` *or* above `250.0`, then print `out_of_range`.

```starter
# your code here
```

```expected
True
```

```tests
assert voltage == 260.0
assert out_of_range is True
```

```solution
voltage = 260.0
out_of_range = voltage < 210.0 or voltage > 250.0
print(out_of_range)
```

```learn_more
For more information on boolean operators, see Section 8.2.2 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
