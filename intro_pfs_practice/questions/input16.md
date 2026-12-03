---
id: intro_pfs_practice.input16
type: code
title: Scaling a typed battery cell count across packs
teaches: input
requires: variables, type_conversion
---

A technician types how many cells are in one battery pack. Using
`input()`, read that line and assign it to `count_text`. Convert
`count_text` to the appropriate numeric type, assigning the result
to `count`. A shipment has `15` identical packs; compute the total
number of cells, $$\text{total} = \text{count} \times 15$$,
assigning it to `total`, then print `total`.

```starter
count_text = input()
```

```stdin
96
```

```expected
1440
```

```tests
assert count == 96
assert total == 1440
```

```solution
count_text = input()
count = int(count_text)
total = count * 15
print(total)
```
