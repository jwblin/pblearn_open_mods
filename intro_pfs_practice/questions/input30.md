---
id: intro_pfs_practice.input30
type: code
title: Scaling a typed vaccine dose count across cold-storage boxes
teaches: input
requires: variables, type_conversion
---

A clinic worker types how many doses are in one box. Using
`input()`, read that line and assign it to `count_text`. Convert
`count_text` to the appropriate numeric type, assigning the result
to `count`. The shipment has `30` identical boxes; compute the
total number of doses, $$\text{total} = \text{count} \times 30$$,
assigning it to `total`, then print `total`.

```starter
count_text = input()
```

```stdin
20
```

```expected
600
```

```tests
assert count == 20
assert total == 600
```

```solution
count_text = input()
count = int(count_text)
total = count * 30
print(total)
```
