---
id: intro_pfs_practice.input40
type: code
title: Scaling a typed seismic station count across a monitoring network
teaches: input
requires: variables, type_conversion
---

A seismologist types how many sensors are at one station. Using
`input()`, read that line and assign it to `count_text`. Convert
`count_text` to the appropriate numeric type, assigning the result
to `count`. The network has `9` identical stations; compute the
total number of sensors, $$\text{total} = \text{count} \times
9$$, assigning it to `total`, then print `total`.

```starter
count_text = input()
```

```stdin
3
```

```expected
27
```

```tests
assert count == 3
assert total == 27
```

```solution
count_text = input()
count = int(count_text)
total = count * 9
print(total)
```
