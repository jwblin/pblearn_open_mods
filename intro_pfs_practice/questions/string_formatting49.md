---
id: intro_pfs_practice.string_formatting49
type: code
title: Reporting a quarry block mass to two decimal places with an f-string
teaches: string_formatting
requires: strings, arithmetic
---

A quarried stone block has a mass of `412.8734` kg. Assign `mass`
that value. Using an f-string, print the message
`Mass: 412.87 kg`, inserting `mass` rounded to `2` decimal places.

```starter
# your code here
```

```expected
Mass: 412.87 kg
```

```tests
assert mass == 412.8734
```

```solution
mass = 412.8734
print(f"Mass: {mass:.2f} kg")
```
