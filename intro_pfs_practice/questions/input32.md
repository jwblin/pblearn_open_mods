---
id: intro_pfs_practice.input32
type: code
title: Scaling a typed trap count across a field survey grid
teaches: input
requires: variables, type_conversion
---

A field biologist types how many traps are set per grid cell.
Using `input()`, read that line and assign it to `count_text`.
Convert `count_text` to the appropriate numeric type, assigning
the result to `count`. The survey covers `18` identical grid
cells; compute the total number of traps, $$\text{total} =
\text{count} \times 18$$, assigning it to `total`, then print
`total`.

```starter
count_text = input()
```

```stdin
2
```

```expected
36
```

```tests
assert count == 2
assert total == 36
```

```solution
count_text = input()
count = int(count_text)
total = count * 18
print(total)
```
