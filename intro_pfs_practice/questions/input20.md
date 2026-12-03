---
id: intro_pfs_practice.input20
type: code
title: Scaling a typed reef transect coral count across sites
teaches: input
requires: variables, type_conversion
---

A marine biologist types how many coral colonies were counted on
one transect. Using `input()`, read that line and assign it to
`count_text`. Convert `count_text` to the appropriate numeric
type, assigning the result to `count`. The survey covers `6`
identical transects; compute the total coral count, $$\text{total}
= \text{count} \times 6$$, assigning it to `total`, then print
`total`.

```starter
count_text = input()
```

```stdin
28
```

```expected
168
```

```tests
assert count == 28
assert total == 168
```

```solution
count_text = input()
count = int(count_text)
total = count * 6
print(total)
```
