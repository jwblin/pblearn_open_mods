---
id: intro_pfs_practice.string_formatting22
type: code
title: Reporting a seismic magnitude to two decimal places with an f-string
teaches: string_formatting
requires: strings, arithmetic
---

A seismograph reads a magnitude of `4.28731`. Assign `magnitude`
that value. Using an f-string, print the message
`Magnitude: 4.29`, inserting `magnitude` rounded to `2` decimal
places.

```starter
# your code here
```

```expected
Magnitude: 4.29
```

```tests
assert magnitude == 4.28731
```

```solution
magnitude = 4.28731
print(f"Magnitude: {magnitude:.2f}")
```
