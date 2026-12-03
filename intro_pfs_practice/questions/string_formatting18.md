---
id: intro_pfs_practice.string_formatting18
type: code
title: Reporting a battery charge to two decimal places with an f-string
teaches: string_formatting
requires: strings, arithmetic
---

A battery reads a charge of `72.3847` percent. Assign `charge`
that value. Using an f-string, print the message
`Charge: 72.38%`, inserting `charge` rounded to `2` decimal
places.

```starter
# your code here
```

```expected
Charge: 72.38%
```

```tests
assert charge == 72.3847
```

```solution
charge = 72.3847
print(f"Charge: {charge:.2f}%")
```
