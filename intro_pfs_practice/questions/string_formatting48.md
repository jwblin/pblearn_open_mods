---
id: intro_pfs_practice.string_formatting48
type: code
title: Reporting a particle detector count rate with an f-string
teaches: string_formatting
requires: strings, arithmetic
---

A particle detector reads `980` counts per second. Assign
`count_rate` that value. Using an f-string, print the message
`Count rate: 980 cps`, inserting `count_rate` into the message
rather than typing the number directly.

```starter
# your code here
```

```expected
Count rate: 980 cps
```

```tests
assert count_rate == 980
```

```solution
count_rate = 980
print(f"Count rate: {count_rate} cps")
```
