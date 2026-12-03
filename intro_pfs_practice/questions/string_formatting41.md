---
id: intro_pfs_practice.string_formatting41
type: code
title: Reporting a solar array's panel count with an f-string
teaches: string_formatting
requires: strings, arithmetic
---

A solar array has `200` panels. Assign `panels` that value. Using
an f-string, print the message `Panels: 200`, inserting `panels`
into the message rather than typing the number directly.

```starter
# your code here
```

```expected
Panels: 200
```

```tests
assert panels == 200
```

```solution
panels = 200
print(f"Panels: {panels}")
```
