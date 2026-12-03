---
id: intro_pfs_practice.string_formatting39
type: code
title: Reporting a bridge sensor strain reading with the format method
teaches: string_formatting
requires: strings, arithmetic
---

A bridge sensor reads a strain of `0.002147`. Assign `strain` that
value. Using the `.format()` method instead of an f-string, print
the message `Strain: 0.0021`, inserting `strain` rounded to `4`
decimal places.

```starter
# your code here
```

```expected
Strain: 0.0021
```

```tests
assert strain == 0.002147
```

```solution
strain = 0.002147
print("Strain: {:.4f}".format(strain))
```
