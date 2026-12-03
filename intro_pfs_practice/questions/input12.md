---
id: intro_pfs_practice.input12
type: code
title: Scaling a typed fish count across hatchery tanks
teaches: input
requires: variables, type_conversion
---

A hatchery worker types how many fish are in one tank. Using
`input()`, read that line and assign it to `count_text`. Convert
`count_text` to the appropriate numeric type, assigning the result
to `count`. The hatchery has `7` identical tanks; compute the
total number of fish, $$\text{total} = \text{count} \times 7$$,
assigning it to `total`, then print `total`.

```starter
count_text = input()
```

```stdin
45
```

```expected
315
```

```tests
assert count == 45
assert total == 315
```

```solution
count_text = input()
count = int(count_text)
total = count * 7
print(total)
```
