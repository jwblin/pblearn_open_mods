---
id: intro_pfs_practice.string_formatting11
type: code
title: Reporting a turbine's rotational speed with an f-string
teaches: string_formatting
requires: strings, arithmetic
---

A turbine spins at `1480` RPM. Assign `rpm` that value. Using an
f-string, print the message `Turbine speed: 1480 RPM`, inserting
`rpm` into the message rather than typing the number directly.

```starter
# your code here
```

```expected
Turbine speed: 1480 RPM
```

```tests
assert rpm == 1480
```

```solution
rpm = 1480
print(f"Turbine speed: {rpm} RPM")
```
