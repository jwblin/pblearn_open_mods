---
id: intro_pfs_practice.input10
type: code
title: Scaling a typed egg count across hatchery incubators
teaches: input
requires: variables, type_conversion
---

A hatchery worker types how many eggs are in one incubator. Using
`input()`, read that line and assign it to `count_text`. Convert
`count_text` to the appropriate numeric type, assigning the result
to `count`. The hatchery has `4` identical incubators; compute the
total number of eggs, $$\text{total} = \text{count} \times 4$$,
assigning it to `total`, then print `total`.

```starter
count_text = input()
```

```stdin
85
```

```expected
340
```

```tests
assert count == 85
assert total == 340
```

```solution
count_text = input()
count = int(count_text)
total = count * 4
print(total)
```
