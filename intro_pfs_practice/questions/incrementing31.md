---
id: intro_pfs_practice.incrementing31
type: code
title: Updating a value with the /= operator (count_rate)
teaches: incrementing
requires: arithmetic
---
A radioactive source's measured count rate is scaled down to one-fifth for a dilution test. Assign `count_rate` the value `250`. Using the `/=` operator, update `count_rate`, then print it.

```starter
# your code here
```

```expected
50.0
```

```tests
assert count_rate == 50.0
```

```solution
count_rate = 250
count_rate /= 5
print(count_rate)
```
