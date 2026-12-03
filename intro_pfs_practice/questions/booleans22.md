---
id: intro_pfs_practice.booleans22
type: code
title: Checking a reactor vessel temperature against a cooldown target
teaches: booleans
requires: variables
---
A reactor vessel reads `310.0` degrees Celsius, checked against a
cooldown target of `300.0` degrees. Assign `temperature` the value
`310.0` and `target` the value `300.0`. Using a comparison operator,
assign `above_target` the boolean result of whether `temperature`
exceeds `target`, then print `above_target`.

```starter
# your code here
```

```expected
True
```

```tests
assert temperature == 310.0
assert target == 300.0
assert above_target is True
```

```solution
temperature = 310.0
target = 300.0
above_target = temperature > target
print(above_target)
```

```learn_more
For more information on booleans, see Section 8.2.2 in Lin et al.
(2022), *An Introduction to Python Programming for Scientists and
Engineers.*
```
