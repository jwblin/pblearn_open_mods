---
id: intro_pfs_practice.string_formatting12
type: code
title: Reporting a soil pH to two decimal places with an f-string
teaches: string_formatting
requires: strings, arithmetic
---

A soil probe reads a pH of `6.38472`. Assign `ph` that value.
Using an f-string, print the message `Soil pH: 6.38`, inserting
`ph` rounded to `2` decimal places.

```starter
# your code here
```

```expected
Soil pH: 6.38
```

```tests
assert ph == 6.38472
```

```solution
ph = 6.38472
print(f"Soil pH: {ph:.2f}")
```
