---
id: intro_pfs_practice.input26
type: code
title: Scaling a typed pallet count across a warehouse shipment
teaches: input
requires: variables, type_conversion
---

A warehouse worker types how many boxes are on one pallet. Using
`input()`, read that line and assign it to `count_text`. Convert
`count_text` to the appropriate numeric type, assigning the result
to `count`. The shipment has `25` identical pallets; compute the
total number of boxes, $$\text{total} = \text{count} \times 25$$,
assigning it to `total`, then print `total`.

```starter
count_text = input()
```

```stdin
16
```

```expected
400
```

```tests
assert count == 16
assert total == 400
```

```solution
count_text = input()
count = int(count_text)
total = count * 25
print(total)
```
