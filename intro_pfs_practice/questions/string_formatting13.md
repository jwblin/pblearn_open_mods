---
id: intro_pfs_practice.string_formatting13
type: code
title: Reporting a crane load to two decimal places with the format method
teaches: string_formatting
requires: strings, arithmetic
---

A crane's load cell reads `1840.3719` kg. Assign `load` that
value. Using the `.format()` method instead of an f-string, print
the message `Load: 1840.37 kg`, inserting `load` rounded to `2`
decimal places.

```starter
# your code here
```

```expected
Load: 1840.37 kg
```

```tests
assert load == 1840.3719
```

```solution
load = 1840.3719
print("Load: {:.2f} kg".format(load))
```
