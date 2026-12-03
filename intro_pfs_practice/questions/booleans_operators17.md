---
id: intro_pfs_practice.booleans_operators17
type: code
title: Flagging a soil pH that fell outside its healthy band
teaches: booleans_operators
requires: booleans
---
A reading of `8.9` is checked against a safe band from `6.0` to `7.5`. Assign `ph` the value `8.9`. Using `or`, assign `out_of_range` the boolean result of whether `ph` is below `6.0` *or* above `7.5`, then print `out_of_range`.

```starter
# your code here
```

```expected
True
```

```tests
assert ph == 8.9
assert out_of_range is True
```

```solution
ph = 8.9
out_of_range = ph < 6.0 or ph > 7.5
print(out_of_range)
```

```learn_more
For more information on boolean operators, see Section 8.2.2 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
