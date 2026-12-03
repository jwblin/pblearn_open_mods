---
id: intro_pfs_practice.arithmetic3-8
type: code
title: Combining two leak rates
teaches: arithmetic
requires: numeric_types
---

A vacuum chamber has two leak sources rated at `3.0e-5` and `2.0e-5`
torr-liters per second. Assign `leak_a` the value `3.0e-5` and
`leak_b` the value `2.0e-5`. Assign `total_leak` by adding them,
then print `total_leak`.

```starter
# your code here
```

```expected
5e-05
```

```tests
assert leak_a == 3.0e-5
assert leak_b == 2.0e-5
assert total_leak == 5e-05
```

```solution
leak_a = 3.0e-5
leak_b = 2.0e-5
total_leak = leak_a + leak_b
print(total_leak)
```

```learn_more
For more information on arithmetic, see Section 2.2.1 in Lin et
al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
