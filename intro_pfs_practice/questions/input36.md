---
id: intro_pfs_practice.input36
type: code
title: Scaling a typed circuit breaker count across a panel
teaches: input
requires: variables, type_conversion
---

An electrician types how many breakers are in one panel. Using
`input()`, read that line and assign it to `count_text`. Convert
`count_text` to the appropriate numeric type, assigning the result
to `count`. The building has `14` identical panels; compute the
total number of breakers, $$\text{total} = \text{count} \times
14$$, assigning it to `total`, then print `total`.

```starter
count_text = input()
```

```stdin
12
```

```expected
168
```

```tests
assert count == 12
assert total == 168
```

```solution
count_text = input()
count = int(count_text)
total = count * 14
print(total)
```
