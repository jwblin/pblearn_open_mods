---
id: intro_pfs_practice.string_formatting10
type: code
title: Reporting a dam reservoir level to two decimal places with the format method
teaches: string_formatting
requires: strings, arithmetic
---

A dam's reservoir reads `88.21934` percent full. Assign `level`
that value. Using the `.format()` method instead of an f-string,
print the message `Reservoir: 88.22% full`, inserting `level`
rounded to `2` decimal places.

```starter
# your code here
```

```expected
Reservoir: 88.22% full
```

```tests
assert level == 88.21934
```

```solution
level = 88.21934
print("Reservoir: {:.2f}% full".format(level))
```
