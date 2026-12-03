---
id: intro_pfs_practice.string_formatting27
type: code
title: Reporting a vineyard's brix reading with an f-string
teaches: string_formatting
requires: strings, arithmetic
---

A vineyard's grapes test at `22` brix. Assign `brix` that value.
Using an f-string, print the message `Brix: 22`, inserting `brix`
into the message rather than typing the number directly.

```starter
# your code here
```

```expected
Brix: 22
```

```tests
assert brix == 22
```

```solution
brix = 22
print(f"Brix: {brix}")
```
