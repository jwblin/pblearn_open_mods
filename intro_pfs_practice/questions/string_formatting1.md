---
id: intro_pfs_practice.string_formatting1
type: code
title: Reporting a sample's volume with an f-string
teaches: string_formatting
requires: strings, arithmetic
---

A lab measures a sample's volume as `60` milliliters. Assign
`volume` that value. Using an f-string, print the message
`Sample volume: 60 mL`, inserting `volume` into the message rather
than typing the number directly.

```starter
# your code here
```

```expected
Sample volume: 60 mL
```

```tests
assert volume == 60
```

```solution
volume = 60
print(f"Sample volume: {volume} mL")
```
