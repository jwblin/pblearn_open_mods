---
id: intro_pfs_practice.input18
type: code
title: Scaling a typed crop plant count across greenhouse beds
teaches: input
requires: variables, type_conversion
---

A grower types how many plants are in one bed. Using `input()`,
read that line and assign it to `count_text`. Convert `count_text`
to the appropriate numeric type, assigning the result to `count`.
The greenhouse has `9` identical beds; compute the total number of
plants, $$\text{total} = \text{count} \times 9$$, assigning it to
`total`, then print `total`.

```starter
count_text = input()
```

```stdin
24
```

```expected
216
```

```tests
assert count == 24
assert total == 216
```

```solution
count_text = input()
count = int(count_text)
total = count * 9
print(total)
```
