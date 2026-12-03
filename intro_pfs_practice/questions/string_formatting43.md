---
id: intro_pfs_practice.string_formatting43
type: code
title: Reporting a wind turbine's power output with the format method
teaches: string_formatting
requires: strings, arithmetic
---

A wind turbine outputs `1842.639` kW. Assign `power` that value.
Using the `.format()` method instead of an f-string, print the
message `Power: 1842.64 kW`, inserting `power` rounded to `2`
decimal places.

```starter
# your code here
```

```expected
Power: 1842.64 kW
```

```tests
assert power == 1842.639
```

```solution
power = 1842.639
print("Power: {:.2f} kW".format(power))
```
