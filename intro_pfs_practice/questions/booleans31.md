---
id: intro_pfs_practice.booleans31
type: code
title: Checking a crop plot's nitrogen level against a deficiency line
teaches: booleans
requires: variables
---
A crop plot's reading is `18.0`, checked against a value of `20.0`. Assign `nitrogen` the value `18.0` and `deficiency_line` the value `20.0`. Using a comparison operator, assign `deficient` the boolean result of whether `nitrogen` is less than `deficiency_line`, then print `deficient`.

```starter
# your code here
```

```expected
True
```

```tests
assert nitrogen == 18.0
assert deficiency_line == 20.0
assert deficient is True
```

```solution
nitrogen = 18.0
deficiency_line = 20.0
deficient = nitrogen < deficiency_line
print(deficient)
```

```learn_more
For more information on booleans, see Section 8.2.2 in Lin et al.
(2022), *An Introduction to Python Programming for Scientists and
Engineers.*
```
