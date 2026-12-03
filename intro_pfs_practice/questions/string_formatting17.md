---
id: intro_pfs_practice.string_formatting17
type: code
title: Reporting a drone's altitude with an f-string
teaches: string_formatting
requires: strings, arithmetic
---

A drone flies at `120` meters altitude. Assign `altitude` that
value. Using an f-string, print the message `Altitude: 120 m`,
inserting `altitude` into the message rather than typing the
number directly.

```starter
# your code here
```

```expected
Altitude: 120 m
```

```tests
assert altitude == 120
```

```solution
altitude = 120
print(f"Altitude: {altitude} m")
```
