---
id: intro_pfs_practice.input22
type: code
title: Scaling a typed microbial colony count across culture plates
teaches: input
requires: variables, type_conversion
---

A microbiologist types how many colonies grew on one plate. Using
`input()`, read that line and assign it to `count_text`. Convert
`count_text` to the appropriate numeric type, assigning the result
to `count`. The experiment used `8` identical plates; compute the
total colony count, $$\text{total} = \text{count} \times 8$$,
assigning it to `total`, then print `total`.

```starter
count_text = input()
```

```stdin
36
```

```expected
288
```

```tests
assert count == 36
assert total == 288
```

```solution
count_text = input()
count = int(count_text)
total = count * 8
print(total)
```
