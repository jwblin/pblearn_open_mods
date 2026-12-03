---
id: intro_pfs_practice.arithmetic1-25
type: code
title: Computing a drone's flight footprint
teaches: arithmetic
requires: numeric_types
---

A drone survey covers a rectangular plot `120` meters by `75`
meters. Assign `length` the value `120` and `width` the value `75`.
Using the multiplication operator, assign `area` the plot's area,
then print `area`.

```starter
# your code here
```

```expected
9000
```

```tests
assert length == 120
assert width == 75
assert area == 9000
```

```solution
length = 120
width = 75
area = length * width
print(area)
```

```learn_more
For more information on arithmetic, see Section 2.2.1 in Lin et
al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
