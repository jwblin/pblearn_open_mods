---
id: intro_pfs_practice.input2
type: code
title: Scaling a typed bolt count across identical kits
teaches: input
requires: variables, type_conversion
---

A technician types how many bolts are in one kit. Using `input()`,
read that line and assign it to `count_text`. Convert `count_text`
to the appropriate numeric type, assigning the result to `count`.
The workshop has `6` identical kits; compute the total number of
bolts, $$\text{total} = \text{count} \times 6$$, assigning it to
`total`, then print `total`.

```starter
count_text = input()
```

```stdin
12
```

```expected
72
```

```tests
assert count == 12
assert total == 72
```

```solution
count_text = input()
count = int(count_text)
total = count * 6
print(total)
```
