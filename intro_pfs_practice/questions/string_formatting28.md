---
id: intro_pfs_practice.string_formatting28
type: code
title: Reporting a glacier melt rate to two decimal places with an f-string
teaches: string_formatting
requires: strings, arithmetic
---

A glacier's melt rate reads `3.18462` meters per year. Assign
`melt_rate` that value. Using an f-string, print the message
`Melt rate: 3.18 m/yr`, inserting `melt_rate` rounded to `2`
decimal places.

```starter
# your code here
```

```expected
Melt rate: 3.18 m/yr
```

```tests
assert melt_rate == 3.18462
```

```solution
melt_rate = 3.18462
print(f"Melt rate: {melt_rate:.2f} m/yr")
```
