---
id: intro_pfs_practice.input4
type: code
title: Scaling a typed vial count across identical racks
teaches: input
requires: variables, type_conversion
---

A lab technician types how many vials are in one rack. Using
`input()`, read that line and assign it to `count_text`. Convert
`count_text` to the appropriate numeric type, assigning the result
to `count`. The lab has `10` identical racks; compute the total
number of vials, $$\text{total} = \text{count} \times 10$$,
assigning it to `total`, then print `total`.

```starter
count_text = input()
```

```stdin
9
```

```expected
90
```

```tests
assert count == 9
assert total == 90
```

```solution
count_text = input()
count = int(count_text)
total = count * 10
print(total)
```
