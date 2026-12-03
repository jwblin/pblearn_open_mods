---
id: intro_pfs_practice.booleans19
type: code
title: Checking a pipeline pressure against a leak threshold
teaches: booleans
requires: variables
---
A pipeline section reads `62.0` psi, checked against a leak
threshold of `70.0` psi. Assign `pressure` the value `62.0` and
`threshold` the value `70.0`. Using a comparison operator, assign
`possible_leak` the boolean result of whether `pressure` is less
than `threshold`, then print `possible_leak`.

```starter
# your code here
```

```expected
True
```

```tests
assert pressure == 62.0
assert threshold == 70.0
assert possible_leak is True
```

```solution
pressure = 62.0
threshold = 70.0
possible_leak = pressure < threshold
print(possible_leak)
```

```learn_more
For more information on booleans, see Section 8.2.2 in Lin et al.
(2022), *An Introduction to Python Programming for Scientists and
Engineers.*
```
