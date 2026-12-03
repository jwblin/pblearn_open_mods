---
id: intro_pfs_practice.string_formatting21
type: code
title: Reporting a greenhouse zone count with an f-string
teaches: string_formatting
requires: strings, arithmetic
---

A greenhouse has `8` planting zones. Assign `zones` that value.
Using an f-string, print the message `Zones: 8`, inserting `zones`
into the message rather than typing the number directly.

```starter
# your code here
```

```expected
Zones: 8
```

```tests
assert zones == 8
```

```solution
zones = 8
print(f"Zones: {zones}")
```
