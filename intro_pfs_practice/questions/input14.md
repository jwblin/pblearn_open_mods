---
id: intro_pfs_practice.input14
type: code
title: Scaling a typed solar panel count across array rows
teaches: input
requires: variables, type_conversion
---

A technician types how many panels are in one row. Using
`input()`, read that line and assign it to `count_text`. Convert
`count_text` to the appropriate numeric type, assigning the result
to `count`. The array has `12` identical rows; compute the total
number of panels, $$\text{total} = \text{count} \times 12$$,
assigning it to `total`, then print `total`.

```starter
count_text = input()
```

```stdin
20
```

```expected
240
```

```tests
assert count == 20
assert total == 240
```

```solution
count_text = input()
count = int(count_text)
total = count * 12
print(total)
```
