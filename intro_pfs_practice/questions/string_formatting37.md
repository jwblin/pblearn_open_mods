---
id: intro_pfs_practice.string_formatting37
type: code
title: Reporting a weather balloon's altitude with an f-string
teaches: string_formatting
requires: strings, arithmetic
---

A weather balloon reaches `32000` meters. Assign `altitude` that
value. Using an f-string, print the message `Altitude: 32000 m`,
inserting `altitude` into the message rather than typing the
number directly.

```starter
# your code here
```

```expected
Altitude: 32000 m
```

```tests
assert altitude == 32000
```

```solution
altitude = 32000
print(f"Altitude: {altitude} m")
```
