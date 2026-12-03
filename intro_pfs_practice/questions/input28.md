---
id: intro_pfs_practice.input28
type: code
title: Scaling a typed chemical assay plate count across a batch
teaches: input
requires: variables, type_conversion
---

A lab technician types how many wells are on one assay plate.
Using `input()`, read that line and assign it to `count_text`.
Convert `count_text` to the appropriate numeric type, assigning
the result to `count`. The batch includes `4` identical plates;
compute the total number of wells, $$\text{total} = \text{count}
\times 4$$, assigning it to `total`, then print `total`.

```starter
count_text = input()
```

```stdin
96
```

```expected
384
```

```tests
assert count == 96
assert total == 384
```

```solution
count_text = input()
count = int(count_text)
total = count * 4
print(total)
```
