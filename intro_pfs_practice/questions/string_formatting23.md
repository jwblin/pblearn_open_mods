---
id: intro_pfs_practice.string_formatting23
type: code
title: Reporting a river discharge to two decimal places with the format method
teaches: string_formatting
requires: strings, arithmetic
---

A river gauge reads a discharge of `14.62957` cubic meters per
second. Assign `discharge` that value. Using the `.format()`
method instead of an f-string, print the message
`Discharge: 14.63 m3/s`, inserting `discharge` rounded to `2`
decimal places.

```starter
# your code here
```

```expected
Discharge: 14.63 m3/s
```

```tests
assert discharge == 14.62957
```

```solution
discharge = 14.62957
print("Discharge: {:.2f} m3/s".format(discharge))
```
