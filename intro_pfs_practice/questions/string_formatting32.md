---
id: intro_pfs_practice.string_formatting32
type: code
title: Reporting an antenna gain to two decimal places with an f-string
teaches: string_formatting
requires: strings, arithmetic
---

An antenna reads a gain of `34.5821` dBi. Assign `gain` that
value. Using an f-string, print the message `Gain: 34.58 dBi`,
inserting `gain` rounded to `2` decimal places.

```starter
# your code here
```

```expected
Gain: 34.58 dBi
```

```tests
assert gain == 34.5821
```

```solution
gain = 34.5821
print(f"Gain: {gain:.2f} dBi")
```
