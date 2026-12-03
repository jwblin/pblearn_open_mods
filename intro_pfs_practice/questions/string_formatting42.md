---
id: intro_pfs_practice.string_formatting42
type: code
title: Reporting an aquifer drawdown to two decimal places with an f-string
teaches: string_formatting
requires: strings, arithmetic
---

An aquifer reads a drawdown of `3.47298` meters. Assign
`drawdown` that value. Using an f-string, print the message
`Drawdown: 3.47 m`, inserting `drawdown` rounded to `2` decimal
places.

```starter
# your code here
```

```expected
Drawdown: 3.47 m
```

```tests
assert drawdown == 3.47298
```

```solution
drawdown = 3.47298
print(f"Drawdown: {drawdown:.2f} m")
```
