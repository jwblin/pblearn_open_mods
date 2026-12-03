---
id: intro_pfs_practice.string_formatting31
type: code
title: Reporting a hatchery egg count with an f-string
teaches: string_formatting
requires: strings, arithmetic
---

A hatchery has `340` eggs. Assign `eggs` that value. Using an
f-string, print the message `Eggs: 340`, inserting `eggs` into the
message rather than typing the number directly.

```starter
# your code here
```

```expected
Eggs: 340
```

```tests
assert eggs == 340
```

```solution
eggs = 340
print(f"Eggs: {eggs}")
```
