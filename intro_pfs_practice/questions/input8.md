---
id: intro_pfs_practice.input8
type: code
title: Scaling a typed turbine blade count across a wind farm
teaches: input
requires: variables, type_conversion
---

An engineer types how many blades are on one turbine. Using
`input()`, read that line and assign it to `count_text`. Convert
`count_text` to the appropriate numeric type, assigning the result
to `count`. The wind farm has `20` identical turbines; compute the
total number of blades, $$\text{total} = \text{count} \times 20$$,
assigning it to `total`, then print `total`.

```starter
count_text = input()
```

```stdin
3
```

```expected
60
```

```tests
assert count == 3
assert total == 60
```

```solution
count_text = input()
count = int(count_text)
total = count * 20
print(total)
```
