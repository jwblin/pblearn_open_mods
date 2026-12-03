---
id: intro_pfs_practice.incrementing25
type: code
title: Updating a value with the *= operator (population)
teaches: incrementing
requires: arithmetic
---
A savings-style growth model doubles an insect population each cycle. Assign `population` the value `40`. Using the `*=` operator, update `population`, then print it.

```starter
# your code here
```

```expected
80
```

```tests
assert population == 80
```

```solution
population = 40
population *= 2
print(population)
```
