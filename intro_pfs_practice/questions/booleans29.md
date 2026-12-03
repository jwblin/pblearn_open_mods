---
id: intro_pfs_practice.booleans29
type: code
title: Checking a wastewater plant's pH against a safe range edge
teaches: booleans
requires: variables
---
A wastewater plant's reading is `6.4`, checked against a value of `6.5`. Assign `ph` the value `6.4` and `safe_minimum` the value `6.5`. Using a comparison operator, assign `too_acidic` the boolean result of whether `ph` is less than `safe_minimum`, then print `too_acidic`.

```starter
# your code here
```

```expected
True
```

```tests
assert ph == 6.4
assert safe_minimum == 6.5
assert too_acidic is True
```

```solution
ph = 6.4
safe_minimum = 6.5
too_acidic = ph < safe_minimum
print(too_acidic)
```

```learn_more
For more information on booleans, see Section 8.2.2 in Lin et al.
(2022), *An Introduction to Python Programming for Scientists and
Engineers.*
```
