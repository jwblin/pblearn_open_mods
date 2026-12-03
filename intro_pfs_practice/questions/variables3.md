---
id: intro_pfs_practice.variables3
type: code
title: Recording a telescope's exposure dimensions
teaches: variables
requires: output
---

Assign the variable `rows` the value `512` and the variable `columns`
the value `512` (a detector image's dimensions in pixels). Print the
value of `rows`, then print the value of `columns`, each on its own
line.

```starter
# your code here
```

```expected
512
512
```

```tests
assert rows == 512
assert columns == 512
```

```solution
rows = 512
columns = 512
print(rows)
print(columns)
```

```learn_more
For more information on variables, see Section 2.2.2 in Lin et
al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
