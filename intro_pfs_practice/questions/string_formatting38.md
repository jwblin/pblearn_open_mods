---
id: intro_pfs_practice.string_formatting38
type: code
title: Reporting a coral cover percentage to two decimal places with an f-string
teaches: string_formatting
requires: strings, arithmetic
---

A reef survey reads a coral cover of `46.2837` percent. Assign
`cover` that value. Using an f-string, print the message
`Cover: 46.28%`, inserting `cover` rounded to `2` decimal places.

```starter
# your code here
```

```expected
Cover: 46.28%
```

```tests
assert cover == 46.2837
```

```solution
cover = 46.2837
print(f"Cover: {cover:.2f}%")
```
