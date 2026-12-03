---
id: intro_pfs_practice.booleans7
type: code
title: Checking a microbial culture's pH against an acidic line
teaches: booleans
requires: variables
---
A microbial culture's reading is `5.5`, checked against a value of `6.0`. Assign `ph` the value `5.5` and `acidic_line` the value `6.0`. Using a comparison operator, assign `too_acidic` the boolean result of whether `ph` is less than `acidic_line`, then print `too_acidic`.

```starter
# your code here
```

```expected
True
```

```tests
assert ph == 5.5
assert acidic_line == 6.0
assert too_acidic is True
```

```solution
ph = 5.5
acidic_line = 6.0
too_acidic = ph < acidic_line
print(too_acidic)
```

```learn_more
For more information on booleans, see Section 8.2.2 in Lin et al.
(2022), *An Introduction to Python Programming for Scientists and
Engineers.*
```
